# Changelog

Notable changes to the **spore.host shared infrastructure** repo — the hosted
REST API, dashboard, Python SDK, deployment automation, AMI builds, the
`spore-bot` Slack/Teams Lambda, and the documentation site.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Unlike the CLI tools (truffle/spawn/lagotto), this repo is **not tag-released** —
its Lambdas and site deploy continuously — so changes are grouped under
`Unreleased` until a milestone warrants a dated section. See the per-tool repos'
own changelogs for CLI releases.

## [Unreleased]

### Security

- **The CLI docs sync opens its PR with a GitHub App token, not a PAT**
  (`sync-cli-docs.yaml`). The `spore-host-docs` App is installed on this repo
  alone, and each run mints a token limited to contents and pull requests
  here (`DOCS_APP_CLIENT_ID`, `DOCS_APP_PRIVATE_KEY`). The `DOCS_SYNC_TOKEN`
  PAT it replaces reached every repo its owner could and expired. lagotto and
  truffle dispatch the sync with the same App.

- **CI builds, tests and vuln-scans with Go 1.26.12** (`ci.yml`,
  `security.yml`), for the Go advisories published 2026-12-08 and fixed in
  1.26.12: GO-2026-7037, GO-2026-7039, GO-2026-7049 and GO-2026-7051. It was
  1.26.11. `lambda/spore-bot` and `lambda/accountlifecycle` move to
  `golang.org/x/net` v0.64.0 (from v0.62.0, with x/sys v0.50.0 and x/text
  v0.44.0), for CVE-2026-97044 and CVE-2026-97047, which had failed the Trivy
  scan on main since 2026-12-15. All five Lambda modules scan clean under
  1.26.12.
