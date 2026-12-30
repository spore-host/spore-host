---
description: "Every spore.host tool removes what it created once nothing it manages is active. What each tool creates, when it goes, and the few things that stay, and why."
---

# Leave no trace: what remains and why

**The rule:** every spore.host tool removes everything it created in your
account once nothing it manages has been active for 24 hours.

Each tool tags what it creates with `spore-host:managed-by=<tool>`, can list
it (`<tool> footprint`) and can remove it (`<tool> teardown --plan`). Only a
component that can see every activity signal decides that a tool is idle, and
one user's teardown can't race another user's setup in a shared account (see
[the lease](#shared-accounts-the-lifecycle-lease)).

While an account is set up for spore.host, exactly two things stay
permanently: the permissions boundary `spore-host/spawn-instance-boundary` and
the user lifecycle policy `spore-host/spawn-user-lifecycle`. Both are
removed by `spawn setup-account --remove`. A few other things persist only
while you're onboarded, or until a later step removes them. Each is listed
below with the reason and the command that removes it.

::: info Status
This page describes spawn v0.188.0, lagotto v0.85.0, calque v0.11.0 and
libs v0.64.0. Idle teardown deletes. Each tool was switched from report to
reap in its own release:

- **lagotto's poller** removes its idle region from lagotto v0.78.0
  ([lagotto#328](https://github.com/spore-host/lagotto/issues/328)). It has
  no off switch.
- **spawn's account-idle sweep** can delete from spawn v0.180.0
  ([spawn#1657](https://github.com/spore-host/spawn/issues/1657)), and so can
  **calque's part of it**, with calque v0.9.0
  ([calque#229](https://github.com/spore-host/calque/issues/229)). Both
  default to `report`: a reaper deletes only once it's deployed with `reap`.
- **lagotto's CLI last mile** reaps by default from lagotto v0.81.0
  ([libs#79](https://github.com/spore-host/libs/issues/79)).

Still report-only: a self-hosted reaper's removal of itself
([spawn#1761](https://github.com/spore-host/spawn/issues/1761)), and spawn's
and calque's CLI last mile
([spawn#1824](https://github.com/spore-host/spawn/issues/1824),
[calque#271](https://github.com/spore-host/calque/issues/271)). Setting
either to `reap` only reports, and says so. The tracking epic is
[spore-host#752](https://github.com/spore-host/spore-host/issues/752).
:::

## What each tool creates, and when it goes

"Idle" means nothing the tool manages is active, by every signal the deciding
component can read. A signal it can't read counts as active. The grace is
24 hours from the moment the tool was last seen active.

### spawn

**What it creates:** instances and their volumes, Spot requests, security
groups, placement groups, imported key pairs, Elastic IPs, the
`spored-instance-role` and `spawn-instance-*` roles with their instance
profiles, the `spore-host/spored-*` managed policies, pool queues
(`spawn-pool-*`), FSx filesystems, the `spawn-staging-*` and
`spawn-results-*` buckets, and, if you deploy one, a self-hosted TTL reaper.

**Who decides it's idle:** the TTL reaper's account-idle sweep. That's the
operated reaper for onboarded accounts, or your own from
`spawn reaper deploy`. Per region, and for the account-wide IAM scope, spawn
is active while any of these is live:

- an instance from pending to stopped;
- an egress proxy;
- an FSx filesystem being made or just made;
- a pool queue with workers or messages;
- a sweep or pipeline that isn't finished, or a schedule that will still fire;
- anything calque classes active.

**When it goes:** 24 hours after the last of those (`--account-idle-grace`,
`REAPER_ACCOUNT_IDLE_GRACE`). The sweep takes the teardown lease, checks
again, and plans with the same scan and rules as `spawn footprint`. Then it
does what `--account-idle off|report|reap` (`REAPER_ACCOUNT_IDLE`) says. The
reaper's default is `report`, in its SAM template (`AccountIdle`) and in
`spawn reaper deploy` alike:

- `report` deletes nothing. It logs
  `account-idle REPORT account=<id> region=<scope> would_delete=N kept=M`.
- `reap` deletes the plan in `spawn teardown`'s order, under the lease. Each
  resource is read again and judged right before its delete, and each delete
  is logged as `account-idle DELETED ...`. Anything refused or failed
  releases the lease, so the scope is judged again after the grace.

`reap` has to be asked for. `spawn reaper deploy --account-idle reap` records
the choice on the function, and later deploys keep it. A `reap` set any other
way runs as `report` and logs `REAP NOT CONFIRMED`.

What the plan may delete is narrow. A resource must be tagged
`spore-host:managed-by=spawn`, have a name spawn's teardown registers, and
not be in use, permanent or user data. It never includes the two permanent
pieces. The reaper never deletes an instance or a volume: a detached volume
may hold your data, so it's kept, for you or `spawn teardown` to delete.

**A self-hosted reaper plans its own removal** once every scope it scans has
been idle past the grace and its artifact bucket holds only its own code. It
never deletes its own function, role or log group from inside itself. It
hands them to one-shot EventBridge Scheduler jobs in the group
`spawn-reaper-teardown`, run as the role `spawn-reaper-teardown-invoke`:

| Offset | Deletes |
|---|---|
| +2 min | the reaper function |
| +4 min | its role's policies |
| +5 min | its role (kept while another region's reaper shares it) |
| +15 min | its log group |

Then it deletes its artifact bucket, and last its two EventBridge rules, their
targets and its invoke permissions. The bucket goes only if it's tagged
`spore-host:managed-by=spawn` and not `spore-host:role=service` (spawn
v0.188.0). A bucket an older deploy made carries only `spawn:managed=true`, or
no tags, so it's kept. Under its default name you can
[adopt](#adopting-older-resources) it.

**The self-removal is still report-only.** It logs the plan and creates or
deletes nothing, and `spawn reaper deploy --self-removal reap` reports too
([spawn#1761](https://github.com/spore-host/spawn/issues/1761)). The default
is `report`. The operated reaper never removes itself. To remove a reaper by
hand, use `spawn reaper teardown`; see
[The TTL reaper](./guides/reaper.md#removing-it).

### lagotto

**What it creates:** per region, the capacity-poller function
`lagotto-capacity-poller`, its log group and schedule; the tables
`lagotto-watches`, `lagotto-match-history` and `lagotto-scheduled-launches`;
the artifact bucket `lagotto-lambda-<account>-<region>`; the topic
`lagotto-capacity-alerts`; per-launch schedules; and, account-wide, the roles
`lagotto-capacity-poller-role` and `lagotto-capacity-poller-scheduler-invoke`,
`lagotto-instance-role` with its instance profile, and the policy
`lagotto-cli-user`.

**Who decides it's idle:** the deployed poller, per region. A region is
active while there's an active watch, a pending or retrying scheduled launch,
a held capacity reservation, or a SageMaker job running for a watch. A region
with no poller (`lagotto watch --local` only) is never judged idle.

**When it goes:** 24 hours after the last of those (`LAGOTTO_IDLE_GRACE` on
the function changes the grace). The poller then takes the region's teardown
lease, checks again, and removes its region: the tables, any per-launch
schedules left, the artifact bucket, the topic, and last its own schedule and
schedule group. There's no switch to turn this off. A poller deployed before
v0.78.0 only reports until you redeploy it. **Match history is deleted with
the teardown** (owner decision). Export it first with
`lagotto history export --region <region> --out history.jsonl`, in each
region.

`lagotto deploy --teardown`, `lagotto cancel` and
`lagotto setup --revoke-instance-role` also act only on what's tagged
`spore-host:managed-by=lagotto` (lagotto v0.84.0,
[lagotto#412](https://github.com/spore-host/lagotto/issues/412)).

The full order, and the one-shot jobs that delete the poller's function
(+92 min) and log group (+107 min), are in lagotto's
[DEPLOYMENT.md](https://github.com/spore-host/lagotto/blob/main/DEPLOYMENT.md#idle-teardown-what-lagotto-removes-when-nothing-is-active).
The account-wide resources stay for the CLI (see
[What stays after a tool's teardown](#what-stays-after-a-tool-s-teardown)).

::: tip Why the log group goes last
Lambda's final log flush recreates a deleted log group within seconds,
untagged and with no retention. So each tool deletes its function first and
its log group about 15 minutes later.
:::

### calque

**What it creates:** the `calque-pool-worker` and `calque-fleet-worker` roles,
per-run `calque-real-run-*` roles, their instance profiles, pool and run
queues, the `calque-nfs-sg` security group, AMIs baked by `calque ami bake`,
and objects under `runs/`, `fleet/` and `ami-bake/` in buckets you name.

**Who decides it's idle:** spawn's reaper. calque launches through spawn
pools, so its activity counts as spawn's (`pkg/calquefootprint`). calque also
marks its own lease item, `tool#calque#global` in `us-east-1`, before it
creates anything (calque v0.9.0). The account-idle sweep judges calque on
that item, its footprint and its workers.

**When it goes:** 24 hours after calque was last active, the sweep reports
calque's teardown, or deletes it when `REAPER_CALQUE_IDLE=reap`
(`spawn reaper deploy --calque-idle reap`, from spawn v0.187.0). The default
is `report`, and calque's part runs only while the account-idle sweep isn't
`off`. Reap runs under calque's own lease. It deletes calque's queues, worker
roles and instance profiles, and `calque-nfs-sg`, each read again right
before its delete. It never deletes calque's instances, AMIs, snapshots or
the objects in your buckets. For those, and where no reaper runs,
`calque teardown` is the path (below).

### truffle

truffle creates nothing in your account. It only reads (instance types,
prices, quotas, capacity).

## What stays, and why

### The two permanent pieces: what `spawn setup-account` provisions

`spawn setup-account` is the one admin step. It creates the only two things
spore.host keeps in an account while it's set up: two customer-managed
policies, both permanent account setup, tagged `spore-host:managed-by=spawn`
and `spore-host:permanent=true`:

- **`spore-host/spawn-instance-boundary`**, the permissions boundary that caps
  every role spawn creates (see
  [The permissions boundary](./reference/iam-permissions.md#the-permissions-boundary)).
  Deleting it while any role still uses it would leave those roles uncapped.
- **`spore-host/spawn-user-lifecycle`**, which grants spawn users the
  lifecycle-lease actions. An administrator attaches it to the groups or roles
  spawn users sign in with (see
  [The lifecycle lease](./reference/iam-permissions.md#the-lifecycle-lease)).
  Like the boundary, it's permanent account setup: an administrator attached
  it, and deleting it would break their setup.

No idle teardown, `spawn cleanup` or `spawn teardown` deletes either.
`spawn footprint` classes both `permanent`. `spawn setup-account --remove` is
the only way either goes. An administrator runs:

```sh
spawn setup-account --remove          # prints the plan; deletes nothing
spawn setup-account --remove --yes    # deletes
```

`--remove` refuses, and deletes nothing, while any role or user still has the
boundary as its permissions boundary. It names those roles, so you can delete
them first (`spawn teardown --plan`, `spawn cleanup --instance-roles`). It also
refuses in spore.host's infra account.

Otherwise it deletes in this order:

1. The user policy. It's detached from every group, user and role it's
   attached to, then its older versions are deleted, then the policy.
2. The boundary, last. Its use is read again first, then its older versions
   are deleted, then the policy.

### What persists while you're onboarded

An account onboarded to the spore.host portal or to the operated reaper keeps
what connects it:

- **`spore-portal-onboard`**, the role the portal uses in your account. It's
  created by `spawn onboard` or the portal's CloudFormation quick-create. It's
  also the record that you consented, so nothing removes it automatically.
  When you leave:

  ```sh
  spawn setup-account --remove --offboard          # plan
  spawn setup-account --remove --offboard --yes    # deletes it with the two policies
  ```

  This deletes the role's inline policies, its attachments, then the role. If
  the role was made by the CloudFormation quick-create stack, `--offboard`
  refuses and names the stack. Delete that stack instead
  (`aws cloudformation delete-stack --stack-name spore-portal-onboard`), which
  also removes its phone-home function. Offboarding in your account doesn't
  change the portal's own record of it
  ([spore-host#602](https://github.com/spore-host/spore-host/issues/602)).
- **The reaper's member-account stack** (`spawn-ttl-reaper-ec2`, from
  `ttl-reaper-cross-account-role.yaml`), with the roles `spawn-ttl-reaper-ec2`
  and `spawn-ttl-reaper-ec2-events`. It's what lets a central reaper cover your
  account. Remove it when you leave, with
  `aws cloudformation delete-stack --stack-name spawn-ttl-reaper-ec2`.

Nothing in a spore.host account may reach 942542972736, so all cleanup runs
inside the account it cleans: each tool's backstop, plus your own CLI.

### What stays after a tool's teardown

These are left behind on purpose, and named in the teardown's log:

- **lagotto's account-wide resources:** the roles
  `lagotto-capacity-poller-role` and
  `lagotto-capacity-poller-scheduler-invoke`, `lagotto-instance-role` and its
  instance profile, the policy `lagotto-cli-user`, and each region's
  `lagotto-teardown` schedule group. A poller removes only its own region,
  and the invoke role and the group ran its self-removal jobs, so they can't
  delete themselves. lagotto's [lazy last mile](#the-lazy-last-mile) removes
  them once no region has a poller or a pending job and the account has been
  idle for 24 hours. `lagotto teardown --iam-roles` removes them at once.
- **`lagotto-cli-user`, while anything is attached to it.** lagotto never
  detaches it. Detach it yourself if you mean to remove it.
- **spawn's self-hosted reaper:** the role `spawn-reaper-teardown-invoke` and
  the group `spawn-reaper-teardown`, which `spawn reaper teardown` removes.
- **The lease table `spore-host-lifecycle`.** It's shared by every tool. A
  teardown in reap mode deletes it only once no tool's item is left in it.

### Your data is never deleted automatically

Your data stays unless you opt in to deleting it:

- a `spawn-results-*` bucket that holds objects;
- any bucket spawn didn't create;
- AMIs and snapshots, including calque's baked images;
- a workstation key pair;
- an Elastic IP spawn didn't allocate.

The footprint classes all of these `user-data`, and no teardown deletes them.
A results bucket goes only once it's provably empty. To expire results by
rule, see [Keeping results](./guides/results-retention.md).

## Inspect what's there

Each tool lists what it created. Run it with nothing active to see exactly
what remains:

```sh
spawn footprint --all-regions
lagotto footprint --all-regions
calque footprint --all-regions
```

`-o json` gives every resource in the shared footprint schema, with these
fields:

- its **ownership**: `tagged` (`spore-host:managed-by=<tool>`, the only
  thing that makes a resource a tool's) or `foreign` (listed, never deleted:
  another tool's, or one that only the tool's name or a legacy tag matched);
- its **class**: `permanent`, `user-data`, `active`, `residue` or `litter`;
- whether it's **deletable**, and why.

The schema still defines a third ownership, `legacy-name`, but no tool
reports it: name-only matching was retired in spawn v0.188.0, lagotto v0.83.0
and calque v0.11.0
([spawn#1658](https://github.com/spore-host/spawn/issues/1658),
[lagotto#329](https://github.com/spore-host/lagotto/issues/329),
[calque#230](https://github.com/spore-host/calque/issues/230)). spawn and
lagotto list a name-only match as `foreign`. calque leaves it out and names
it in a warning.

## One claimer per resource

`spore-host:managed-by` is the claim. A legacy ownership tag
(`spawn:managed=true`, `spawn:created-by`, `lagotto:managed`,
`calque:managed=true`) counts only on a resource with no
`spore-host:managed-by`. A resource two tools claim is never deleted by
either. The delete guard keeps it, with the reason
`also claimed by <tool> (<key>)`
([libs#87](https://github.com/spore-host/libs/issues/87); spawn v0.188.0 and
lagotto v0.85.0 give that reason).

## Adopting older resources

A resource that only spawn's name or the old `spawn:managed=true` tag matches
(made by a spawn before v0.168.0, or by anyone) is `foreign`, and spawn never
deletes it. After you've reviewed it, `spawn footprint --adopt` tags it as
spawn's, so spawn manages it from then on
([spawn#1811](https://github.com/spore-host/spawn/issues/1811), from spawn
v0.187.0):

```sh
spawn footprint --all-regions --adopt                          # dry run: lists what it would tag, and why
spawn footprint --all-regions --adopt --yes --only <arn|name>  # tags only the rows you name
```

- **Without `--yes` it's a dry run** that writes nothing. It lists each row it
  would adopt, with the tags it would write, and each row it skips, with why.
- **`--yes` requires `--only`**, naming each row by its ARN or name. There's no
  way to adopt every candidate at once: a name match is no proof a resource
  is spawn's. A name two candidates share matches neither, so pass the ARN.
- **A candidate** is a `foreign` row of class `residue` or `litter` that no
  tool claims, with a name spawn's teardown registers (such as
  `spawn-instance-*`, `spored-instance-role` or `spawn-pool-*`), or the
  self-hosted reaper's artifact bucket under its default name.
- **It never adopts** user data, `permanent` or `active` rows, the two
  permanent pieces, anything tagged `spore-host:role=service` (spore.host's
  own live service), `spore-host:permanent=true` or `spore-host:managed-by`,
  anything another tool claims, CloudFormation stacks, Scheduler schedules,
  instances, a name spawn doesn't register, or a type spawn registers no
  names for (Lambda functions, log groups, tables, event buses and rules, SNS
  topics, FSx and Spot requests). `spawn reaper deploy` tags a self-hosted
  reaper's own function, rules and log group when you redeploy it.
- **It refuses** an incomplete footprint and spore.host's infra account.
- **Each row is read again** right before its write, and skipped if it
  changed. It writes `spore-host:managed-by=spawn`, `spore-host:scope`,
  `spore-host:schema=1`, `spore-host:created` and `spore-host:adopted`, and
  never overwrites a `spore-host:*` value.

Adopting is a human review step. No reaper or Lambda runs it. Check that each
row is really spawn's before you name it.

lagotto and calque have no `--adopt`. `lagotto setup` and `lagotto deploy` tag
what an older lagotto made. calque refuses to use a resource that has its
name but no `spore-host:managed-by`, and its error prints the command that
tags it.

## Tear down by hand

The same plan the automatic teardown uses, run yourself:

```sh
spawn footprint --all-regions -o json > plan.json
spawn teardown --plan plan.json                 # report: re-checks, deletes nothing
spawn teardown --plan plan.json --mode reap --yes

lagotto footprint --all-regions -o json > lagotto.json
lagotto teardown --plan lagotto.json            # report
lagotto teardown --plan lagotto.json --mode reap --yes

calque footprint --all-regions -o json > calque.json
calque teardown --plan calque.json              # report
calque teardown --plan calque.json --mode reap --yes
```

Every resource is read again before anything happens to it. Anything in use
is kept, along with everything it depends on. `--mode reap` takes the
shared-account lease; spawn's does from v0.185.0
([spawn#1796](https://github.com/spore-host/spawn/issues/1796)). Other ways
to remove things by hand:

- `lagotto teardown --iam-roles` removes lagotto's account-wide roles, its
  instance role and profile, `lagotto-cli-user` once nothing is attached to
  it, and each region's empty `lagotto-teardown` group. It refuses while any
  region still has a poller or a pending one-shot job.
- `spawn cleanup` removes spawn's shared infrastructure, only what's tagged
  `spore-host:managed-by=spawn`.
- `spawn reaper teardown` removes a self-hosted reaper.
- `spawn setup-account --remove` removes the two permanent pieces.

## Shared accounts: the lifecycle lease

Before spawn, lagotto or calque creates anything a teardown could delete, it
marks itself active in the DynamoDB table `spore-host-lifecycle`. There's one
table per region, plus `us-east-1` for account-wide IAM. A teardown takes the
lease, with an epoch and a fencing token, and checks again before deleting. A
launch that starts while a teardown holds the lease waits for it.

An account whose users can't write the table is "lease unavailable". It's
never idle-torn-down, because nothing would stop a teardown racing a launch.
`spawn setup-account` creates the policy `spore-host/spawn-user-lifecycle`
for this; attach it to your spawn users. `spawn doctor` shows whether the
lease is writable, in its "idle teardown" check.

## The report-then-reap rollout

Every deletion path shipped in report mode first, logging exactly what it
would delete. Each was switched to reap in a later release of its own, one
tool at a time (see the status at the top of this page). A path that isn't
switched yet runs `reap` as `report`, and says so.

## The lazy last mile

A teardown can be interrupted, and the jobs and roles that ran it can't
delete themselves. So after a command, a spore.host CLI checks whether a
teardown in this account was left unfinished. This is the lazy last mile,
shared through `libs/lastmile`. spawn, lagotto and calque all run it.

- **When it runs:** at most once every 6 hours per account, using your own
  credentials. spawn and lagotto give it 30 seconds; calque adds at most
  3 seconds to a command. lagotto and calque run it after a command whether
  it succeeded or failed (lagotto from v0.84.0,
  [lagotto#414](https://github.com/spore-host/lagotto/issues/414)). spawn
  runs it only after a command that succeeded.
- **What it does:** lagotto's reaps by default, from v0.81.0. It removes
  lagotto's account-wide resources and the empty `lagotto-teardown` groups
  once no region has a poller or a pending job and the account has been idle
  for 24 hours, and closes empty lease tables. It claims nothing it can't
  finish: first it checks, changing nothing, that your credentials allow
  every delete and lease write. spawn's and calque's only report, even with
  `SPORE_LASTMILE=reap`. They report stale leases and empty lease tables,
  and spawn's also a self-hosted reaper's leftover invoke role and schedule
  group.
- **Where it says so:** its lines go only to the debug log: `--verbose` for
  spawn and lagotto, `CALQUE_DEBUG=1` for calque. A lagotto run that
  removed something also prints one line on stderr, at any verbosity, from
  `lastmile.NoticeLine` (lagotto v0.82.0):
  `lagotto: removed 2 unused lagotto resources (idle 24h): …; set SPORE_LASTMILE=report to keep them`.
- **What it never does:** it never changes a command's exit status or stdout.
  spawn and lagotto skip it after their own `footprint`, `teardown` and
  `doctor`, and after `help`, `version` and completion. spawn also skips it
  after `cleanup` and `reaper`. calque runs it only after `analyze`, `smoke`,
  `real`, `ramp`, `pool`, `ami` and `spawn-run`.
- **Turning it down:** `SPORE_LASTMILE=off|report|reap`. Unset means `reap`
  for lagotto and `report` for spawn and calque. `report` deletes nothing,
  `off` stops it, and an unknown value is `report`.

## Opting out

| To | Set |
|---|---|
| Turn spawn's account-idle sweep off, or back to report | `spawn reaper deploy --account-idle off` (or `report`) |
| Keep calque's part of the sweep reporting | `spawn reaper deploy --calque-idle report`. It takes `report` or `reap`, not `off`; `--account-idle off` turns calque's part off too |
| Give spawn a longer grace | `spawn reaper deploy --account-idle-grace 72h` |
| Stop a self-hosted reaper removing itself | `spawn reaper deploy --self-removal off` |
| Change lagotto's grace | `LAGOTTO_IDLE_GRACE` on `lagotto-capacity-poller`, a Go duration such as `72h` |
| Keep the CLI last mile from deleting | `SPORE_LASTMILE=report` |
| Turn off the CLI last mile | `SPORE_LASTMILE=off` |

A `spawn reaper deploy` without one of these flags keeps what the function
has.

lagotto's idle teardown has no off switch. `LAGOTTO_IDLE_GRACE` only changes
its grace, and `lagotto deploy` doesn't set it. A deploy that
rewrites the function's configuration drops it, so set it again after
deploying.

An account that never grants the lease (no `spore-host/spawn-user-lifecycle`
attached) is never idle-torn-down by spawn. It isn't a supported way to opt
out, because what spawn leaves there then stays until you run the commands
above.
