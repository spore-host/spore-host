## `lagotto teardown`

Delete the DynamoDB tables lagotto uses in one region (--region, else your
configured region): lagotto-watches, lagotto-match-history and
lagotto-scheduled-launches. 'lagotto deploy' creates all three with the poller;
'lagotto watch --local' creates the first two in a region with no poller (for a
local 'lagotto poll --daemon'). 'watch', 'launch' and 'setup' create none in a
region with no poller (lagotto#325).

A deployed poller deletes these tables itself (lagotto#326, lagotto#328): once
nothing lagotto manages has been active in its region for 24 h, its idle
teardown removes them, whatever they hold, with the rest of lagotto in that
region (the artifact bucket, the topic, the poller's schedule and, by one-shot
jobs, the poller and its log group). A watch, a launch or a redeploy there
restarts the 24 h. In a region with no poller (where only 'lagotto watch
--local' ran) nothing deletes them automatically. AUTO_DELETE_TABLES=true, set
on the poller's function by hand ('lagotto deploy' never sets it), is an older
opt-in that deletes the tables alone as soon as they are empty, with no grace
and no teardown lease, and leaves the poller running. Run this to remove them
sooner, or where there is no poller. The match history is deleted with them:
keep it with 'lagotto history export' first.

It deletes nothing in a region a CloudFormation stack owns (lagotto#348): one
where any of lagotto's resources, the poller function, its topic or log group,
the artifact bucket or a table, is tagged aws:cloudformation:stack-name by a
stack that is not gone, or by one that cannot be read. The stack's poller uses
these tables. Delete the stack, then run this. It also refuses when it cannot
read a table's tags, or cannot resolve the AWS account or its partition, which
name the topic, log group and bucket whose tags it reads.

By default it refuses to delete tables that still hold records, so you don't lose
match history or a pending scheduled launch; pass --force to delete regardless.
A table is deleted only when it is tagged spore-host:managed-by=lagotto and not
spore-host:role=service (spore.host's own service): one that only has
lagotto's name is not lagotto's, and is left in place and reported
(lagotto#329). 'lagotto setup' tags the tables an older lagotto made. A table
that does not exist is skipped.

Before deleting the tables it deletes the per-launch EventBridge Scheduler
schedules 'lagotto launch' creates (lagotto-launch-sl-*): every one a
scheduled-launch record names, and the poller's retries of it, in lagotto's
schedule group "lagotto" or the "default" group (where schedules created before
lagotto#324 are), and every one with that prefix in "lagotto", including any
whose record is gone. One in "default" that no record names is left in place
and reported: a schedule takes no tags, so it has only lagotto's name, which is
not lagotto's to go by (lagotto#329). Then it deletes the "lagotto" schedule
group if nothing is left in it (a deployed poller's schedule keeps it). The scheduled-launches table is the only record of those schedules, and a
cron schedule never removes itself, so deleting the table first would leave it
firing indefinitely. A schedule that no longer exists is reported, not an error.
With --force this cancels any pending scheduled launch. If the schedules cannot
be listed or deleted (scheduler:ListSchedules, scheduler:DeleteSchedule,
scheduler:DeleteScheduleGroup), teardown stops before deleting any table.

--iam-roles also deletes the two IAM roles 'lagotto setup' and 'lagotto deploy'
create (lagotto-capacity-poller-role and lagotto-capacity-poller-scheduler-invoke),
with their policies, and the instance role 'lagotto setup' creates for launches
(lagotto-instance-role, with its instance profile), plus the instance profile setup
created for each role authorized with --instance-role (the role itself is yours and
is left in place). The roles are account-global and shared by the poller in every
region, so this first checks every region enabled in the account and refuses, before
deleting anything, while a poller still exists in any of them (remove each with
'lagotto deploy --teardown --region &lt;region&gt;') or when a region cannot be checked.
--force does not override that check.

--iam-roles also deletes the customer-managed policy lagotto-cli-user that
'lagotto setup' writes for the people who run lagotto (lagotto#232), once nothing
is attached to it: while any user, group or role has it, it is kept and reported
(detach it yourself first if you mean to remove it). A policy of that name not
tagged spore-host:managed-by=lagotto, or without lagotto's lagotto:managed=cli
tag, is left in place and reported.

--iam-roles also deletes each region's empty lagotto-teardown schedule group
(lagotto#382). A poller's idle teardown leaves it: its one-shot jobs, which
remove the poller's function and log group, run from it as the invoke role.
Only a group tagged spore-host:managed-by=lagotto is deleted, and only once no
schedule is left in it, listed again right before the delete (deleting a group
deletes its schedules). A job still pending in any region refuses the whole
run, the IAM roles included; a group of that name without lagotto's tag is left
in place and reported. It then waits, up to 2 minutes, until each deleted
group is gone rather than DELETING, so that 'lagotto footprint' no longer
lists it; one still DELETING then is reported, and EventBridge Scheduler
finishes it.

The account-wide resources are removed by one code path, the same one the lazy
last mile uses (lagotto#340, #346): under lagotto's global teardown lease
(tool#lagotto#global in the spore-host-lifecycle table of the partition's control
region: us-east-1, or us-gov-west-1 in GovCloud), and only while
no region has a poller, a pending one-shot teardown job, or a lagotto lifecycle
item that is in use or held by a live teardown, all re-checked before each
delete; and never while a setup, deploy, watch or launch is running (one that
starts meanwhile waits for it, and the re-check then gives the lease back).
That check also runs before anything is deleted, so a refusal changes nothing.
A run that fails partway leaves the teardown marked incomplete, with no lease:
nothing waits for it, and the next run carries it on.

Once the tables are gone, and no poller is left in the region, teardown also
finishes lagotto's item in that region's spore-host-lifecycle table (left
ACTIVE by deploy and watch), which would otherwise keep the account-wide
resources.

--plan &lt;file|-&gt; takes the other path (lagotto#325): it executes a footprint,
the JSON 'lagotto footprint -o json' writes, through the shared spore.host
teardown executor, and none of the above applies (--force and --iam-roles are
refused with it). It first takes the footprint again, of the plan's regions (of
every region when the plan names an account-wide resource), and keeps whatever
is active in either, and everything an active resource depends on: a pending
launch's schedule group, the role an active poller runs as. The rest is deleted
in dependency order (a profile before its role, a schedule before its group,
the poller before its role, topic and tables, each log group after every
function), each one re-checked first: one that is gone is skipped, and one
whose tags or class changed since the plan is refused. Only a resource tagged
spore-host:managed-by=lagotto, with lagotto's name, is ever deleted; never one
tagged spore-host:role=service or spore-host:permanent=true, a foreign one (one
with only lagotto's name among them, lagotto#329), a capacity reservation, a
training job or the legacy stack. When one is not removed, nothing it depends
on is tried.

--mode report, the default, deletes nothing and says what reap would delete.
--mode reap deletes and needs --yes. It first takes the teardown lease
(lagotto#326) in every region it deletes in, so another user's deploy, watch or
launch there waits for it, or stops it before its next delete. A region where
something is in use, or another teardown holds the lease, refuses the whole
run before anything is deleted. The plan's account-wide steps run last, through
the account-wide teardown described above for --iam-roles: while any region
still has a poller, a pending one-shot job or a live lifecycle item they are
kept, and reported as such. Use -o json for the outcome of every step.

```
lagotto teardown [flags]
```

**Flags:**

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--force` |  | bool |  | Delete even if the tables still contain records |
| `--iam-roles` |  | bool |  | Also delete lagotto's account-global IAM roles (the poller's two and its instance role), the lagotto-cli-user policy (once nothing is attached to it) and each region's empty lagotto-teardown schedule group, under the global teardown lease; refused while a poller, a pending teardown job or a live lifecycle item exists in any region |
| `--mode` |  | string | `report` | With --plan: report (say what would be deleted; the default) or reap (delete; needs --yes) |
| `--plan` |  | string |  | Execute a footprint plan: the JSON 'lagotto footprint -o json' writes, from a file or - for stdin |
| `--yes` |  | bool |  | With --plan --mode reap: confirm the deletion |