- **spore-bot's `/notify` accepts only a SigV4-signed request from the instance it names** (`lambda/spore-bot`, `infra/tofu/spore-bot`, #702). It authenticated nobody: anyone who knew a workspace ID could post their own text, links included, into that workspace's channel webhook as spore-bot, and with a registered instance ID could DM or SMS its users. Now the caller must be the named instance's own role session (`assumed-role/<role>/<instance_id>`), as verified by Lambda through a new AWS_IAM Function URL on a `notify` alias (`notify_url`). An unsigned `/notify`, which is every one through the public URL the chat platforms use, gets a 401. DMs and SMS also need the instance's registrations to place it in the signer's account, and an instance registered only under another account is refused. Caller-written text is length-capped, stripped of control characters and escaped for Slack mrkdwn, and malformed DNS names and regions are dropped. The hosted bot is decommissioned (`public_endpoint_enabled = false`), so nothing is reachable today. Before it is re-enabled, spawn must sign spored's notifications and send them to `notify_url`.
- **SECURITY.md describes the code as it is now** (#710). It's rewritten after the #649 fixes shipped in spawn v0.164.0/v0.165.0 and lagotto v0.70.0, and each section names the repo path that implements it. It covers:
  - what leaves your account (default-on DNS registration included);
  - what the spored role can and can't reach;
  - the permissions boundary and `spawn setup-account`;
  - IMDSv2, security groups (Windows' open-by-default RDP/SSH included), session tokens and sealed plugin pushes;
  - signed spored manifests and plugin signatures;
  - the lagotto poller's IAM and owner-keyed watches;
  - the decommissioned spore-bot behind `SPAWN_EXPERIMENTAL_CHAT`;
  - the reaper's guarantee by deployment mode.

  It links the eight published #649 advisories. Reporting now goes to GitHub private vulnerability reporting only: the email contact and the 48-hour promise are gone.

  `docs/reference/iam-permissions.md` no longer says released spawn can't provision the boundary, and `docs/architecture.md` lists the DNS registration among what leaves your account.
- **The portal role is read-only** (`infra/tofu/portal-oidc`, `web/portal/iam`, #701, #678). The 1.0 portal lists instances, shows prices and quotas, and builds CLI commands to copy (#645). Actions come after 1.0. `spore-portal-launch` now has one inline policy, `PortalReadOnly`, with `ec2:DescribeInstances`, `ec2:DescribeTags`, `ec2:DescribeSpotPriceHistory` and the two `servicequotas` reads. `RunInstances`, `CreateTags`, `iam:PassRole` and all of SSM are gone. That closes two problems by design. Any identity in `allowed_globus_subs` could open a shell on every `spawn:managed` instance in the dev account (#701). Unconditioned `ec2:CreateTags` on `*` could tag any instance `spawn:managed=true` and so widen every grant scoped by that tag (#678). The role keeps its name. Its e2e twin `spore-portal-e2e` carries the same policy. The IAM fixtures now require launch, tag, pass-role, session, close-session and run-command to be denied, even on a spawn-managed instance. The real-AWS harness proves with real calls that the portal role can list a spawn-managed instance and is denied a launch, a tag and a session (DryRun where a call would change something). The harness launches its two t4g.nano test instances as `spore-portal-e2e-teardown`, through new setup grants on that role: only a tagged t4g.nano in us-east-1 from an Amazon image, tagged only within the launch, passing only `spored-instance-role`, to EC2 only. The live roles change with `put-role-policy` and `delete-role-policy` when this merges; the commands are on the PR.
- **The spore.host CloudFront distribution is in tofu, with security headers ready to switch on** (`infra/tofu/site`, #717). `EY67INS5HDFLU` had no IaC. The new root imports it, and its first apply changes nothing. Every setting is a variable rendered from the live config by `live-tfvars.sh`, which reads the output of two read-only describe calls and refuses a config with anything the module doesn't model. `security_headers = true`, a separate reviewed step, creates the docs.spore.host-style response-headers policy and attaches it: a CSP from `infra/tofu/site/csp.txt`, HSTS for two years with subdomains and no preload, `nosniff`, `X-Frame-Options: DENY`, a referrer policy, `Permissions-Policy` and `Cross-Origin-Opener-Policy`. The CSP allows `'wasm-unsafe-eval'` for the vendored Rive and asciinema-player runtimes and no third-party script origin. `web-ci.yml` checks every site build against it with `scripts/check_docs_csp.py`. The homepage's install tabs no longer use inline `onclick` handlers, which that check refuses. Moving the origin to S3 with OAC and blocking public access on the bucket are still open on #717.
- **The documented spawn IAM baseline caps the roles it lets spawn write, and keeps ownership tags fixed after creation** (`docs/reference/iam-permissions.md`). `iam:CreateRole`, `iam:PutRolePolicy` and `iam:AttachRolePolicy` on `spored*` / `spawn-instance-*` are now allowed only on a role whose permissions boundary is `spore-host/spawn-instance-boundary`. `AttachRolePolicy` is further limited to spawn's `spore-host/spored-*` policies and `AmazonSSMManagedInstanceCore`, and `CreatePolicy` to `spore-host/spored-*`. Explicit Denies refuse edits to the boundary policy and `DeleteRolePermissionsBoundary`. `ec2:CreateTags` is allowed on any resource only within a create request (`ec2:CreateAction`). On existing spawn-managed instances and Spot requests it is limited to `spawn:*` / `spore:plugin:*` keys, and an explicit Deny refuses writing or deleting the ownership keys (`spawn:managed` and the others listed) outside a create. `ec2:ModifyInstanceAttribute` and `ec2:DescribeTags` are removed, because the CLI calls neither. The boundary must be provisioned by spawn, and released spawn versions don't provision it yet; the page says so. The page also states what the boundary doesn't contain.
- **The hosted REST API's SMS webhook always checks Twilio's signature, a stored key hash no longer works as an API key, and a key can register a phone only for its own chat identity** (`lambda/rest-api`, #696, #697, #698).
  - `POST /v1/sms/incoming` required `TWILIO_AUTH_TOKEN` only when `SPORE_ENV` was production. A deployment that followed `infra/DEPLOY.md` (`SPORE_ENV=integ`, no token, a public Function URL) checked no signature at all, so anyone could post a reply that started an instance or extended its TTL. The token is now required everywhere. Without it the route answers 503. `SKIP_TWILIO_SIGNATURE` works only in a binary built with `-tags twilio_unsigned`, which no deploy uses. The signature is now checked against the decoded body and the full URL, including the query string, as Twilio signs it.
  - The plaintext-key fallback accepted any value. Presenting the SHA-256 stored as a row's key matched that row and "migrated" it under the hash of the hash, so a copy of the table gave working keys and the owner's real key stopped working. Only a value shaped like a key (`sk_…`) now takes the fallback. A row marked `key_format=sha256`, which migration now writes, is never accepted through it.
  - `POST`/`DELETE /v1/notifications/register` took `user_key` from the request, so any key holder could send another user's notifications, and the replies that act on their instances, to their own phone, or delete that user's registration. The identity now comes from the key's row (`user_key` attribute). A key without one can register nothing. A `user_key` in the body must match it, and the phone must be E.164. An SMS reply now acts only on an instance that spawn manages.
- **SECURITY.md no longer recommends `PowerUserAccess` plus unbounded IAM role writes**. It points to the baseline.
- **A link to the rebuilt portal can no longer choose the AWS role or the Globus app** (`web/portal`, #704). In a production build, `client_id` and `role_arn` come only from the build (`VITE_GLOBUS_CLIENT_ID`, `VITE_ROLE_ARN`). URL parameters and stored config are ignored for them, so a phishing link to the real page can't federate the user into another account, and an override can't stick for the tab. Only the dev server and the gate build, through `VITE_PORTAL_CONFIG_OVERRIDES=1` in `portal/.env.gate`, still accept them. A gate test fails if any other env file sets that variable. The portal isn't deployed yet, so nothing live changes.
- **The BYOA onboarding template drops Stop/Start/Terminate and tags only at launch** (`deployment/cloudformation/portal-onboarding-role.yaml`, #694). It now matches the live portal role, with no lifecycle grants. `ec2:CreateTags` requires `ec2:CreateAction=RunInstances`, and ownership keys can't be written on existing resources. `iam:PassRole` names the role (new `SporedInstanceRole` parameter, default `spored-instance-role`), not the instance profile; a stack that set `SporedInstanceProfile` passes `SporedInstanceRole` on its next update. A `Rules` assertion refuses deployment in account 942542972736 (spawn#1582).
- **The wildcard-cert script merges its grant into the cert bucket's policy instead of replacing the policy, and checks which account it runs in** (`infra/certs/provision-wildcard-cert.sh`, #695). Each run used to overwrite the whole policy, removing every other prefix's grant and any statement added by hand. It now changes only the `SporeInstanceRoleRead*` statement for the prefix it provisions, adds principals without removing any, and writes every other statement back unchanged. If it cannot read the current policy (for any reason except "no policy yet"), it stops without writing. It runs only in the cert-bucket account (966362334030 unless `CERT_BUCKET_ACCOUNT` says otherwise). It refuses 942542972736 and the caller's organization management account, as the caller or as a granted account, and the usage example no longer names 942542972736. Every S3 call passes `--expected-bucket-owner`. New `--dry-run` prints the merged policy and writes nothing; `--policy-only` stops after the policy.
- **CI checks the IAM policies in the docs** (`scripts/check_iam_doc_policies.py`, in the docs-build job). Every JSON block in the IAM reference and SECURITY.md must parse. No block may use `${aws:PrincipalAccount}` in a Resource, allow unconditioned `ec2:CreateTags`, or allow an IAM role write without an `iam:PermissionsBoundary` condition. Every cross-account CloudFormation template must carry the 942542972736 rule.
- **The spore.host homepage no longer loads JavaScript from a CDN** (`web/index.html`, #700). The terminal demo's asciinema-player 3.14.0 was fetched from cdn.jsdelivr.net with no Subresource Integrity, so a compromised or tampered response would have run on the spore.host origin, which the portal will share. The player is now vendored under `web/assets/vendor/asciinema-player/`, as Rive already is: unmodified, its npm tarball checked against the registry's integrity, provenance recorded in `LICENSE.txt`. Both files load with an `integrity` hash. A new test (`web/scripts/vendor.test.mjs`) fails if a published page loads a third-party script or stylesheet (Google Fonts CSS excepted), or sets an integrity value that doesn't match a vendored file.
- Build and test with Go 1.26.11 / 1.27.4: GO-2026-6859 (net/http: an HTTP/1 server crash from a `MaxBytesReader` header race), published 2026-11-11.
- **docs.spore.host sends security headers** (`infra/tofu/docs-site`, #703). A new CloudFront response-headers policy on the distribution adds a Content-Security-Policy, HSTS (two years, subdomains included, no preload), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` plus `frame-ancestors 'none'`, `Referrer-Policy: strict-origin-when-cross-origin`, a restrictive `Permissions-Policy` and `Cross-Origin-Opener-Policy: same-origin`. The CSP (`infra/tofu/docs-site/csp.txt`) allows only what a VitePress build uses: its inline scripts, inline styles, Google Fonts, `data:` icons and same-origin fetches. CI checks every docs build against that file. Live after `tofu apply`. The spore.host distribution is tracked separately in #717.

### Added

- **The live service is tagged `spore-host:role=service`** (#750, epic #752). Most service resources in the infra account carried only `spawn:managed=true`, which spawn also puts on workload litter, and a litter classifier marked 12 live ones as litter. Every deploy path here now adds `spore-host:role=service`, `spore-host:component=<id>` and `spore-host:deployed-by=<repo path>`, and keeps the existing tags:
  - `infra/tofu/dns-updater` and `infra/tofu/spore-bot` set them as provider `default_tags`; they reach the resources on the next `tofu apply`.
  - `infra/DEPLOY.md`'s manual steps pass `--tags` for the `spore-rest-api` function and role, the `spore-api-keys` and `spore-sms-pending` tables, and the dns-updater role and function.
  - `scripts/setup-teams-tables.sh` tags the two teams tables, new or existing.
  - The keys live in `scripts/lib/service-tags.sh`.
- **`scripts/retag-service-resources.sh`**, a one-off for the resources no deploy path reaches: hand-built ones (`spore-rest-api` and its role, `spore-api-keys`, `spore-sms-pending`, `spawn-ws-tickets`, the `spore-bot-*` tables, the infra account's lagotto tables, the hourly cost-history rule) and ones whose deploy path tags only on create (the `spawn-schedules-*` buckets and the spawn tables, roles, buckets and APIs). It is a dry run by default, `--apply` writes, `--profile` is required, and it refuses any account but 966362334030. It merges, never replaces, a bucket's tags, and prints a before/after table.
- **A real-AWS e2e harness for the rebuilt portal, with an independent leak check** (`web/portal/e2e-aws/`, #683). It launches two t4g.nano On-Demand instances in the dev account, through spawn-ts as the portal does. One is `spawn:managed=true`; the other is identical but without that tag. Both have a 15-minute TTL and a run-id tag, and a run is capped at two instances. On them it makes one real call per tag-gated grant in the portal's policy, in both directions: StartSession is allowed on the managed instance and denied on the control. Stop, Start and Terminate are denied on the managed instance, checked with EC2 DryRun (#678). It always tears down, then checks independently, by run tag and by time window, for instances, volumes, network interfaces, Elastic IPs, security groups, key pairs and SSM sessions left behind. A new offline gate fails any PR that adds a tag-gated grant the harness cannot prove. It runs nightly and on demand (`portal-e2e-aws.yml`, never on pull requests) and locally (`AWS_PROFILE=spore-host-dev make portal-e2e-aws`). It acts as a new `spore-portal-e2e` role, whose inline policies are the portal role's own; the nightly drift job now fails when they differ. A `spore-portal-e2e-teardown` role, trusted by GitHub OIDC on main only, observes and tears down. Both roles are in `infra/tofu/portal-oidc`.
- **Dependabot watches the operated Lambdas and both sites** (`.github/dependabot.yml`, #706). The gomod entries named `/spawn` and `/truffle`, directories that left with the CLIs' own repos, so rest-api, accountlifecycle, spore-bot and the portal phone-home and prober Lambdas got no update PRs. Neither did `web/` or `docs/`, which deploy on merge. All five Lambda modules (gomod) and `web/` and `docs/` (npm) are now covered. A CI check (`scripts/check_dependabot_coverage.py`) fails when a tracked manifest has no entry, or an entry names a directory without a manifest. `sdk/python/` is exempted as a stale copy of spore-host/python-sdk (#723).

### Fixed

- **`infra/DEPLOY.md` creates `spore-sms-pending` with the key the code uses, and an SMS reply no longer hides a failed lookup** (#727). Step 5 created the table with partition key `pk`, but spore-bot writes and rest-api reads and deletes by `pending_key`, so on a table built as documented every SMS reply was told "No pending notification" and every spore-bot write failed. It now uses `pending_key`, sets TTL with `update-time-to-live` (`create-table` has no TTL option, so the old command failed outright), and shows how to check an existing table's key. rest-api's lookup now logs a failed `GetItem` and tells the user it could not look the notification up, instead of treating any error as "no row".
- **A portal role created from the BYOA onboarding template can open a terminal session** (`deployment/cloudformation/portal-onboarding-role.yaml`, #726). Its `SSMSessionDocument` grant named `arn:aws:ssm:*::document/SSM-SessionManagerRunShell`, the account-less form that names only AWS-owned documents. That document is the account's own Session Manager preferences document, so every Connect would have failed with AccessDenied on `ssm:StartSession`, as the live portal role did until 2026-11-10. It is now scoped to the stack's account, and `AWS-StartInteractiveCommand` is granted as on the live role. A new portal gate (`web/portal/gates/iam-onboarding-template.test.ts`) fails when the template's session documents differ from the portal role's, or its instance target isn't gated on `spawn:managed`. Existing stacks pick it up on their next update.
- **A portal role created from the BYOA onboarding template can open a terminal session** (`deployment/cloudformation/portal-onboarding-role.yaml`, #726). Its `SSMSessionDocument` grant named `arn:aws:ssm:*::document/SSM-SessionManagerRunShell`, the account-less form that names only AWS-owned documents. That document is the account's own Session Manager preferences document, so every Connect would have failed with AccessDenied on `ssm:StartSession`, as the live portal role did until 2026-11-10. It is now scoped to the stack's account, and `AWS-StartInteractiveCommand` is granted as on the live role. A new portal gate (`web/portal/gates/iam-onboarding-template.test.ts`) fails when the template's session documents aren't exactly those two, with RunShell in the stack's account, or its instance target isn't gated on `spawn:managed`. Existing stacks pick it up on their next update.
- **Portal launches no longer fail with AccessDenied on iam:PassRole** (`infra/tofu/portal-oidc`). The grant named `role/<instance-profile-name>` (`spored-instance-profile`), a role that does not exist; PassRole is evaluated against the role *in* the profile, `spored-instance-role`. A new `spored_instance_role` variable carries it. The live policy in 435415984226 was corrected to the same document on 2026-11-10.
- **The portal terminal can open a session** (`infra/tofu/portal-oidc`). `PortalSSMSession` allowed `arn:aws:ssm:*::document/SSM-SessionManagerRunShell` (an empty account, the form for AWS-owned documents), but that document is the *account's own* Session Manager preferences document, so its ARN carries the account ID. Every Connect failed with AccessDenied on `ssm:StartSession`. It is now scoped to this account. Live policy corrected on 2026-11-10.
- **Instances launched with `--notify-platform teams` now send their Teams
  users DMs, and spore-bot no longer calls Slack's API with a Teams
  credential** (#596). `/notify` ran the Teams DM fan-out only for Slack
  notifications, so a Teams notification reached Teams users only through a
  channel webhook, if one was set. It also ran the Slack DM fan-out for every
  platform: for a Teams tenant it posted to Slack's `chat.postMessage` with
  the tenant's stored bot token, which for Teams is the Azure Bot client
  secret. DMs are now dispatched per platform: a Slack notification sends
  Slack DMs and, as before, Teams DMs to the instance's Teams users; a Teams
  notification sends Teams DMs only. Slack DMs go only to Slack users.

### Security

- **spore-bot accepts Teams requests only with Bot Framework authentication**
  (GHSA-ccj3-jfqj-m3mh). The Teams outgoing-webhook (HMAC) path is removed:
  a `/teams` request without a valid Bot Framework bearer token is refused, and
  a Teams workspace's `signing_secret` is never read. The token must now also
  carry a `serviceurl` claim equal to the activity's `serviceUrl`, have an
  expiry, and be signed by a key endorsed for the activity's channel, so the
  bot replies (with its own Bot Framework token) only to a service URL
  Microsoft vouched for. Replies go only to `https` service URLs, and the
  unauthenticated reply fallback is gone. spore-bot refuses to store a Teams
  `signing_secret` (admin API and every registry write), and its admin API
  sends a bot token to Slack only for a Slack workspace. `teams-setup.md` step
  3 no longer stores the bot's App ID, which is public, as the signing secret.
  If you followed it: remove that `signing_secret`, delete stored Teams
  conversation references (`teams_ref`), and rotate the Azure Bot client
  secret.
- **CI's security scanners run pinned and verified, and the CLI-docs sync no longer runs its input as shell** (`.github/workflows/security.yml`, `sync-cli-docs.yaml`, #707, #708). The Semgrep job ran the untagged `semgrep/semgrep` image; it now runs 1.185.0 pinned by digest. The gitleaks tarball was piped straight into `tar`; it is now checked against a pinned sha256 first, as spawn does. govulncheck was already pinned at v1.3.0. A new CI check (`scripts/check_workflow_pins.py`) fails a workflow that uses an action by tag, an image without a digest, `@latest`, `curl | tar` or `curl | sh`, or a downloaded release file without a pinned sha256. `sync-cli-docs`'s manual `cli` input is checked against `spawn`, `truffle`, `lagotto` and `all` and passed to the script through `env`. It used to be expanded into the script body, so `cli="spawn; <command>"` ran the command with the job's write token.
- **spore-bot workspace credentials are now sealed at rest** (#611, spore-host/spawn#868, Phase B): `seal_workspace_credentials` defaults to `true`, which creates `alias/spore-bot-secrets` and the hourly `spore-bot-seal-legacy-credentials` sweep. Every writer now seals, and existing plaintext is sealed within the hour. Never set it back to false.
- **The site and docs deploys run third-party npm code without access to AWS, and the site deploy removes files no build ships any more** (`.github/workflows/deploy-site.yaml`, `docs.yaml`, #699, #705). Each workflow is now two jobs. A build job, with a read-only token and no `id-token`, runs `npm ci --ignore-scripts`, the tests and the build, and uploads the result. A deploy job holds `id-token: write`, downloads that artifact, and runs only the AWS CLI. A compromised dependency can no longer mint the OIDC token that assumes the deploy role. The trust's `sub` (a push to `main`, no environment) is unchanged. The site deploy now deletes objects under `assets/`, `css/`, `app/` and `js/` that aren't in the build it just uploaded, for example old portal bundles and the legacy dashboard's `js/`. It leaves everything else in the bucket alone and lists every deletion in the job summary. It deletes nothing if the build lacks a page it must have or more than 500 objects would go (`scripts/prune_site_bucket.py`).
- **spore-bot stores and reads chat-platform workspace credentials encrypted
  at rest** (#611, spore-host/spawn#868). The signing secret, bot token,
  refresh token and incoming webhook URL of each `spore-bot-workspaces` item
  are sealed with the KMS key `alias/spore-bot-secrets`. Each is bound by
  encryption context to its field and its item, in the format spawn's
  `pkg/botsecret` writes.
  - The OAuth install seals each of its two items under its own key, and the
    admin API seals too.
  - Request verification (Slack and Teams), DMs, channel webhooks and the
    admin email lookup decrypt on use, and fail closed for a workspace whose
    value cannot be decrypted.
  - Values stored in plaintext still work, and spore-bot logs that once per
    field.
  - The key's alias is the switch. Until it exists, writes keep the
    plaintext format every deployed reader handles (logged once), so this
    and spawn's half deploy in either order.
  - An hourly sweep re-encrypts every plaintext value in place, with a
    conditional update per attribute that never overwrites a concurrent
    token refresh. There is no manual migration.
  - `infra/tofu/spore-bot` adds the key (rotation on, 7-day deletion window,
    key policy delegating to this account's IAM only, `prevent_destroy`) and
    `kms:Encrypt` for all four fields on `spore-bot-role`. It adds
    `kms:Decrypt` for the signing secret, bot token and webhook URL only,
    never the refresh token. Both grants are on the key ARN and conditioned
    on `kms:EncryptionContext:purpose`.
  - The alias, the sweep's EventBridge rule and its invoke permission are
    created only once `seal_workspace_credentials` is set true. Set it after
    both repos' readers are deployed (see the module README).
  - A new gate (`credentials_gate_test.go`) fails if the KMS grants and the
    fields the code seals and opens disagree.
- **The GitHub OIDC trusts of every CI role are written down and checked** (`infra/iam/github-oidc/`, #709). Most of these roles were created by hand, so nothing showed whether a trust pinned its `sub`: `GitHubActionsDocsDeployRole`, spawn's release and Lambda-deploy roles, the portal audit and teardown roles, and the spore-plugins and spawn-ts test roles. `trusts.json` records the trust each must carry: `aud` = `sts.amazonaws.com`, plus a `sub` of one exact ref or environment. A `v*` tag pattern is allowed only for spawn's release. A CI check (`scripts/check_oidc_trusts.py`) fails on a looser expected trust, or on a workflow here that assumes an unlisted role, runs on `pull_request`, or uses an environment its trust doesn't name. Run with `--live`, it compares saved `aws iam get-role` output against the inventory.

### Changed
- **The CLI docs sync PR merges itself once its checks pass** (#780,
  `sync-cli-docs.yaml`). The workflow turns on auto-merge (squash) for the PR
  it opens or updates, with the `spore-host-docs` App token, and the repo now
  allows auto-merge. Nothing used to merge it: #713 stayed open from
  2026-11-12 to 2026-12-27, and the site served spawn v0.163.2, lagotto
  v0.69.2 and truffle v0.63.1 through v0.184.0, v0.80.0 and v0.64.1. A sync
  that fails main's required checks (the docs build and link check among
  them) still waits for a person.
- **spore.host/app temporarily replaced by a placeholder while the web app is
  rebuilt** (#645). `/app/` (and every old `/app/#/…` deep link) now serves a
  static page that says the web app isn't available, and points to the spawn,
  truffle and lagotto install instructions, the quick start and the docs. The
  production build no longer bundles the old portal: `npm run build` only
  copies static pages, so no portal JavaScript is deployed. The old portal
  source moved to `web/legacy-app/`, unbuilt; its tests and typecheck still
  run. The homepage and For Developers "Dashboard" button, which led to a page
  that no longer exists, is now an "Install" button. The deploy's checks now
  assert the placeholder, not a hashed portal bundle.
- **The hosted spore-bot is off the internet by default** (#611, #644). Chat
  integrations are walled off for 1.0 and the hosted bot is being
  decommissioned. `infra/tofu/spore-bot` has a new `public_endpoint_enabled`
  variable, default `false`: it removes spore-bot's public Function URL and its
  public invoke permission, and with them the hourly credential-sealing sweep,
  which has nothing left to seal once the stored credentials are deleted. The
  function, its role, the tables, the KMS key and `alias/spore-bot-secrets`
  are kept, so the bot can return after 1.0 by setting it back to `true`.
- **The docs no longer present chat integrations as part of spore.host**
  (#611, #644). Slack, Microsoft Teams, Discord and spore-bot are walled off
  for 1.0, and the hosted spore-bot is being decommissioned. The Slack, Teams
  and Discord setup guides, the spore-bot tool page, Self-Hosting spore-bot and
  Rotating bot credentials now sit in a collapsed **Experimental: not part of
  1.0** sidebar section, each with a banner, and no longer point at the hosted
  endpoints. Their URLs are unchanged. The landing page, How it works, the
  Tools and Workflows overviews, the cheat sheet, the FAQ and the guides no
  longer recommend chat. Lifecycle Notifications now leads with what works
  without it: the spored log, and the `--completion-webhook-url` and
  `--spot-webhook-url` launch flags. The maturity page lists chat integrations
  as Experimental instead of spore-bot as Stable.
- **The portal and homepage no longer offer chat integrations** (#611, #644).
  Slack, Teams and spore-bot are walled off for 1.0. The portal's Slack
  surface ("Add to Slack") is gone from spore.host/app. The homepage drops the
  Spore-bot tool card, the "Slack & Teams control" highlight and lagotto's
  Slack bullet, and now reads "Five tools". The code is kept behind a
  build-time flag, `VITE_EXPERIMENTAL_CHAT=true`, which is off by default. A
  default build does not emit the Slack surface at all. The portal's Teams
  surface manages spore.host team sharing, not Microsoft Teams, and is
  unchanged.
- **OpenTofu state is remote and locked** (#580). Every `infra/tofu` root now
  keeps its state in `s3://spore-host-tofu-state-966362334030/<root>/terraform.tfstate`.
  The bucket is versioned, encrypted, private and TLS-only, and is created by
  `infra/tofu/state-bucket.sh`. State is locked with an S3 lock file, so there
  is no DynamoDB table. Until now each root's state was a gitignored file on
  whichever laptop last ran it. Only spore-bot's existed, on one machine, and
  it has been migrated. The other roots have no state yet: import their
  resources before the first plan (`infra/tofu/README.md`). Requires
  OpenTofu 1.10 or later.
- **`tofu` works with `aws login` credentials** (#580). `aws_profile` now
  defaults to empty, so the provider uses credentials exported with
  `aws configure export-credentials`. The provider can't itself resolve a
  profile whose source signs in with `aws login`. `portal-oidc` keeps its
  dev-account profile.

### Documentation
- **Leave no trace: the page describes released behaviour** (#790). It now
  matches spawn v0.188.0, lagotto v0.85.0, calque v0.11.0 and libs v0.64.0.
  - Idle teardown deletes: lagotto's poller from lagotto v0.78.0, spawn's
    account-idle sweep and calque's part of it from spawn v0.180.0 (default
    `report`), and lagotto's CLI last mile, which reaps by default from
    lagotto v0.81.0. A self-hosted reaper's removal of itself, and spawn's
    and calque's last mile, still only report.
  - `spawn teardown --mode reap` takes the lease, and the page shows it.
  - Footprints report only `tagged` and `foreign` ownership. A resource two
    tools claim is never deleted by either.
  - New sections on `spawn footprint --adopt` and on one claimer per
    resource. The opt-out table adds `--calque-idle report` and
    `SPORE_LASTMILE=report`.
  - Fixes: `lagotto-cli-user` is a policy, and lagotto never detaches it;
    lagotto's one-shot jobs run at +92 and +107 min; the reaper's artifact
    bucket goes only when tagged `spore-host:managed-by=spawn`.
- **Pipelines guide: `notification_email`** (#777). A new Notifications section in
  `docs/guides/pipelines.md` covers which run endings send an email (completed,
  failed, deadline exceeded, setup failed, budget exceeded) and that a cancel or
  `--replace` you run sends nothing. It also says SNS sends a confirmation email
  that must be accepted first, and that a removed address stays subscribed for now
  (spore-host/spawn#1790). It works from spawn v0.184.0 (spore-host/spawn#1733).
- **IAM permissions: the VPC Block Public Access reads** (spore-host/spawn#1691). The baseline's `EC2ReadAndLaunch` statement now grants five more read actions:
  - `ec2:DescribeVpcBlockPublicAccessOptions` and `ec2:DescribeVpcBlockPublicAccessExclusions`. With them, `spawn launch` and `spawn doctor` can tell when BPA would block a launch. New Isengard and Merlon accounts are created with `block-ingress`, under which a public-IP spore retires at boot.
  - `ec2:DescribeRouteTables`, `ec2:DescribeVpcEndpoints` and `ec2:DescribeNatGateways`. spawn uses them to read a `--subnet-id` subnet's route, its VPC endpoints and its NAT gateway's subnet, so a subnet behind a NAT gateway isn't refused. `--no-public-ip`'s subnet check reads the same three.

  Without them, spawn warns and launches.
- **New page: [Leave no trace: what remains and why](docs/leave-no-trace.md)** (#751, part of the leave-no-trace epic #752). The rule (every tool removes what it created once nothing it manages has been active for 24 h); what spawn, lagotto and calque create and who decides each is idle; the exactly two permanent pieces of account setup `spawn setup-account` provisions (`spore-host/spawn-instance-boundary` and `spore-host/spawn-user-lifecycle`), both removed only by `spawn setup-account --remove`; what persists while onboarded (`spore-portal-onboard`, removed by `--remove --offboard`, and the reaper's member stack); user data that is never deleted automatically; `<tool> footprint` and `<tool> teardown --plan`; the lifecycle lease; the report-then-reap rollout; the lazy last mile (`SPORE_LASTMILE`); and the opt-outs. Linked from Introduction and Administration.
- **IAM permissions: the lifecycle lease is provisioned, not part of the baseline** (spore-host/spawn#1666). The `LifecycleLease` statement leaves the baseline; a new "The lifecycle lease" section shows the policy `spawn setup-account` creates, `spore-host/spawn-user-lifecycle`, and how to attach it. A new "Removing what `spawn setup-account` provisioned" section documents `spawn setup-account --remove` and `--offboard` (spore-host/spawn#1656), and the boundary section no longer says `spawn cleanup --instance-roles` deletes the boundary (it never does, spawn#1664).
- **Checking your account: disconnecting** now uses `spawn setup-account --remove --offboard`, and keeps the by-hand commands for removing only the role.
- **IAM permissions: the managed-policy actions spawn v0.163.1 uses for the spored grants** (spore-host/spawn#1573). The baseline now grants `iam:GetPolicy`, `iam:GetPolicyVersion`, `iam:CreatePolicy` and `iam:DeletePolicy` on `arn:aws:iam::*:policy/spore-host/*`, `iam:DetachRolePolicy` on the spawn roles for those policies only, and `iam:ListAttachedRolePolicies`, `iam:ListRolePolicies`, `iam:GetRolePolicy` and `iam:DeleteRolePolicy` on the spawn roles. `iam:ListRolePolicies` and `iam:DeleteRolePolicy` have been needed since spawn v0.162.0 and were missing. `spawn cleanup --instance-roles` also needs `iam:ListPolicies`.
- **The IAM baseline gains `LifecycleLease`** (`docs/reference/iam-permissions.md`, spore-host/spawn#1654): DynamoDB actions on `spore-host-lifecycle`, the shared-account lease spawn marks before it creates anything an idle teardown could delete. Optional for launch (a refused mark is silent: diagnostic log only, and `spawn doctor` reports it), but an account without it is never idle-torn-down. spore.host does not provision it yet (spore-host/spawn#1666). The page also says `spawn cleanup --instance-roles` now needs `iam:ListPolicyTags` and never deletes the `spawn-instance-boundary` (spore-host/spawn#1664).
- **New guide: [Rotating bot credentials](docs/guides/rotating-bot-credentials.md)**
  (#611, spore-host/spawn#868). It covers Slack signing secrets, bot and
  refresh tokens, and webhook URLs; the Teams Azure Bot secret; and Discord
  webhooks: where each is stored, how to store a new value sealed, the order
  that avoids downtime, how to check the result without printing a secret, and
  how to revoke the old one. It applies to hosted and self-hosted deployments,
  and the Slack, Teams, Discord and spore-bot self-hosting pages link to it.
- **The lagotto guides describe lagotto v0.68.0** (unreleased; lagotto#239).
  `waiting-for-capacity.md` no longer says the TTL is the only stop: it adds a
  step for `--until-landed` (the rolling acknowledgement deadline, reminders,
  `lagotto ack`, the `unacknowledged` pause), `lagotto update`, the cost
  exposure line, the default-subnet check, and the full teardown, and warns that
  a notify watch fires when a type is offered, which does not mean a launch
  would succeed. `tools/lagotto.md` gains `ack`, `update`, until-landed, cost
  exposure, default subnets, the redeploy-after-upgrade note and the teardown
  order. The Go library guide builds a watch with `watcher.NewWatch` and
  `pkg/arm` instead of hand-set timestamps (the `TTLTimestamp = ExpiresAt` bug
  it used to show), and notes which history rows are not matches. The cheatsheet
  and glossary are updated to match. The generated CLI reference (`docs/gen/`)
  is untouched; `sync-cli-docs` brings it up to date when lagotto v0.68.0 is
  released.

- **New reference page: Launch config files** (#621).
  Three commands read a launch YAML, and they are three different formats: `spawn launch --config` (only a `plugins:` list), lagotto's `--spawn-config`, and a sweep's `--param-file`.
  The page lists every lagotto `--spawn-config` key with its type, meaning, default and matching `spawn launch` flag, the param-file row keys, and a table of common `spawn launch` flags showing where each can be written (`--az` is `lagotto watch --azs`, not a key).
  The waiting-for-capacity guide, the lagotto page and the sweep guide link to it. The plugins guide no longer says `spawn launch --config` ignores unknown keys: since spawn v0.137.0 they are an error.
- **`SPORE_NO_UPDATE_CHECK` is documented** ([libs#69](https://github.com/spore-host/libs/issues/69)).
  The environment-variables reference now says it turns off spawn's and truffle's update notice and the release check behind it, that `CI` does the same, and that from libs v0.51.4 runs with stderr not a terminal are suppressed automatically.
- **lagotto `--action hold`: what it reserves, for how long, and what it costs** (#624).
  The lagotto page has a new "Holding capacity" section, and the waiting-for-capacity guide a short version. A hold is a targeted On-Demand Capacity Reservation for one Linux/UNIX instance in the matched AZ, with a fixed 30-minute end date. The worst case is 30 minutes of the On-Demand rate, used or not.
  The section gives the `spawn launch --reservation-id … --az …` command, and says where the reservation id appears: `lagotto status` (the table from lagotto v0.65.0, `-o json` always) and the email, SNS and webhook notifications (v0.65.0).
  It covers releasing a hold early with `lagotto cancel` (v0.65.0, [lagotto#203](https://github.com/spore-host/lagotto/issues/203)), the `ec2:CancelCapacityReservation` and `ec2:DescribeCapacityReservations` it needs on your own credentials ([lagotto#206](https://github.com/spore-host/lagotto/issues/206)), the EC2 CLI fallback for older versions, and that a hold can land in an opted-in Local Zone.
  The Go library guide described `ActionHold` as "record match, take no action"; it creates the reservation.

- **How long after a command exits the instance terminates** ([spawn#1456](https://github.com/spore-host/spawn/issues/1456)).
  The spored page has a breakdown from the completion file to the terminate call: the one-minute poll, `--completion-delay`, the pre-stop hook, cleanup and the 5 s warning, about 35–95 s with the defaults.
  It notes that before spored v0.153.0 the last instance in a region waited another 60 s for the `region_vacated` check, and that a background process holding the command's output delays the completion file ([spawn#1459](https://github.com/spore-host/spawn/issues/1459)).
  The logs section now says spored logs to `/var/log/spored.log`, not the journal, and shows `spawn logs --which spored` in place of `journalctl -u spored`.

- **MPI guide: imaging a cluster node** ([spawn#1343](https://github.com/spore-host/spawn/issues/1343)).
  Explains that from spawn v0.147.0 an instance launched from an image of a
  cluster node drops the old cluster's `spawn-mpi-cohort` key at first boot.
  Also how to rebuild an image of a non-zero rank made by an earlier spawn:
  its untagged rank-0 key can't be told from a user's key, and the image's
  tags give no way to detect it.

- **Docs updated for spawn v0.135.2 and v0.136.0.** IAM permissions: launch
  verification reads spored's heartbeat tag with `ec2:DescribeInstances`, so the
  SSM statements are optional for launch (#605); new sections for worker-pool
  and reaper permissions (`logs:*` for `spawn reaper deploy`/`teardown`, the
  `iam:Delete*` set `spawn pool drain` uses). The reaper guide documents
  `deploy --spot-requests`, `--net-resources`, `--max-age`, `--notify-url` and
  `--log-retention-days`, `teardown --keep-logs`, settings kept across
  re-deploys and the corrected idleness measure, and drops the warnings for the
  fixed bugs. Tasks and pools: `env` reaches containers, the 2 GiB container
  memory floor and `instance_health`, `--wait` exit codes, `task status`
  reconciling with EC2, `spawn terminate` flushing task logs, per-pool IAM
  roles, `pool create --cost-limit`/`--container`, `pool drain --wait`, and
  workers that terminate. Also: `spawn:terminate-on-idle` and
  `spawn:last-heartbeat` tags, idle termination for `spawn service`, pools and
  `spawn burst`, the 8h `spawn app launch` default TTL, the account guard on
  every spawn command, `exponential-jitter` and optional `queue_id` in batch
  queues, `--efa`/`--placement-group` without `--mpi`, `--completion-file` with
  `--command`/`--mpi-command`, spored on EL8 and SELinux AMIs, and the "spored
  never came up" vs "could not be verified" messages. Warnings for still-open
  issues now point at their successor issues.
- **Removed `docs/DNSSEC_CONFIGURATION.md`.** It was a one-off operator runbook
  from 2025-12, kept off the site but published in the repo. It still said
  "pending registrar update", but DNSSEC for spore.host has been live since then
  (`dig DS spore.host`). It also named the infra account, hosted zone and
  signing-key ARN, which this public repo shouldn't carry. The DS and DNSKEY
  records are public by design; the operational steps (key rotation, disabling)
  are kept privately.
- **The `spawn doctor` transcripts match spawn v0.135.0** (#585). The passing
  preflight is now a real run (IDs replaced), with all 16 checks, including the
  spored role, reaper coverage and Nitro fleet. The blocked preflight follows the
  current report format: the error is on the `→` line. Two lines of truffle
  version output that leak into the report are explained (spawn#1140).
- **Documentation sweep, part 3: six new guides** (#585). Each was written from
  spawn v0.135.0's `--help` and source, and states known gaps rather than hiding
  them.
  - **The TTL reaper** (`guides/reaper.md`): what it checks and how each check
    is armed, deploying, arming, upgrading and removing it with `spawn reaper`,
    the persistent Spot request sweep and self-retiring replacements, covering
    several accounts, and its permissions.
  - **Tasks and worker pools** (`guides/tasks-and-pools.md`): every TaskSpec
    field with its default and validation rule, how sizing picks a type, the
    completion record and `retry_class` values, exit codes, and `spawn pool`.
  - **GUI apps & services** (`guides/apps-and-services.md`): `spawn app` and
    `spawn service`, the built-in catalog (four entries launch out of the box;
    ParaView and the other recipes need an image you build), bring-your-own
    images, and the service readiness contract.
  - **Custom DNS** (`guides/custom-dns.md`), **Logs and debugging**
    (`guides/logs.md`) and **Checking your account** (`guides/account-health.md`,
    covering `doctor`, `footprint` and `onboard`, and which of them change
    anything).
  - **Corrections:** `safety.md` no longer says the reaper flags instances with
    missing tags (it can't see an instance without `spawn:managed`); idle pool
    workers are stopped, not terminated; the self-hosting guide's SSM example
    sets `--region` and notes the silent fallback (spawn#1121); the IAM page lists
    `ec2:GetConsoleOutput` for logs after termination.
- **The workflow, Nextflow, Go library and maturity pages match current
  releases** (#585). The workflow-engines and maturity pages list all six
  adapters (adding pegasus-spawn) at their current versions, describe the
  `spawn task run` model the adapters now share, and use `truffle find` instead
  of `search`. The Nextflow guide installs from the release zip, drops the
  undefined `-profile aws` and the unlabelled Spot cost figures, and documents
  pool mode and the `ext.*` options. The Go library page is corrected for
  `BuildCriteria(includeAZs)`, `PollAll` returning `*PollSummary`, and
  extending through `spawn:ttl-deadline`. Transcripts say they're
  illustrative, heading anchors that dropped an em dash or badge text are
  fixed, and the README points at docs.spore.host.
- **The truffle pages use `truffle find` and current flags** (#585). The
  finding-instances, GPU-training and Spot guides and the truffle tool page
  replace the deprecated `truffle search` with `find` queries, drop the no-op
  `--show-savings`, and replace query words truffle doesn't recognise (`epyc`,
  `8gpu`) with ones it does (`amd`, `8 gpus`). `truffle quotas --family M`
  (no such family) is fixed and the family table is complete. The pages now say
  that `find` searches only the configured region, document the capacity-blocks
  date and sort flags and `--limit N`, and point to `truffle available` for Spot
  placement scores.
- **The instance plugins guide matches spawn's spec parser** (#585). It lists
  all 12 registry plugins and adds sections on finding plugins
  (`spawn plugin search`/`info`), what a ref resolves to (a bare name is the
  latest signed release, and spawn refuses rather than fall back to `main`),
  signature verification, `spawn plugin inspect` and `install --dry-run`, and
  the refusal on Windows spores. The field reference gains `permissions:`, the
  `sha256` step field, the template variables, shell-quoting of values in `run`
  steps, and which step types work locally or remotely. Removed: the note that
  `inspect` and `--dry-run` don't exist, the `config.<name>.description` field
  (spawn doesn't read it), and the claim that `plugin status` shows outputs
  (it doesn't, spawn#1117). The `launch.yaml` example no longer sets
  `instance_type`/`ttl`, which `launch --config` ignores; the `--pre-stop`
  example adds `--s3-write`; `--efs-mount` is `--efs-mount-point`.
- **The IAM baseline is verified by a real launch** (#585). A `spawn launch`,
  `status`, `extend` and `terminate` were run under exactly the documented
  policy. The launch then failed: spawn's post-launch check that spored is
  running needs `ssm:DescribeInstanceInformation`, `ssm:SendCommand` (scoped to
  spawn-managed instances) and `ssm:GetCommandInvocation`, and the price tag
  that `--cost-limit` depends on needs `pricing:GetProducts`. Those, plus
  `iam:ListInstanceProfiles` for `spawn doctor`, are now in the baseline, and
  the same flow passes under it.

- **Documentation sweep, part 1** (#585): urgent correctness fixes found by
  auditing every page against the current releases.
  - **Self-hosting:** it deployed the DNS updater with a public,
    unauthenticated URL. It now uses spawn's script with `AWS_IAM` auth. A
    "custom tag prefix" step that would have disabled TTL enforcement is
    replaced with a warning.
  - **IAM:** the baseline policy lacked `ssm:GetParameter`, so every default
    launch failed under it. It also lacked `ec2:DescribeRegions` and the IAM tag
    permissions. The Spot, DNS and FSx sections listed calls spawn doesn't make.
  - **Arrays and sweeps:** the examples used `{index}` and `{param}`
    placeholders, which spawn never substitutes. They now use
    `$JOB_ARRAY_INDEX`, `$PARAM_<key>` and `$SWEEP_INDEX`.
  - **MPI:** every cluster example lacked the required `--job-array-name`, and
    ran the job with `--command` instead of `--mpi-command`.
  - **MCP server:** the docs said it can't launch instances. `spawn_task_run`
    launches billable instances, and a `hold` watch reserves capacity.
  - **Python SDK:** it needs an API key and launches in the API host's account,
    not with your AWS credentials in yours.
  - **Account guard:** `--account` is only partly enforced.
  - **lagotto:** SageMaker watches need `--action spawn`, and you need to run
    `lagotto setup` after `deploy`.
  - **spored:** instances install the *latest* spored at boot, whatever CLI
    launched them.
  - **Also:** working `.deb`/`.rpm` install commands; removed commands
    (`stage`, `alerts`) dropped; every current command included in the
    references; and a new guide, **Keeping results** (retention by regeneration
    cost and tiering, spawn#1076).
- **Documentation sweep, part 2** (#585): the spawn, spored, notification and
  bot pages checked against spawn v0.135.0.
  - **Completion:** since v0.113.0 a `--command` signals completion when it
    exits, pass or fail, so `--on-complete` fires either way. Pages said a failed
    command leaves the instance up until the TTL; the redundant
    `&& touch /tmp/SPAWN_COMPLETE` is gone from examples.
  - **Deprecated spellings:** `notify workspace add` (not `workspace-add`),
    `--on-idle hibernate` (not `--hibernate-on-idle`), and `notify enable` /
    `disable` with the required `--user-id`.
  - **Notifications:** the platform is chosen with `--notify-platform` at
    launch, not by the workspace record; `--user` email lookup is Slack-only;
    `--notify-command` doesn't exist; the missing events (`pre_stop_failed`,
    `pre_stop_timeout`, `fsx_mount_failed`, `fsx_dra_failed`, `region_vacated`,
    `idle_stop_failed`, and others) are listed; the cost-limit warning is `wall`
    plus a file, not a chat message; `workspace add` replaces the whole record;
    Discord needs `--public-key`.
  - **spored:** the idle signals (open connections never prevent idle; network
    1 MiB/min, disk 16 MiB/min; a terminal counts only while someone types), the
    cost-limit line counts compute + EBS, and `SPORED_DNS_DOMAIN` is only a
    fallback.
  - **EC2 tags:** wrong descriptions corrected (`spawn:created-by`,
    `spawn:iam-user`, `spawn:root`, `spawn:dns-name`, `spawn:on-complete`,
    `spawn:session-timeout`, ...), authoritative tags such as
    `spawn:ttl-deadline` and `spawn:launch-time` added, and the S3 object tags
    on task outputs documented.
  - **Pipelines and instance queues:** the example definitions now pass
    validation (`s3_bucket`, `instance_count`, `queue_id`, per-job `timeout`);
    `exponential-jitter` is rejected today (spawn#1119); `pipeline validate`,
    `launch --replace`, `collect --run`, and `spawn queue status/results/template`
    are covered.
  - **Also:** `spawn status -o json` has two real shapes, `spawn extend` adds to
    the current deadline, there is no 720h TTL cap (the reaper's 7-day ceiling
    applies) and `--ttl 0` is rejected, `--active-processes` needs an idle
    timeout when `--ttl` is set, the Spot pre-stop default is 90s, shell
    examples no longer put a `# comment` after a `\`, and `spawn task run` and
    `spawn pool` appear in "Which execution tool?".
- `infra/amis/containers/build-push.sh` no longer says the default registry
  belongs to account 812107987990, which does not exist. It now says
  spore.host publishes no images (#392), so the script builds into your own
  registry, and that the default alias `f8g1e7l5` is the beta account's.

### Security

- **Removed two trust/exposure footguns from the operator runbooks.**
  `scripts/setup-dashboard-lambda-role.sh` hardcoded account 942542972736 as
  the "account with EC2 instances" and granted the infra dashboard role
  `sts:AssumeRole` into it. Running it would have opened a path from the
  spore.host infra account into an account that must never be trusted. It is
  deleted. (Checked read-only: no such role or trust exists today.)
  `infra/DEPLOY.md` created the dns-updater Function URL with
  `--auth-type NONE` and `--principal '*'`, which `self-hosting.md` forbids.
  It now uses `AWS_IAM` with one invoke permission per allowed account, as
  spawn's `scripts/deploy-custom-dns.sh` does.
- **`golang.org/x/net` v0.60.0 → v0.62.0** for CVE-2026-78661 (HIGH,
  GO-2026-6860 / GO-2026-6866) in `golang.org/x/net/html`: quadratic-time text
  node coalescing and missing ancestor-namespace checks when rendering raw text.
  Applies to `lambda/accountlifecycle` and `lambda/spore-bot` (and, through the
  `accountlifecycle` replace, `portal-account-prober` and `portal-phone-home`).
  Indirect in all; `govulncheck` reports it as required-but-not-called, so this
  closes the Trivy finding rather than a reachable path. `x/sys`, `x/text` and
  the other `golang.org/x` modules move to the versions x/net v0.62.0 requires.

- **Built with Go 1.26.10** for GO-2026-6809 (disclosed 2026-10-21), which
  makes `crypto/x509` distrust compromised intermediate certificates. The CI
  Go pin moves 1.26.9 → 1.26.10.

### Changed
- **The ParaView catalog container is now based on Ubuntu 26.04 LTS** (from
  24.04). Built for linux/amd64 and checked: every apt package resolves, no
  bundled library is unresolved, and `pvpython --version` and `paraview
  --version` (under an X display, as DCV provides) report 5.13.2. ParaView
  bundles its own Qt and Python, so the base only supplies X/GL runtime
  libraries.
- **The ChimeraX container stays on Ubuntu 24.04 LTS.** It installs UCSF's
  distro-specific `.deb`, and ChimeraX 1.12 ships production packages only for
  22.04 and 24.04; 26.04 exists only in daily builds. Dependabot is told not to
  move it until a production 26.04 package exists.
- **Dependabot proposes Ubuntu LTS releases only** for these containers. It had
  opened PRs to the non-LTS 25.10 (#550, #551), which reaches end of life
  after nine months. The docker entry also no longer lists `/infra/amis`,
  which has no Dockerfile.

### Security
- Bumped `go.opentelemetry.io/otel/sdk` v1.44.0 → v1.45.0 (indirect, with the
  rest of `otel` to v1.45.0) in the `accountlifecycle` and `spore-bot` lambda
  modules (and the two portal modules that replace-import `accountlifecycle`),
  so every Lambda is past the GO-2026-6505 fix, not just `rest-api` (#559).
- The security workflow now installs govulncheck v1.3.0 instead of `@latest`,
  matching spawn, truffle and the plugins: v1.4.0 crashes on generic code, and
  an unpinned scanner can change or break CI without any change here (#559).
- CI now fails if the workflows' `go-version` pins disagree
  (`scripts/check-go-version-pins.sh`), so the toolchain drift behind #556
  can't recur silently (#559).
- CI now builds, tests and vuln-scans the Lambdas with Go 1.26.9 (was 1.26.8),
  picking up the standard-library fixes for GO-2026-6603/6605/6607/6608/6610/
  6611/6612/6613/6617 (`net/http`, `net/http/httputil`, `net/textproto`,
  `crypto/tls`) that had turned govulncheck red on every PR (#556).
- Bumped `golang.org/x/net` v0.58.0 → v0.60.0 (indirect) in the `spore-bot`
  and `accountlifecycle` lambda modules (and the two portal modules that
  replace-import `accountlifecycle`), fixing CVE-2026-78669 (HIGH, HTTP/2
  SETTINGS-frame DoS) flagged by the Trivy gate.
- Bumped `go.opentelemetry.io/otel/sdk` v1.43.0 → v1.45.0 (indirect, with the
  rest of `otel` to v1.45.0) in the `rest-api` lambda module, fixing
  GO-2026-6505 (OTLP exporter config logging could leak endpoint URLs into info
  logs), which govulncheck reported as reachable once the stdlib findings cleared.
- Bumped `google.golang.org/grpc` v1.83.1 → v1.83.2 (indirect) in the
  `spore-bot` and `accountlifecycle` lambda modules, fixing CVE-2026-84445
  (HIGH, gRPC-Go xDS-server DoS) flagged by the Trivy gate.

### Removed
- **The self-hosted `orion` CI runner fleet and everything that operated it**
  (`infra/ci-runners/`, `.github/workflows/{ci-runner-drift,fleet-canary,fleet-monitor}.yml`).
  All 15 jobs across the 9 repos that pinned to `[self-hosted, orion]` now run
  on `ubuntu-latest` — orion (colima/Docker on orion.local) is decommissioned
  org-wide in favor of GitHub-hosted runners, trading the fleet's disk-fill /
  reboot-crash-loop / Broken-VM failure modes (#381, #518) for GitHub-hosted's
  own occasional outages and slower minutes — the tradeoff the fleet originally
  existed to avoid, now accepted deliberately. Also dropped `/infra/ci-runners`
  from `.github/dependabot.yml`'s docker directories (nothing left to scan).
- **The retired Packer / owned-base-AMI build system under `infra/amis/`** (#546,
  spore-host#286/#389). The app catalog moved to SSM-resolved AWS GPU DLAMIs +
  Amazon DCV installed at boot + per-app container images (spawn v0.106.0/v0.107.0,
  libs v0.44.0/v0.45.0); owning the base AMI was the *cause* of the dangling/
  unshared-AMI drift in #389, not the fix. Deleted the dead build assets the docs
  pointed at: `build.sh`, `catalog-update.sh`, `share-base-ami.sh`,
  `dcv-gpu-al2023.pkr.hcl`, `paraview.pkr.hcl`, `Dockerfile.paraview`,
  `install-nvidia-docker.sh`, the `manifest-*.json` files, and the `base/` and
  `apps/` Packer-recipe directories. The container recipes (`infra/amis/containers/`),
  `kiosk-wm/`, and the `cleanup-orphan-amis.sh` remediation tool remain.

### Documentation
- **Docs: `--cost-limit` is compute + EBS, not compute-only** (#554). The safety
  page, the spored page, the glossary and the EC2 tag reference all said the cap
  counted compute only; since spawn#616 spored also counts the instance's EBS
  volumes on wall-clock time, so a stopped instance keeps moving toward its cap.
  The safety page now also says what the cap does not cover (FSx, which
  `spawn launch` refuses up front when it alone exceeds the cap; data transfer;
  storage spawn didn't create). The spored page warns that `spored status`'s
  cost-limit line still counts compute only (spawn#959).
- **Rewrote `infra/amis/README.md` and `infra/amis/containers/README.md`** to
  describe only the current app-streaming model — SSM-resolved AWS GPU DLAMI +
  DCV-at-boot, optional `base_amis:` pin, and the container recipe→`build-push.sh`
  →public-ECR→bind (`--image`/overlay) flow — and removed the Packer / base-AMI /
  `share-base-ami.sh` / Marketplace instructions (#546). Corrected the catalog
  path to `libs/catalog/catalog.yaml` (was the nonexistent `pkg/catalog/`) and
  reconciled the public-ECR alias to the actual `public.ecr.aws/f8g1e7l5` (the
  vanity `spore-host` alias awaits async AWS approval), including the
  `build-push.sh` default registry and the container Dockerfile headers.
- **Classified application streaming (DCV + web-UI apps) as Beta** in
  `docs/reference/maturity.md` — shipped in spawn v0.107.0 (#546).

### Fixed

- **New CLI commands' reference pages are rendered.** The per-CLI reference
  page includes each vendored command page by hand, so new commands were
  vendored but never shown: `spawn egress-proxy` (since v0.157.0) and
  `lagotto ack`, `update` and `notify-gc`. They're now included, and a CI gate
  (`scripts/check-cli-reference-includes.sh`) fails when a non-deprecated
  vendored page isn't.

- **The CLI reference docs no longer lose a release's update** (`sync-cli-docs`).
  Every sync run shares one PR branch, and a release dispatch synced only the
  CLI that dispatched it, so a later dispatch from another CLI rebuilt the
  branch without the earlier update: spawn v0.161.0's reference was dropped
  four hours after it was synced, and the vendored spawn/truffle pages sat at
  v0.152.0/v0.62.1. Every run now syncs all three CLIs from their latest tags.
- spore-bot in Teams now understands the documented `/spore list` form after
  an @mention. The mention was removed only up to the first `>`, so
  `@spore /spore list` ran as an unknown `/spore` command and only the bare
  `@spore list` worked. Mentions are now removed wherever they are (several
  are fine), HTML entities such as `&nbsp;` are decoded, extra whitespace is
  ignored, and a leading `/spore` is optional, as in Slack (#575).
- spore-bot in Discord now accepts the `command` option in any case and with
  surrounding spaces, an optional leading `/spore`, and the whole command
  typed into it (`status rstudio`), instead of answering "Unknown command"
  (#575).
- spore-bot's role is now allowed to record pending SMS replies: the Tofu
  definition of `spore-bot-role` granted nothing on `spore-sms-pending`, so
  wherever the live role matches it, every write is denied and replying to an
  SMS (e.g. "1" to extend) matches nothing. The Tofu module now grants
  `dynamodb:PutItem` on that table only; it takes effect at the next
  `tofu apply`. The bot now logs a failed write instead of discarding it, and a
  failed Teams conversation-reference write too. A new test fails CI when the
  bot makes a DynamoDB, Lambda or STS call the role does not grant, or reads an
  env var the module README does not document (#576).
- spore-bot no longer leaves work running in the background after a request
  finishes, where Lambda freezes it and it can be delayed or lost (#572):
  - Audit log records are written before the request finishes, so they can no
    longer go missing.
  - When spore-bot can't queue a chat command (e.g. `stop`, `extend`), it now
    tells you the command did not run, and records that in the audit log.
    Before, it showed "Stopping..." and tried to run the command in the
    background, where it could run late or not at all.
  - In Teams, `list`, `connect`, `notify` and `unnotify` are queued like other
    commands instead of being run in the background.
  - The Teams conversation that DM notifications are sent to is saved before
    the request finishes, as are the instances `list` finds terminated.
- spore-bot's lifecycle notifications to users (Slack and Teams DMs, SMS) are
  now sent before the `/notify` request finishes, instead of in the background
  after it. Lambda freezes the function once a request finishes, so a DM or
  text could arrive late (at the next request) or never. SMS in particular
  usually failed outright, because its send was cancelled before Twilio
  answered. Delivery is bounded at 25 seconds, and always ends 2 seconds before
  the Lambda timeout (#566).
- `make deploy` in `lambda/spore-bot` now updates the live function. It used to
  upload the zip and then fail on a CloudFormation template that is not in this
  repo, so the function kept running the old code. It now uploads, runs
  `update-function-code`, waits, and checks that the live `CodeSha256` matches
  the zip it built. It fails if any step fails or if the credentials are for
  the wrong account. The unused `stack-deploy` and `cross-account-role` targets
  are gone; `spawn bot register` creates the cross-account role (#570).
- CI now fails if a Makefile's `deploy` target references a file that does not
  exist (`scripts/check-deploy-paths.sh`, tested by
  `scripts/test-check-deploy-paths.sh`) (#570).
- `docs/spore-bot-self-hosting.md` used the old `prism-bot` function and
  `prism-bot-audit` table names, and its connect-code TTL example would have
  wiped the function's secret environment variables without warning. It now
  uses `spore-bot`, ships code with `make deploy`, and warns about the
  environment variables. The OpenTofu README no longer describes `make deploy`
  as "unchanged" (#570).
- `scripts/branch-preflight.sh` no longer fails on a branch that has been
  pushed: it counted the branch's own `origin/<branch>` as "another branch", so
  it could never pass on an open PR. A branch carrying another branch's commits
  still fails. `scripts/test-branch-preflight.sh` covers it and runs in CI
  (#565).
- spore-bot now says when an instance finished its job but its
  `--on-complete stop|hibernate` failed (spored's new `completion_stop_failed`,
  spawn#978): Slack, Teams and Discord show "finished its job but could not be
  stopped — it is still running (and billing)" with the EC2 error, and SMS
  carries a shortened error. Without this it would have rendered as a bare
  `completion_stop_failed` (#563).
- spore-bot has a message for spored's new `spot_replacement_retired`
  (spawn#995, spawn PR #1008). spored sends it when it finds it is running on a
  replacement that a leftover persistent Spot request launched after the
  original was terminated. Slack, Teams, Discord and SMS name the original
  instance, say the replacement is cancelling the request and shutting down, and
  show the request id. Per-user Slack and Teams DMs and SMS used to be dropped for this event.
  The replacement's instance id is new and registered by nobody, so it was
  delivered to channel webhooks only. For this event alone, the bot now
  delivers to the users registered for the instance named in the new
  `original_instance_id` field, which spored sends from spawn PR #1021. That
  gives a sender nothing it could not already do by putting the same id in
  `instance_id`.
- spore-bot now says when an instance could not be stopped or hibernated at
  idle timeout (spored's new `idle_stop_failed`, spawn#948): Slack, Teams and
  Discord show "could not be stopped at idle timeout — it is still running (and
  billing)" with the EC2 error, and SMS carries a shortened error. It used to
  render as a bare `idle_stop_failed` with the reason dropped (#558).
- Three other events spored already sends — `fsx_mount_failed`,
  `fsx_dra_failed` and `region_vacated` — get real messages instead of the
  generic fallback, the FSx ones with their error. SMS also gains messages for
  `pre_stop_failed` and `pre_stop_timeout`, which previously texted just the
  event name (#558).
- The spore-bot tests now fail if a notification event spored sends lacks a
  Slack, Discord or SMS message, against a list kept in
  `lambda/spore-bot/testdata/spored_events.txt` (#558).
- **Clicking Disconnect no longer reports the session as having closed on its own**
  (#530). Two writers raced and the user-initiated one lost: the Disconnect handler
  wrote `disconnected` synchronously, then `attachTerminal`'s `onClosed` callback wrote
  `session closed: <reason>` over it — asynchronously, because a real
  `WebSocket.close()` dispatches `onclose` as a task rather than inline. The teardown
  the user asked for announced itself first and the socket's notification landed second.
  Deliberate closes now suppress the socket's message; an unexpected drop still reports
  one, since that wording is exactly for a session that ended without being asked to.
  Credential expiry benefits too — `sign in again` used to be replaced by
  `session closed`, which names the symptom and drops the instruction.
  - The flag is cleared in `connect()`, **not** in `resetUi()` as the issue suggested:
    `resetUi()` runs synchronously right after `teardown()` on every path, i.e. before
    the async `onClosed` it exists to suppress, so clearing it there would suppress
    nothing. A new session and a new socket is the real boundary. There's a test for
    the leak that would otherwise silence a real drop on a second connection.
  - `terminal.test.ts`'s `attachTerminal` mock never fired `onClosed` at all, which is
    why this was invisible to the suite and had to be found by driving the harness in a
    browser. It now defers the callback the way the real socket does — synchronously
    would run it *inside* `teardown()` and recurse.
- **The software catalog no longer requires an account to read** (#515). The catalog is
  the same five environment formations for everybody — the API's handler takes no
  arguments and reads nothing per-account — but `GET /api/strata/catalog` was routed
  *inside* dashboard-api's authenticated switch, so browsing a static list returned
  `401` and the portal gated the whole surface behind sign-in as a consequence. The
  route now sits above the auth check (and above the AWS config load, which it doesn't
  need), alongside the Slack OAuth exemptions.
  - **`POST /api/strata/resolve` stays authenticated.** It reaches
    `s3://strata-registry` with the Lambda's own credentials, so only the read-only
    listing was exempted. A test asserts that, so the two don't drift together later.
  - The existing catalog test called the handler function directly and so passed
    whether the route was gated or not — part of why this survived. Replaced with
    router-level tests that make the anonymous request the way a browser does.
  - A `401` from this endpoint no longer reports "authentication failed" in the portal:
    the endpoint doesn't authenticate, so a 401 means the deployed API is older than
    the page, and blaming auth would send a signed-out reader to a sign-in that can't
    help.
- **`GET /teams/{id}` now returns the caller's role** (#514). It already resolved the
  role to authorize the request and then discarded it, leaving clients to re-derive
  ownership by comparing `owner_arn` against whatever identity they thought they had.
  The portal did exactly that, and wrongly: `OwnerARN` is a **display field**, written
  once at creation and never read for authorization, and its format depends on which
  auth path created the team — a bare account id for portal-federated callers, a real
  IAM ARN for CLI ones. `GET /teams` already returned `role`; the detail endpoint not
  doing so was the gap. `OwnerARN` is now documented as display-only rather than
  renamed, because its `dynamodbav` tag is the stored attribute name.
  - The portal now reads that field instead of comparing `owner_arn` against
    `session.accountId`, so an owner who created their team with the CLI gets the owner
    controls the API says they have. It shipped keeping the old comparison as a fallback
    for when `role` was absent, because the deployed Lambda predated the field; that
    Lambda is now deployed and **the fallback is gone** (#534) — `role === "owner"` is
    the whole check, and nothing in the surface consults `owner_arn` for authorization
    any more. A 200 always carries a role, since the handler answers 403 unless it
    resolves a membership row, so a missing one is a broken response rather than an
    older API. It **fails closed**: no owner controls, and the member list still renders,
    because a read-only page is recoverable and a Delete button on someone else's team
    is not. There's a test for that direction — the fixture gives `owner_arn` the
    matching account id, so the deleted fallback would have granted the full set.
  - At expert, `owner_arn` is relabelled **created by**, and a **your role** row shows
    the API's answer — `unknown` if it somehow sent none, never an inference. Calling a
    write-once display field "owner" invited precisely the inference that caused this.
  - One existing test had to change with the fallback: "shows a non-owner no write
    controls even at expert" expressed non-ownership by mocking a mismatching
    `accountId`, which only worked *because* of the ARN comparison. It now states the
    role the way the API does. Left alone it would have kept passing for a reason
    unrelated to what it claims to check.
  - This fixes the *symptom*. The **underlying defect is larger and unfixed**:
    the portal and the CLI resolve one human to two different `callerARN`s, and that
    value is the membership row's partition key — so a CLI-created team is invisible in
    the portal and a portal-created team is invisible to the CLI, with no workaround,
    since `memberARNRe` rejects the bare account id that would bridge them. Tracked in
    #531; it needs a decision on stored data before any code.
- **`instances.test.ts` no longer calls live AWS** (#532). The suite mounted the
  surface with a real `EC2Provider`, and mounting starts a monitor that issues
  `DescribeInstances` immediately — so every full test run made unauthenticated calls
  to the live endpoint, reported as `Errors 1 error` beside `198 passed`. It only
  appeared in the *full* run (the file alone finishes before the response lands), which
  is why an earlier `globalThis.fetch` stub looked like it worked: the AWS SDK uses its
  own HTTP handler under Node, so the stub never intercepted anything. Now mocked at
  the module boundary with spawn-ts's own `MockProvider`.
- **`ssm:StartSession` is now scoped to spawn-managed instances** (#512). Both portal
  IAM policies — the OIDC launch role in `infra/tofu/portal-oidc` and the BYOA
  onboarding role in `deployment/cloudformation/portal-onboarding-role.yaml` — scoped
  `ec2:TerminateInstances`/`StopInstances`/`StartInstances` to `spawn:managed=true`
  and left `ssm:StartSession` on `instance/*` with no condition at all. A shell is at
  least as powerful as a terminate, so this was the widest grant in the role: a portal
  session could open a **root-capable shell on any SSM-registered instance in the
  account** — an unrelated production box the portal never launched — while being
  correctly denied permission to stop that same instance. The two statements sat next
  to each other, and the destructive one's comment claimed a portal session "can't
  touch unrelated instances".

  The only thing narrowing it was `/^i-[0-9a-f]{8,}$/` on a text field in the browser,
  which validates **syntax**, not authorization — it accepts every instance id in the
  account, and it runs on the client, where an attacker would be.
  - The condition key is `ssm:resourceTag/`, not `aws:ResourceTag/`: SSM evaluates the
    target node's tags under its own service-specific key for `StartSession`.
  - The session **documents** are a separate, deliberately unconditioned statement. A
    document carries no `spawn:managed` tag, so folding it into the conditioned
    statement would deny every session.
  - **BYOA accounts must redeploy the CloudFormation template to pick this up**, and
    the tofu side is a definition change — no workflow applies it.
- **"Your watch was stopped" no longer appears on a page you just opened** (#513).
  The notice is hidden with the HTML `hidden` attribute, and the attribute was being
  set correctly — but the stylesheet gives that element a `display: flex`, which
  out-specifies the browser's own `[hidden] { display: none }` rule. So it showed on
  **every** visit to **Watch capacity**, including the first, telling people a watch
  had stopped when they had never started one. That is exactly the cry-wolf failure
  the show-once logic was written to prevent, reintroduced a layer below it. The unit
  tests asserted the `hidden` property, which was right; only a real browser could see
  the rule losing. It also moved above the picker — at Guided the card list is about a
  thousand pixels tall, so a notice below it sat under the fold.
- **Changing Mode no longer silently loses a running capacity watch** (#513, part 1).
  A Mode change re-mounts the current page, which aborted the watch *and* cleared the
  instance types, price cap, zones and cadence describing it — with nothing on screen
  saying either had happened. The settings now survive (in the URL, as the query on
  **Find instances** and the window on **Cost history** already did), and the page says
  the watch stopped and offers **Resume watching**.
  - The poll is deliberately **not** resumed automatically. A query is replayable data;
    a watch is a live loop polling your own AWS account every interval, and the URL
    outlives the tab — so a page you didn't ask to load must not start spending on your
    behalf. The parameters come back; the decision stays yours.
  - The notice only appears when a watch was genuinely interrupted (a Mode change, a
    reload, an expired session) — not after you stop one yourself — and it appears once.
    A warning that cries wolf is one you learn to ignore, which costs exactly the case
    it exists for.
  - The other half of #513 — the guided card list below — completes it.

### Added
- **Terminal offers a list of your machines instead of an empty id box** (#512). The
  page asked for an instance id typed into a text field — an accurate description of
  what SSM needs and a poor one of what anyone has. Getting an `i-0123456789abcdef0`
  meant leaving for Instances, copying it, and coming back, so a surface that never
  read `ctx.level` was effectively Expert-only without saying so. It now lists running
  spawn-launched instances by name, type and spot status, from the same
  `tag:spawn:managed=true` filter the Instances page uses — applied by AWS, not by the
  page, so there is no client-side filtering to get wrong.
  - Only **running** instances are offered. A stopped one fails inside SSM with a
    message about the agent, which reads as a broken portal rather than a parked
    machine.
  - **Connect to an id instead →** keeps the old field, because a shell into something
    the portal didn't launch is a legitimate thing to want. Hidden at **Guided**, where
    an instance id isn't something the user has and offering to take one is a dead end
    dressed as an option — with one exception: if the list **fails to load**, the
    escape appears at Guided too, because a control you may not understand beats a page
    with no way forward.
  - "You have no instances" and "we couldn't ask" are reported as **different facts**.
    Claiming the first when only the second is known sends someone hunting for machines
    they have; a stopped-only account is told how many it has, since the fix there is
    to start one rather than launch another.
  - It reuses the Instances page's `EC2Provider` rather than adding a second
    DescribeInstances client — the bundle cost is what deferred this from the original
    disclosure pass, and it didn't materialise: the EC2 client hoisted into a shared
    15 kB chunk, `terminal` grew 2.2 kB and `instances` **shrank** ~15 kB.
  - The narrowing that matters is the IAM one above, not this picker. Listing makes the
    spawn-managed set the *default* set; AWS is what makes it the *only* set.
- **Watch capacity can be used without knowing instance-type names** (#513, part 2).
  At **Guided**, the page's fields — a glob or regular expression over instance-type
  names, a comma-separated zone list, a price cap in $/hr — are replaced by a short
  list of things worth waiting for: the big training GPUs, the newest ones, an older
  cheaper one, a small one for inference, an AWS training chip. Each resolves through
  the bundled offline catalog to a real type at a real price, so it still needs no AI,
  no network and no credentials. This is the page where the split matters most rather
  than least: whoever *needs* it is by definition someone whose launch just failed for
  capacity, and at that moment `p5.*` is precisely the string they don't have.
  - **It is not the launch list.** You don't wait for a `t4g.xlarge` — offering one
    would offer a poll that succeeds on its first check every time, teaching the user
    the page does nothing. The order is inverted too: the H100 leads, because whoever
    is here already knows they want the scarce thing, and the easier alternatives
    follow so a $55/hr quote beside an empty log has somewhere to go.
  - **The cost line is a rate, not a total.** "About $110 for 2 hours" describes a
    run, and this page starts a poll, which is free. It shows the hourly rate, what a
    day of it costs, and that watching costs nothing. A family with no listed price
    says so rather than showing nothing — the unpriced families are the scarce ones
    this page exists for, and blank would read as free on the most expensive hardware
    AWS rents.
  - **Picking a card watches the whole family**, `p5.*` rather than `p5.48xlarge`. A
    `p5.4xlarge` freeing up while the 48xlarge is still full is a match you want, and
    pinning the exact type would silently discard it.
  - The fields are **hidden, not removed**: the cards write into them and the watch
    reads out of them, so the URL persistence and **Resume watching** above work
    unchanged at every level, with one source of truth for what's being watched.
  - On a match, Guided names the type and zone and then points at **Mode**, not at
    Instances — Guided's Instances page offers five launch shapes and only the H100
    one is on this list, so "launch it from Instances" would send someone who waited
    for a B200 to a picker that can't. Adding a $114/hr machine to a beginner's
    one-click launcher is a deliberate omission there, not an oversight here.
- **A dead CI runner fleet now alerts instead of going unnoticed** (#520). On
  2026-08-01 the self-hosted fleet was down ~5.5h and nothing fired: a queued job
  never fails, it waits, so every open PR's checks silently degraded from "passing"
  to "unknown" — indistinguishable from "still running". Two new workflows:
  `fleet-monitor.yml` runs on `ubuntu-latest` every 30 min (a monitor pinned to the
  fleet it watches cannot fire when that fleet is down — that is precisely why the
  outage was silent) and dispatches `fleet-canary.yml`, a no-op job pinned to the
  fleet, then waits to see whether a runner actually *picks it up*. Pickup is the
  real question: a registered-but-wedged runner still reports `online`, and #518's
  crash-looping containers flapped between polls. It separately flags any run queued
  for more than 20 min across the seven repos with fleet-pinned jobs, which catches
  causes the canary doesn't anticipate.

  Alerts land as a GitHub issue labelled `fleet-outage`, carrying the recovery
  runbook and the two known causes from #518. Noise is bounded: a sustained outage
  comments on one issue rather than filing every 30 minutes, and recovery closes it
  automatically. The alert distinguishes "fleet is dead" from "fleet is alive but
  runs are piling up", since those need different first moves. No new secret is
  required — this deliberately avoids the `admin:org` runner-status endpoint, which
  would answer the weaker question (registered) rather than the real one.
- **`main` is now a protected branch** (#524 follow-up). It had **no** protection at
  all — no required checks, no restriction on direct pushes — on a branch that
  auto-deploys to spore.host and docs.spore.host. Now: no force pushes, no deletion,
  linear history required, and six checks required before merge (`Branch hygiene`,
  `Docs build + link check`, `Go Vulnerability Check`, `Secret Scan (gitleaks)`,
  `Trivy Security Scan`, `Semgrep SAST`). No review requirement — the repo is
  effectively single-committer.
  - `Lambda module tests` is deliberately **not** required: it's a matrix job, so its
    check name carries the coverage floor (`lambda/rest-api, 10`). Editing a floor
    renames the check, and a required check that never reports blocks every PR.
  - `web-ci.yml` / `ci-runner-drift.yml` are deliberately **not** required: both are
    `paths:`-filtered, and a check that doesn't fire is indistinguishable from one
    still pending.
  - `enforce_admins` is off, so an admin retains an escape hatch for an urgent fix.
  - The required-check list and both omissions are documented in `CONTRIBUTING.md`,
    since a protection rule whose rationale lives only in the API is one nobody can
    safely change later.
- **Branch hygiene is now checked, not just documented.** PR #521 was branched from
  a working tree that still held PR #519's portal commit, so #521's head carried
  both changes. #521 merged first and took the portal fix with it; #519 then merged
  as an **empty commit** (`131f02b`). Because `deploy-site.yaml` and `web-ci.yml`
  are path-filtered on `web/**`, an empty commit matched neither — so the PR whose
  entire purpose was correcting two user-facing strings ran no web tests and
  triggered no site deploy. Nothing was red; the work simply wasn't where its PR
  said it was, and establishing that the fix was live took a bundle-level audit of
  what S3 was actually serving.
  - `scripts/branch-preflight.sh` — run before opening a PR. Checks: not on `main`,
    clean tree, based on `origin/main` history, every commit unique to this branch,
    and (advisory) a single topic. `--fix` prints recovery commands.
  - A `Branch hygiene` job in `ci.yml` — fails a PR with an empty diff, or one
    carrying a commit that also belongs to another **open** PR. Comparing against
    open PR heads rather than `main` is the load-bearing detail: when #521 was open,
    the absorbed portal commit had not yet merged, so "is it on main?" answered no
    for both of its commits.
  - `CONTRIBUTING.md` gains a **Branching and merging** section; `CLAUDE.md`'s Git
    section gains the rule and the post-merge verification steps.
  - Repo setting: `delete_branch_on_merge` is now **on**. It was off, which is how
    66 stale local branches accumulated before being swept.

### Fixed
- **CI runner fleet: a host reboot no longer leaves the fleet dead** (#518). On
  2026-08-01 the whole self-hosted fleet stayed offline for ~5.5h and every
  `Test` / `E2E Tier 0` job across spawn, truffle, lagotto and miniwdl-spawn sat
  queued. Three independent defects in `infra/ci-runners/`, each fixed:
  - `boot-recreate.sh` **could not recover a `Broken` colima VM.** A vz VM whose
    prior shutdown failed comes back with its driver running but no host agent, and
    `colima start` — the script's only recovery — exits 1 on inspection without
    attempting a boot. The script waited its full 3 min, tried the one thing that
    cannot work, and gave up. It now escalates to `colima stop --force` (which
    moves `Broken` → `Stopped`) and retries, releasing a stale lima disk lock on
    the way.
  - **The offline-runner prune was dead code.** It was gated on
    `command -v gh`, and `gh` is not installed on orion — so it had silently
    no-opped on every boot while looking like a working safety net in review.
    Rewritten on `curl` + `jq` (both present) using the `ACCESS_TOKEN` already in
    `.env`, so it needs no new credential; it now also refuses to delete a
    registration that is `busy`, and reports failures instead of swallowing them.
  - **`--replace` did not prevent the crash-loop it was added for.** All 6
    containers still crash-looped on `Cannot configure the runner because it is
    already configured` with `--replace` live in the image, because that flag
    resolves the *server-side* name conflict while the check that fires is
    *local* — `config.sh` refuses whenever `/home/runner/.runner` exists, and an
    unclean stop skips the cleanup trap that would remove it. `entrypoint.sh` now
    clears the stale local registration before configuring, so a plain restart is
    survivable rather than depending on the recreate path.
  Docs corrected accordingly: the README previously stated `--replace` fixed the
  reboot crash-loop, which was not true. Fleet-offline alerting is tracked
  separately in #520 — the outage was silent because queued jobs never fail.

### Added
- **The CI runner fleet now syncs itself from this repo** (#522). `infra/ci-runners/`
  was versioned and reviewed but reached orion.local by hand, so it documented the
  fleet rather than defining it — reviewing a change there proved nothing about what
  was live. That is how #518's third defect hid: a fix present in the repo *and*
  baked into the running image, still not working, with no way to tell the image was
  current short of hashing it by hand. Two new pieces:
  - `infra/ci-runners/sync-from-git.sh`, run hourly and at boot by launchd
    (`host.spore-ci-sync.plist`): fetches `main`, copies only files whose content
    changed, rebuilds the image when the build context changed **or** when the baked
    `entrypoint.sh` no longer matches the repo, and recreates the fleet **only when
    no runner is busy** — recreating mid-job kills that CI run. When busy it defers
    to the next run instead. A no-drift run changes nothing and exits 0.
  - A `CI runner drift` workflow that runs *on the fleet* deliberately: the only way
    to know what a runner runs is to ask a runner, so the job hashes its own baked
    `/home/runner/entrypoint.sh` against the repo and fails with a diff plus the
    remediation command. It also verifies the hourly sync is still alive via a
    `.sync-manifest` heartbeat, bind-mounted read-only so a job cannot forge its own
    proof of freshness.

  Effect: merging a runner change to `main` deploys it; `scp`-ing fixes onto the host
  is no longer the workflow, and drift that does appear fails a check instead of
  sitting undetected. Limits are explicit — a container can't read the host
  filesystem, so the gate verifies the reconciler rather than hashing
  `docker-compose.yml`/`boot-recreate.sh` directly, and a fully offline fleet leaves
  this gate queued rather than red (that's #520).

### Changed
- Bumped the `substrate` test dependency v0.65.0 → v0.85.0 in the
  `accountlifecycle` and `spore-bot` Lambda modules, 20 minor versions of AWS
  emulation fidelity. Test-only; no runtime or deployed behaviour change. Both
  modules still imported substrate at its **root** package path, which moved to
  `/emulator` at v0.70.0, so the pin could not advance without that one-line
  import fix — the two registry round-trip suites had been frozen on v0.65.0
  since. `StartTestServer` is otherwise unchanged.

### Added
- **The homepage hero orb is now animated.** The jellyfish mascot floats, its eyes
  pulse, and its tentacle fringe sways strand-by-strand on an 8-second seamless
  loop, above the static wordmark. Built as a Rive scene
  (`web/assets/brand/spore-orb.riv`) with its editable source — full rig, art, and
  a deterministic build script — committed under `design/orb/`.

  It is layered as progressive enhancement, so the hero that shipped before is
  still what you get whenever the animation can't or shouldn't run: no JS, no
  WebGL2, a fetch failure, an OS "reduce motion" preference, or a metered/2G-3G
  connection all keep the static mark, and the runtime isn't downloaded at all in
  the last two cases. The canvas and the static mark occupy the same reserved box,
  so the swap causes no layout shift, and the animation pauses while scrolled
  off-screen. The Rive runtime is vendored under `web/assets/vendor/rive/` rather
  than loaded from a CDN, so the homepage gains no third-party render-time
  dependency.

### Changed
- **Canonical mascot art is now the clean, transparent de-pinked mark** (replacing
  the sticker-derived knockout and the earlier pink-checkerboard icon export).
  Updated the brand mascot assets under `web/assets/brand/` and `docs/brand/`.

- **The site nav bar now shows the real `spore ● host` wordmark image** (across
  the landing page and the developer/library page), replacing the CSS-text +
  gradient-circle lockup. Sized 45px to sit in the nav.
- **Hero "Runs in your AWS account…" trust line is now left-aligned** with the
  rest of the hero copy (was centered by an `auto` block margin).

### Fixed
- **Site CSS changes no longer take up to 24h to reach returning visitors.** The
  deploy cached all static assets (including the hand-copied, unhashed
  `css/style.css` / `dashboard.css`) for `max-age=86400`, so a CSS change paired
  new HTML with a browser's day-old CSS — which is how a hero style update once
  rendered the mascot at full natural size until a hard refresh. CSS now deploys
  with a short `max-age=60, must-revalidate` (like the HTML); Vite's
  content-hashed JS keeps the long cache. (Images under `assets/` remain
  long-cached — they're name-stable and change rarely.)

### Changed
- **Marketing site (`web/`) now uses the real spore.host brand art.** The landing
  hero leads with the full **`spore ● host` wordmark** (width-sized); the nav shows
  the real wordmark image (replacing the CSS-text + SVG-circle stand-in). Added Open Graph /
  Twitter social-card meta pointing at `spore-host-og.png`, so links unfurl with
  the brand card. Brand assets live under `web/assets/brand/` (logo, jellyfish
  mascot, hero, OG). The mascot and wordmark are the clean, transparent-background
  brand renders (`spore-host-mark` / `spore-host-wordmark`), so they sit correctly
  on the dark hero with no white box.

### Added
- **`portal-account-prober` — the scheduled caller the lifecycle state machine was
  written for** (`lambda/portal-account-prober/`, `infra/tofu/portal-account-prober/`,
  spore-host#491). Each run scans the account registry, assumes each account's
  `spore-portal-onboard` role, counts `spawn:managed` instances across 11 regions,
  and persists only the transitions `ApplyProbes` decided. This is what finally makes
  a stale `{base36}.spore.host` A-record expirable.
  - **A separate Lambda on purpose.** The ttl-reaper already assumes into customer
    accounts, but a *different* role (`spawn-ttl-reaper-ec2`, hand-listed in
    `REAPER_ROLE_ARNS`) — it holds no credentials for the roles the registry knows
    about, so pointing it at the registry would mean recording accounts it cannot
    reach as unreachable. And `portal-phone-home`, which does hold the trust
    relationship, is internet-facing under a Function URL: granting it
    assume-into-any-customer would put that one handler bug from the public edge.
    The prober has no URL and one EventBridge rule as its only invoker.
  - **`lifecycle.go`/`registry.go` extracted to a new `lambda/accountlifecycle`
    module** rather than copied. `ApplyProbes`' refusals are mutation-verified and a
    second copy would drift out from under those tests.
  - **Guards against two false-deprovision doors the prober's existence opens.**
    STS returns `AccessDenied` both for a *deleted* role (the uninstall signal) and
    for a role whose trust policy doesn't name us — and every role onboarded before
    this Lambda existed names only the phone-home role, so they will all deny it. The
    correlated-failure guard cannot catch that (it needs *every* probe to fail; this
    is a subset), so `ApplyProbes` now treats a denial as evidence **only for an
    account with a `lastSeenAt` baseline**: one that provably admitted us before.
    Separately, a probe that reached only *some* regions reports `EmptinessUnproven`
    and skips the dormancy evaluation — zero-of-a-partial-set is not zero — without
    re-stamping `lastInstanceAt`, so one failing region defers dormancy rather than
    blocking it forever.
  - **Read-only credentials despite a launch-capable role.** `spore-portal-onboard`
    can `RunInstances`, and a trust policy governs who may assume rather than what
    they may then do — so every assume attaches an STS **session policy** allowing
    only `ec2:DescribeInstances`. Effective permissions are the intersection, so a
    compromised prober cannot launch or terminate anything. That is what makes the
    new optional `ProberLambdaRoleArn` trust grant honest to ask for instead of
    shipping a second read-only role into customer accounts.
  - **Alarms on the refusal, not just on errors.** A run that concludes nothing
    because *our* credentials broke looks identical to a run with nothing to do, so
    the handler logs `REFUSING to conclude anything` and Tofu puts a metric filter +
    alarm on it. Ships with `dry_run = true`.
  - 35 prober tests (84%) + 8/8 mutations caught, including the end-to-end
    `TestRun_PreExistingAccountsSurviveTheProberRollout` (baseline-less accounts
    denying for 3×K runs *alongside* a healthy one, so the correlated-failure guard
    is demonstrably not what spares them) and its mandatory converse
    `TestRun_UninstallAfterBaselineIsDetected`.
- **Account lifecycle state machine for BYOA deprovisioning** (`lambda/accountlifecycle/lifecycle.go`,
  spawn#457 checkbox 2). Onboarding was one-way — the registry exposed only
  `PutAccount`/`GetAccount`, so nothing could ever conclude "this account is gone"
  and every artifact left behind was permanent. One of those artifacts is a real
  hazard: a Route53 A-record whose public IP has returned to the EC2 pool
  eventually resolves to an unrelated instance.
  - New `Account` lifecycle fields, all `omitempty`: `status`, `lastSeenAt`,
    `lastErrorAt`, `consecutiveFailures`, `lastInstanceAt`, `statusReason`,
    `statusChangedAt`. A row written before this change unmarshals to the zero
    value and reads as `active` via `AccountStatus()` — **no backfill needed**.
  - Four states — `active`, `unreachable`, `dormant`, `offboarded` — each existing
    to answer one question: is it safe to delete this account's DNS records?
    `DNSExpiryEligible` says yes for only `dormant` (emptiness *proven* through a
    working `DescribeInstances`) and `offboarded` (a human stated intent).
  - `ApplyProbes` is the pure state machine (no AWS, no clock — `now` is a
    parameter), driven by the liveness signal the reaper already pays for: it
    assumes every account's role every 10 minutes. Policy is K/N configurable,
    defaulting to K=6 consecutive failed runs (one hour) and N=30 days.
  - **Refuses to act on correlated failure**: if *every* probe fails, nothing
    changes. The reaper's role ARN embeds a CloudFormation-generated physical ID,
    so recreating that stack breaks every customer's trust policy at once — a
    machine acting on assume-role failure alone would forget the entire customer
    base because we redeployed. Same instinct as the DNS sweep's refusal to delete
    against a partial live set.
  - **`unreachable` deletes nothing**, deliberately. It is the state we would most
    like to clean up and the one where verification has become impossible, because
    the deleted role is what we would have verified through.
  - `ListAccounts` (paginated Scan) and `UpdateLifecycle` (UpdateItem, not Put — a
    Put would clobber a concurrent re-onboard's fresh ExternalId with the stale copy
    a reaper run happened to read) plus `Offboard` for the explicit human path. No
    `DeleteItem`: the registry is the audit trail.
  - 45 tests, mutation-verified — every guard above fails a test when reverted. The
    caller landed separately as `portal-account-prober` (above), which is where the
    `Scan`/`UpdateItem` grants live, so no permission ever existed without a caller.
    See spawn#457.
- **Docs: "Verify a download" section** in the installation guide — how to check a
  manually-downloaded release with keyless cosign (`cosign verify-blob --bundle`
  against the release workflow's OIDC identity) plus the checksum, for the CLIs now
  cosign-signed under spore-host#344. Notes that spored is verified automatically.
- **Docs: new "Worked transcripts" page** (`/guides/transcripts`) — complete,
  annotated terminal sessions using the tools' real output: a passing `spawn
  doctor`, a preflight blocked by a missing IAM permission (with the exact fix
  lines), a protected launch, `spawn status` showing the lifecycle-protection
  block, and terminate + cleanup verification. Linked from Start Here and the first
  instance guide.
- **Marketing site (spore.host) now deploys via CI.** New `deploy-site.yaml` syncs
  `web/` → the site bucket + invalidates CloudFront on every push to `main` under
  `web/**` (short HTML cache, long asset cache, post-deploy smoke). Previously the
  site shipped only via the manual `web/deploy.sh`, so homepage edits could sit in
  `main` unpublished and the live site drifted from source — the root cause of the
  stale-homepage findings in the external reviews. (`web/deploy.sh` stays for
  manual/emergency deploys.)
- **Docs + site: MCP client coverage and safety flow.** The MCP setup guide
  (`/guides/mcp-setup`) and reference (`/tools/mcp-server`) now cover **Claude
  Code** (`claude mcp add`), Windsurf, and a generic stdio-client section for
  Kiro/Codex/Zed/etc. — previously only Claude Desktop + Cursor. All surfaces
  (docs + `web/` homepage and library page) now document `spawn_terminate`'s
  two-phase `confirm=true` flow and ambiguous-name refusal, the deliberate
  no-launch boundary, and the `SPORE_PROFILE`/`~/.config/spore/config.toml`
  config options; corrected the marketing site's "no extra auth" wording.

### Security
- **spore-bot Lambda: bump `google.golang.org/grpc` 1.80.0 → 1.82.1** (indirect,
  via substrate) — resolves GHSA-hrxh-6v49-42gf (gRPC-Go xDS RBAC / HTTP/2, HIGH).

### Fixed
- **Site: homepage manual-install tab now has a working command.** It previously
  showed only a comment + a bare `tar` line using `$(uname -s)_$(uname -m)` (wrong
  case/arch for GoReleaser assets, and the wrong repo). It now uses the same tested
  installer as the Quick Start (lowercase OS, `x86_64→amd64`/`aarch64→arm64`) and
  links to other installation methods.
- **Docs: the manual-install snippet was broken on every platform.** The Quick
  Start "Manual" install commands matched release assets using `uname -s`/`uname -m`
  (`Darwin`/`x86_64`), but GoReleaser names assets with lowercase GOOS/GOARCH
  (`darwin`/`amd64`) — so the download URL resolved to nothing everywhere. The
  snippet now lowercases the OS and maps `x86_64→amd64` / `aarch64→arm64`.

### Added
- **Docs: new suite-wide Maturity & Support Policy page** (`/reference/maturity`).
  States in one place how mature each component is (six core tools Stable; HTTP
  API/SDK beta; workflow adapters experimental; streaming experimental), what
  compatibility to rely on (all tools pre-1.0 → **breaking changes bump MINOR**, so
  pin to a minor series), the platform support matrix (CLI OS/arch; what spawn can
  launch; GPU/EFA), and how deprecations/support work. Linked from the Reference
  index and sidebar; links to (does not duplicate) the workflow-adapter matrix.
- **CI: manual-installer platform matrix** (`install-matrix.yml`). Runs the
  documented manual `curl`-a-tarball install on macOS Intel/ARM and Linux
  amd64/arm64, then asserts `spawn`/`truffle` land on PATH and run — so asset-naming
  or install-doc drift turns into a red build instead of a broken first experience.
  On-demand + weekly, and re-runnable via a `repository_dispatch` from CLI releases.
- **Docs deploy is now a verifiable release artifact.** The rendered site footer
  carries a **build stamp** — the commit short-SHA (linked) and build date — so you
  can tell from the live site exactly which commit is deployed. The deploy workflow
  now runs a **post-deploy smoke** that polls the live `docs.spore.host` and fails
  the job if the just-built commit or canonical CLI strings (`spawn doctor`,
  `spawn connect`, `terminate`) aren't served, turning a silent stale-serve into a
  red build. HTML is now cached short (`max-age=60, must-revalidate`) while
  fingerprinted JS/CSS assets are cached immutably for a year — so returning
  visitors no longer see up-to-an-hour-stale pages.

### Fixed
- **Docs: MCP scope, SSH-key wording, and reaper guarantee-by-mode** (from a second
  external review). Reworded the How It Works MCP section — it no longer says the
  server "exposes all of the above"; it now states MCP does read/manage operations
  (find, status, stop, terminate, extend) and **cannot launch** by design. Corrected
  the SSH-key note in `how-it-works.md` and `architecture.md`: spawn imports your
  existing default public key and only generates/manages one under `~/.spawn/keys/`
  if you have none (never touches private keys) — matching the FAQ, aws-auth, and
  quickstart pages. Added the **lifecycle guarantee-by-deployment-mode** table
  (CLI-only / self-hosted backstop / hosted integrations, with the reaper's dry-run
  default) to the Safety page, previously only in `SECURITY.md`.
- **Docs: corrected `--cost-limit` description** (safety, glossary, spored, EC2
  tags). It's a **compute-only** ceiling (excludes EBS/storage), accumulates
  across stop/resume rather than resetting, **terminates** the instance, and fires
  independently of the TTL (first ceiling to fire wins). Matches the spored fix in
  spawn PR #400 (enforcement was resetting the cost clock on each restart).

### Added
- **Docs: execution-fabric restructure (plugins & workflow adapters).** Following a
  second review of the extension subsystem, regrouped the docs so spawn reads as an
  execution substrate with four extension layers — **Extend an instance** (instance
  plugins), **Run many jobs** (sweeps, arrays), **Coordinate multiple steps**
  (instance queues, pipelines, MPI), and **Workflow adapters** — instead of a flat
  "Advanced" list. New page **[Which execution tool?](https://docs.spore.host/guides/choosing-execution)**
  with two decision matrices (layer→question, need→tool) plus per-task-EC2 fit
  guidance. Renamed "Plugins"→"Instance plugins" and "Workflow Engines"→"Workflow
  adapters" (CLI flags unchanged).
- **Docs: parameter-sweeps now document existing concurrency/recovery controls** —
  `--max-concurrent`, `--budget`, `spawn sweep resume` (checkpoint), and
  `spawn sweep collect`, which the guide previously omitted.
- **Docs: instance-queue operational detail** — per-job `retry`/`env`/`result_paths`
  fields, per-job log paths, resume-skips-completed behavior, and Spot-interruption
  guidance, all verified against the spored queue runner.

### Changed
- **Docs: corrected workflow-adapter maturity.** The overview no longer calls the
  five engine integrations "first-class"; it now leads with a **status &
  compatibility matrix** (nf-spawn = experimental prototype; miniwdl = early,
  validation in progress; CWL/Snakemake/Airflow = v0.1.0 initial releases) and
  distinguishes "native adapter" from "production-ready." Experimental badges added
  to the Nextflow guide.
- **Docs: job-array `--min-viable` semantics clarified** — `{total}`/`JOB_ARRAY_SIZE`
  is the *requested* count and partial launches leave *sparse* indexes; shard
  schemes must not assume a dense range.

### Fixed
- **Docs: pipeline manual example was misleading** — clarified that `--on-complete`
  does not launch the next stage and that running `spawn launch` commands by hand
  is not a pipeline (the Lambda orchestrator chains stages from the DAG definition).
  Scoped `spawn pipeline` to coarse DAGs (not a scientific workflow engine) and
  marked stream mode (tcp/grpc/zmq) Experimental with its operational caveats.
- **Docs: instance-queue (batch-queue) sequencing contradiction** — stated plainly
  that jobs run strictly one at a time in topological order and `depends_on` is
  ordering only, not concurrency.
- **Docs: added a plugin Trust & permissions section** — installing a plugin runs
  its author's code locally and as root on the instance; documents what `github:`
  refs resolve to, the minimal-env/`env_passthrough` limit, `spawn plugin validate`,
  and links the tracked inspect/permissions gaps.

### Added
- **Docs: researcher-facing information-architecture overhaul.** Restructured the
  docs site around user intent instead of product structure, following an external
  review. New top-level nav: Introduction → Start Here → Common Workflows → Tools →
  Automation → Chat & AI Control → Administration → Reference (one global sidebar).
  New pages: **Security, credentials & data flow** (`/architecture`, "what runs
  where" trust/data-flow model), **Costs & safety guarantees** (`/safety`,
  auto-terminate failure boundaries + pre-launch cost estimation), **Waiting for
  scarce capacity** (a Lagotto first-use tutorial), **Glossary**,
  **Troubleshooting & common mistakes**, and **Event schemas**. The Guides landing
  is now three narrative user stories. Each tool page opens with a consistent
  *What it is / When to use / First commands* trio; Truffle gains a find-vs-search
  decision box, Spawn a three-tier progressive-disclosure map and a spawn-vs-spored
  "what runs where" diagram. Added audience/maturity badges (Beginner / Advanced /
  HPC / Automation / Stable / Beta …) with WCAG-AA colours in light and dark mode.
- **Docs: heterogeneous parameter sweeps** (spawn#372) — the sweeps guide now
  shows varying `instance_type`/`ami`/`spot` per entry (price-performance
  benchmark example), with the per-entry AMI auto-detection, the one-OS-per-sweep
  rule, and the detached-sweep `ami:` caveat.
- **Zenodo DOI**: spore.host is now archived on Zenodo with a citable DOI
  (concept DOI [10.5281/zenodo.21439339](https://doi.org/10.5281/zenodo.21439339),
  always latest). Wired into `CITATION.cff`, `codemeta.json`, and a README badge +
  Citation section.
- **`codemeta.json`** — CodeMeta (JSON-LD / schema.org) software metadata, for
  software registries and citation tooling; complements `CITATION.cff`.
- **`CITATION.cff`** — machine-readable citation metadata (GitHub renders a
  "Cite this repository" button). Foundation for the Zenodo DOI integration.
- **Docs AI-readiness: `llms.txt` manifest** (#424) — a curated
  [llmstxt.org](https://llmstxt.org) entry map, generated at build time from the
  sidebar (a `buildEnd` hook) so it can't drift from the nav.
- **Docs discoverability: `sitemap.xml`, per-page descriptions, OpenGraph** (#425)
  — set the VitePress `sitemap.hostname` (`docs.spore.host`); added a
  `description:` to ~40 content pages (→ real `<meta name="description">` and
  better AI/search snippets); added default OG/Twitter card `head` tags.

### Fixed
- **Site: resolved the "five vs six tools" inconsistency.** The marketing site
  now says "Six tools" and includes a **Spored** card (it was omitted); the docs
  already said six. `web/README.md`'s stale tool list updated to match.
- **Site: consistent HTTP API status.** The API is now labelled **beta / used by
  the SDK** everywhere — removed "coming soon"/"on the roadmap" framing on
  `web/library.html` (added an inline **Beta** badge to the endpoint block so it
  doesn't read as a live public contract) and reconciled the `guides/python-sdk`
  and `guides/self-hosting` wording.
- **Copy: clarified spore.host is not itself the host** — the hero, docs home,
  and How It Works now state up front that it runs on your own AWS account with
  your own credentials, with no new provider to sign up for.
- **Docs accessibility: WCAG AA contrast** (#423) — tool badges are small
  (0.7rem) bold text, so they need 4.5:1: several failed in light and/or dark
  mode. Badge text now uses per-mode colors that all clear 4.5:1, and dark-mode
  link text uses a lightened brand blue (the `#4059E5` override dropped to 3.09:1
  on the dark background); the hero brand button keeps its solid blue + white.

- **Docs: job arrays now document `--min-viable`** (spot partial-success floor)
  and parameter sweeps document `spawn alerts` (completion/failure/cost-threshold
  notifications via email/Slack/SNS/webhook) — both features the reference listed
  but no guide explained.

### Fixed
- **Docs: corrected the SSH/connectivity FAQ** — `spawn connect` logs you in as
  your own username (the instance matches your local user) and reuses your
  `~/.ssh/id_ed25519`/`id_rsa` key when present; added SSM/private-subnet and
  common-failure troubleshooting. Replaces the stale `ec2-user`/`spawn-default`
  and `--key-name` guidance.
- **Docs: corrected the Pipelines guide** — `spawn pipeline launch` takes a JSON
  definition file (not the fictional YAML + `--slack-workspace`/`--efs-id`
  flags), stages form a DAG via `depends_on`, and data is handed off with
  `data_input`/`data_output`. Also fixed `status`/`cancel`/`collect` (take a
  pipeline id) vs `graph` (takes the file).
- **Docs: rewrote the lagotto SageMaker section** — `--service sagemaker` now
  **submits your training job** (`--sagemaker-config`) when the EC2-family proxy
  fires; it is no longer notify-only. `--action notify` (alert only) and `spawn`
  (submit) are both valid; `hold` is rejected.
- **Docs: fixed the sidebar** — wired the orphaned Discord setup guide into nav
  and de-duplicated the two "Self-Hosting" entries into one group.

### Added
- **Docs: new "Managing Instances & Data" guide** covering the operational spawn
  commands that had no prose — `stage` (cross-region S3 staging), `snapshot` +
  `launch --attach-volume` (large reference data as an EBS volume),
  `upgrade-spored`, and `resources`/`orphans` (inventory + cost hygiene).
- **Docs: complete `plugin.yaml` field reference** in the Plugins guide (top-level,
  config params, conditions, local/remote phases, step fields, outputs) derived
  from the loader schema.
- **Docs: truffle overview now documents the shared `--profile`/`--account`
  config** and links the AWS auth guide.
- **Docs: the CLI command/flag reference is now generated + drift-gated.** Each
  CLI (spawn/truffle/lagotto) emits its exhaustive reference from the binary
  (`libs/docgen`); the umbrella vendors those fragments into `docs/gen/<cli>/`,
  and `docs/tools/reference/<cli>.md` collapsed to a thin prose shell that
  `@include`s them (spawn's reference dropped from ~1056 hand-maintained lines to
  a short shell). A new `sync-cli-docs.yaml` workflow re-vendors each CLI's
  reference from its latest release tag (fired by the CLI release, on demand, or
  weekly) and opens a PR, so the site's reference tracks the shipped binaries
  automatically. A `docs-build` CI job now gates the docs (VitePress build +
  `@include`/link check) — the site previously had no PR gate. (2026-07 docs audit.)

### Changed
- **Docs: code/command text now renders in Atkinson Hyperlegible Mono**, matching
  the body's Atkinson Hyperlegible for a consistent, high-legibility monospace.

### Security
- **spore-bot: removed the static `BOT_EXTERNAL_ID` cross-account fallback (fail
  closed).** Assuming a registration's cross-account role now requires that
  registration's own per-account `external_id` (generated at register time since
  the per-registration ExternalId change); a registration without one can no
  longer assume its role via the shared `spawn-bot` value, which has been
  removed. Safe now that both bot deployments run the per-account read path and
  no live registration depends on the shared value. Any account's
  `SpawnBotCrossAccount` trust policy must require its per-account ExternalId
  (spawn CFN `ExternalId` parameter) before that account's instances can be
  controlled (#413, #374).
- **rest-api: API keys are now stored and looked up by SHA-256 hash.** The raw
  `sk_...` key was the DynamoDB partition key, so a table dump yielded usable
  credentials. `validateAPIKey` now hashes the presented key and looks it up by
  hash; legacy plaintext-keyed rows still authenticate (dual-read) and are
  rewritten to their hashed form on first use, so the migration is transparent
  and needs no client changes. New keys must be inserted hashed (see
  `infra/DEPLOY.md`) (#374).
- **rest-api: request log now includes a truncated, non-secret KeyID.** Each
  request logs `keyid=` (first 8 hex chars of the key's SHA-256) for
  attribution; the previous `Principal.KeyID` exposed the raw key's first 8
  chars, which leaked the secret's prefix (#374).
- **spore-bot: cross-account role assumption now uses a per-registration STS
  ExternalId.** Registrations get a high-entropy `external_id` (generated at
  register time, or supplied by the admin so it can be pre-baked into the
  customer role's trust policy), and the assume uses it. (The shared
  `BOT_EXTERNAL_ID` fallback that initially backed this has since been removed —
  see above; EC2 `Resource:"*"` scoping is opt-in via the spawn CFN template.)
  (#374).
- **spore-bot: removed the dead log-only instance-identity verification.** The
  PKCS#7/embedded-cert check in the notify path (`verifyNotifyAuth` + embedded EC2
  certs, `signature.go`) never rejected anything — it only logged — and its
  embedded certs were unreliable across regions/rotations (same reason the
  dns-updater cert path was retired, #294). Keeping it misrepresented the crypto
  posture. The enforced control is (and was) the registry-membership gate: a
  notification is only delivered for an instance registered in the target
  workspace. Removed the file, the log-only call, the now-unused `NotifyRequest`
  identity fields, and the `fullsailor/pkcs7` dependency (#374).

### Fixed
- **spore-bot: `GetWorkspacesForPlatform` no longer hides a failed DynamoDB scan.**
  It previously returned "no workspaces" identically for an empty result and a
  scan error, masking outages; the error is now logged (#374).

### Changed
- **rest-api SMS handler owns its pending-reply types locally.** spawn is
  removing its dead `pkg/sms` (spawn#293); rest-api was the only cross-repo
  consumer and used only the inbound types (`PendingKey`/`PendingNotification`/
  `PendingTable`). Those now live in `lambda/rest-api/sms.go` (mirroring
  `lambda/spore-bot/sms_notify.go`, which already keeps its own copy); the
  `pkg/sms` import is dropped. No behavior change; rest-api still depends on
  spawn's `pkg/aws`/`pkg/config`.

### Security
- **Pinned the CI Go toolchain to 1.26.5** to clear GO-2026-5856, a `crypto/tls`
  standard-library advisory present in go1.26.4 (affects the Go Lambdas / modules
  built by CI). govulncheck is green again.

### Added
- **`infra/ci-runners/` — the self-hosted CI runner fleet is now versioned** (it
  previously lived only on orion.local, so fixes weren't reviewable) (#381). The
  Dockerfile, self-healing `entrypoint.sh`, compose, boot launchd unit, and a
  `boot-recreate.sh` recovery/boot script, with a README documenting the failure
  modes and operations.

### Fixed
- **CI runner fleet no longer fills its disk and orphans jobs** (#381). The
  ephemeral runners ran under `restart: always`, which restarts each finished
  container **in place** — so its writable layer (`_work` + a ~3.5GB Go build
  cache) grew unbounded across cycles (~7GB × 6) until the colima volume hit 80%+
  and a job mid-run ran out of space, dying with no recorded steps (a ~10-min
  GitHub timeout — this is what spuriously failed spawn#258). The entrypoint now
  self-heals each cycle (clears `_work`, caps the go-build cache, `--replace`
  re-registers), and a launchd boot unit recreates the fleet (not restart-in-place)
  after a host reboot, fixing the prior reboot crash-loop too. Recovery on the
  host reclaimed ~38GB (80%→13%).

### Fixed
- Corrected broken GitHub and pkg.go.dev links on the website and docs that
  assumed a monorepo layout: the tools are split repos, so `truffle`, `spawn`,
  `lagotto`, and the MCP server now link to their own `github.com/spore-host/*`
  repos (and Go imports use `github.com/spore-host/<tool>/...`, not a nested
  `spore-host/spore-host/...` path).
- Python SDK docs/site no longer say "coming soon" / "not on PyPI yet" — the
  `spore-host` package is published (`pip install spore-host`); point SDK links
  at the standalone `spore-host/python-sdk` repo.
- Fixed the `scttfrdmn/tap` Homebrew command on the dashboard (→ `spore-host/tap`)
  and added the missing `docs/public/favicon.svg`.

### Added
- **`infra/tofu/dns-updater`** — OpenTofu module bringing the hand-deployed
  `spawn-dns-updater` Lambda (Route53 record updater) under IaC, mirroring the
  `spore-bot` import-onto-live pattern (imports to a near-zero diff: only additive
  `managedby` tags). This is step 0 of the spawn#173 cutover that moves the DNS
  updater off the spoofable instance-identity-document auth onto the Function URL's
  `AuthType: AWS_IAM`. The module carries a gated `enable_iam_invoke` toggle (the
  `Principal: "*"` AWS_IAM invoke grant — scalable, no per-account enumeration) and
  documents the full cutover ordering; the destructive `AuthType` flip stays gated
  on a SigV4-signing fleet being fielded. See the module README.
- spore-bot formats the new `pre_stop_failed` / `pre_stop_timeout` lifecycle
  events (spawn#186): a failed or timed-out `--pre-stop` hook now shows as a
  loud orange/red Slack/Teams/Discord message (and SMS) carrying the hook's
  error/output tail, instead of being indistinguishable from a clean shutdown.
  Surfaces the spawn#184 data-loss shape (a pre-stop that "succeeded" saving
  nothing).

### Removed
- Dead `Registry.RedeemConnectCode` in spore-bot (audit L-health, #374). Connect
  codes are redeemed on the spawn side (`spawn bot register --connect-code`,
  which atomically deletes the shared-table item); the Lambda only issues them.
  The duplicate, never-called Lambda-side redeem method is removed to avoid
  misrepresenting the flow.

### Fixed
- **`extend` can no longer prematurely reap an instance** (audit M-corr, #374).
  The bot `/spore extend`, the REST API `extend` action, and the SMS `extend`
  reply now floor the new TTL deadline at `now + requested-duration`. Previously,
  if the instance had a missing/unparseable `spawn:ttl` (deadline anchored to a
  long-past launch time) or an already-expired `spawn:ttl-deadline`, the
  recomputed deadline could land in the past — terminating the instance at the
  moment the user asked to keep it alive. An extend now always grants at least
  the requested duration from the current moment.

### Security
- **Medium/Low audit hardening** (#374): the OAuth state HMAC now fails closed
  when `BOT_OAUTH_SECRET` is unset or still `change-me` (the old default let a
  forged state complete the flow); Twilio webhook signature verification is
  **required in production** (`SPORE_ENV=production`) and the
  `SKIP_TWILIO_SIGNATURE` escape hatch is ignored there; connect codes are now
  generated with `crypto/rand` (8 hex chars, ~4.3B) instead of a time-seeded
  value; and `MarkTerminated`'s DynamoDB retention now matches its documented
  7 days (was 24h).
- **Hosted REST API now enforces per-project tenant isolation** (audit C1, #369).
  Previously every handler received a validated API-key principal but never used
  it, so any valid key could list/launch/stop/terminate/extend **every** instance
  in the account. Launches are now stamped with `spawn:project=<key's project>`,
  and list/get/stop/start/hibernate/terminate/extend are scoped to the
  principal's project (fail-closed: a key with no project can't launch or reach
  any instance; non-owned instances return 404, not 403, so existence isn't
  leaked). **Operator note:** instances launched before this change carry no
  `spawn:project` tag and become invisible to the API — backfill the tag
  (`aws ec2 create-tags --tags Key=spawn:project,Value=<project>`) to re-expose
  them.
- **SMS "extend" reply now writes `spawn:ttl-deadline`** (not just `spawn:ttl`,
  which spored ignores — a silent no-op, same class as #371) and is capped at the
  7-day maximum.
- **Teams Bot Framework requests now fully validate the bearer JWT** (audit H4,
  #372). Previously a `Bearer …` request was trusted as long as the server-side
  `TEAMS_APP_ID` env was set — no token validation at all — so any caller of the
  public Function URL could forge a Teams activity. The token is now verified for
  RS256 signature against Microsoft's published JWKS, issuer
  (`https://api.botframework.com`), audience (`== TEAMS_APP_ID`), and expiry;
  `alg:none`/HMAC-confusion are rejected. Verification fails closed.
- **Slack/Teams signature verification now rejects an empty signing secret**
  (audit H5, #373). HMAC with an empty key is forgeable, and OAuth-installed
  Slack workspaces persist no per-workspace secret. Slack now falls back to the
  app-level `SLACK_SIGNING_SECRET` env (the secret is app-level, not
  per-workspace), and both verifiers fail closed when no secret is available.
- **Hosted REST API now enforces lifecycle bounds** (audit H3, #371). Unlike the
  CLI, the API called the spawn client directly and bypassed the 1h-idle
  zombie-prevention default, so an empty-TTL launch produced an instance with no
  deadline and no reaper tag. Launches with neither TTL nor idle timeout now get
  a default idle timeout, all TTL/idle/extend durations are capped at a 7-day
  maximum, and the `extend` action now writes `spawn:ttl-deadline` (not just
  `spawn:ttl`) so the extension actually takes effect (it was a silent no-op,
  same class as spore-host-mcp#11). The `/spore extend` and `/spore idle` bot
  commands gained the same deadline fix and 7-day cap.
- **spore-bot `/notify` now gates per-user DM and SMS fan-out on instance
  registration** (audit C2, spore-host/spawn#369-370 class). Previously the
  endpoint only checked that `workspace_id`/`instance_id` were non-empty, so
  anyone who learned an instance_id + workspace_id could trigger DMs to
  registered users and platform-billed SMS for an instance that wasn't theirs.
  DM/SMS now require the instance to be registered in the workspace
  (`InstanceRegisteredInWorkspace`); the channel-webhook path is left open (the
  workspace owner opted in, no per-user targeting or SMS cost). PKCS#7 identity
  verification is wired in as log-only for now (the embedded-cert path is
  unreliable cross-region; #294) and will flip to hard-reject once certs are fixed.

### Security
- Security CI hardened to a consistent gate across the suite: govulncheck now
  scans **all** Go modules (added `spore-bot` — previously only `rest-api`),
  added **gitleaks** secret scanning (MIT binary; org-license-free; allowlist for
  doc examples + test fixtures), and Trivy's filesystem scan now includes the
  **secret** scanner. The same Security workflow (govulncheck/gitleaks/Trivy/
  Semgrep) was added to the previously-unscanned tool repos (spawn, truffle,
  lagotto, nf-spawn, spore-host-mcp).

### Added
- **Infrastructure as code (OpenTofu), starting with spore-bot.** New
  `infra/tofu/spore-bot/` module — the first IaC in the umbrella — reconciles the
  previously hand-deployed spore-bot Lambda + Function URL under OpenTofu via
  `tofu import` (imported to a zero-functional-diff plan; only additive
  `managedby=opentofu` tags). Code and secret env vars stay out-of-band
  (`ignore_changes`), so deploys and secrets are untouched. Reference pattern for
  migrating the rest of the hand-rolled `setup-*.sh` infra.

### Fixed
- **spore-bot** Discord slash-command results now appear reliably: the async
  executor could PATCH the interaction's response before Discord registered the
  deferred ack (a 404 race — `/spore help` showed "thinking…" then nothing). The
  follow-up now retries a 404 with short backoff (#2).
- **spore-bot ran under prism-bot's IAM role** (`prism-bot-PrismBotFunctionRole`),
  a cross-project coupling that, among other things, denied writes to the
  `spore-bot-audit` table. Created a dedicated least-privilege **`spore-bot-role`**
  and repointed the function; spore.host's bot no longer borrows prism's identity.
- **spore-bot** delivers Discord lifecycle notifications (Phase 1 of
  spore-host/spawn#2): when an instance's notify platform is `discord`, the
  `/notify` handler posts a color-coded Discord embed (severity-colored, with
  instance/region/URL fields) to the workspace's channel webhook. Adds a
  `PublicKey` field to the workspace registry for Discord's Ed25519 interaction
  verification (used by Phase 2 slash commands). New `docs/guides/discord-setup.md`.
- **spore-bot** Discord slash commands (Phase 2 of spore-host/spawn#2): a
  `/discord` interactions endpoint verifies Discord's Ed25519 request signature
  (per-application public key), answers the PING/PONG handshake, and dispatches
  `/spore list|status|start|stop|hibernate|url|extend|connect` through the same
  async action machinery as Slack/Teams — replying with a deferred ack and
  editing in the result (meeting Discord's 3-second deadline). Multi-tenant: any
  guild installs the published app and registers via `spawn notify workspace-add
  --platform discord`. New `scripts/register-discord-commands.sh` registers the
  global slash command; setup guide extended with the Phase 2 install flow.
- **spore-bot** honors the friendly account-name DNS segment: it displays
  `{name}.{account-name}.spore.host` when the instance has a `spawn:account-name`
  tag (falling back to base36) and matches a user-typed target against either
  form (spore-host/spawn#121, #357 / #358).
- README documents Windows support (ISO → AMI → launch → RDP/SSH) and a Quick
  Start example (#355).
- `CLAUDE.md` records the project-wide **SemVer 2.0.0 + Keep a Changelog** policy
  that applies to every spore.host repo (#355).
- CI runs per-Lambda-module tests and bootstrapped `rest-api` Lambda coverage
  (#337).

### Changed
- Relocated the `spore-bot` Lambda from the spawn repo into this infra monorepo.
- Bumped `codecov/codecov-action` v5 → v7 (#350).

### Removed
- Untracked the 18 MB committed `lambda/spore-bot/spore-bot` build artifact (now
  gitignored; regenerated by the build).

---

Earlier history is in the
[commit log](https://github.com/spore-host/spore-host/commits/main) and the
[pull requests](https://github.com/spore-host/spore-host/pulls?q=is%3Apr+is%3Amerged).
