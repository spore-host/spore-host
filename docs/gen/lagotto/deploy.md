## `lagotto deploy`

Stand up lagotto's hosted capacity poller (DynamoDB, SNS, Lambda, EventBridge
Scheduler) in your OWN AWS account, so watches are serviced server-side — armed
once, then hands-off — instead of depending on a foreground 'poll --daemon' that
dies when your laptop sleeps.

It downloads the published capacity-poller Lambda artifact for the given
--version, uploads it to a bucket in your account, and then creates or converges
the three poller resources with direct AWS API calls (#154): the SNS alerts
topic, the poller Lambda and its EventBridge schedule. Re-runs are incremental —
a --version bump is a fast code-only update — and a deploy never switches the
schedule off, so it can't stop a running poller.

The poller schedule is created ENABLED at the idle cadence, once an hour (about
720 invocations a month): the poller is also the region's idle backstop, which
judges the region idle and, after the 24 h grace, removes lagotto there, itself
included (lagotto#348, lagotto#328); a deploy restarts that grace. The first
'lagotto watch' sets it to every 5 minutes. When no
active watches or pending scheduled launches remain, the poller slows it back to
once an hour rather than disabling it, and arming a watch sets it back to every
5 minutes (lagotto#323). A schedule an older lagotto left DISABLED (deployed,
never watched) is switched on. A deploy that has to write the schedule (to
switch it on, update its target or move it) writes it every 5 minutes, whatever
cadence it read, so it never slows a watch armed while it ran; the poller's
next run slows it to hourly if nothing is watched.

CloudFormation is no longer used. The template is still shipped as an optional
declarative path for IaC/enterprise consumers — see DEPLOYMENT.md. If you have an
older CloudFormation-deployed stack, this command adopts its resources
automatically (they all have fixed names) and tells you how to detach the stack
with --migrate-from-cloudformation.

Deploy refuses, before it changes anything, when the poller role's
lagotto-runtime-policy does not grant the teardown lease (lagotto#363): this
release's poller refuses every scheduled launch it cannot mark, and a one-shot
that fired meanwhile would be lost. Run 'lagotto setup' as an administrator
first. A first deploy, before any setup wrote that policy, goes ahead.

Deploy also creates the poller's CloudWatch Logs log group
/aws/lambda/lagotto-capacity-poller before the function, with a 30-day retention
and the lagotto:managed=cli tag, so Lambda never creates an unowned one. A group
that already exists is tagged, and given the retention only if it has none.

Everything deploy creates is tagged spore-host:managed-by=lagotto (with
spore-host:scope, :created, :schema, :component and :owner, your aws:userid),
and resources an older lagotto created without those tags gain them. Schedules
cannot be tagged, so the poller schedule lives in the tagged EventBridge
Scheduler schedule group "lagotto", which deploy creates. A schedule an older
lagotto left in the "default" group is moved: created in "lagotto", then deleted
from "default". It stays in "default" (deploy says why) while a legacy
CloudFormation stack owns it or the IAM policies predate the group: run 'lagotto
setup' and then deploy again.

Use --teardown to delete the poller's schedule (in either group), Lambda, log
group and SNS topic in this region, then the schedule group once nothing is left
in it, and then the default artifact bucket lagotto-lambda-&lt;account&gt;-&lt;region&gt; with every object version in
it. The bucket is deleted only when this account owns it and it carries the
lagotto:managed=cli tag, which deploy writes when it creates the bucket and
back-fills on an existing default-named bucket. A --lambda-bucket you supplied
is never tagged or deleted. --teardown deletes nothing in a region a
CloudFormation stack owns: one where any of lagotto's resources (the poller
function, its topic or log group, the artifact bucket or a table) is tagged
aws:cloudformation:stack-name by a stack that is not gone, or by one that cannot
be read. Delete the stack, then run 'lagotto teardown' (lagotto#348). It also
refuses when it cannot read the tags of the poller function, its log group or
topic. A default bucket whose tags it cannot read is kept, with the reason, and
the rest is deleted; one another account owns is not this account's to delete
(lagotto#368).

```
lagotto deploy [flags]
```

**Flags:**

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--environment` |  | string | `production` | Environment tag (production, staging, development) |
| `--lambda-bucket` |  | string |  | S3 bucket for the Lambda artifact (default: lagotto-lambda-&lt;account&gt;-&lt;region&gt;, created if absent) |
| `--migrate-from-cloudformation` |  | bool |  | Detach the legacy --stack-name stack from every resource it owns (retain-only change set, verify, delete) before deploying |
| `--region` |  | string |  | AWS region (default: from your AWS config) |
| `--stack-name` |  | string | `lagotto` | Legacy CloudFormation stack to detect/migrate from (the poller's own resources have fixed names) |
| `--teardown` |  | bool |  | Delete the poller, its log group, SNS topic, schedule and lagotto-managed artifact bucket instead of deploying them |
| `--version` |  | string | `dev` | lagotto release version to pull the poller Lambda from |
| `--yes` | `-y` | bool |  | Skip the confirmation prompt |

