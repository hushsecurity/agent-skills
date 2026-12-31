# Changelog

All notable changes to plugins in this repository.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Each plugin is versioned independently and tagged as `<plugin-name>-v<X.Y.Z>` (e.g. `hush-uam-v0.1.0`).

## [Unreleased]

### Added

- `hush-uam-manifest`: every scope on Datadog's [permissions list](https://docs.datadoghq.com/account_management/rbac/permissions/#permissions-list), such as `events_read`, which lets a key search events. The added scopes need a Hush release that accepts them.

- `hush-uam-manifest`: the Datadog `metrics_read` and `timeseries_query` scopes, which let a key list metrics and query them. Both need a Hush release that accepts them.

- `hush-uam-manifest`: the `cloudflare` credential and privilege type. The credential holds a Cloudflare account API token with only `Account API Tokens Write` and its `account_id`; Hush creates an account API token per policy version with the privilege's `grants`, each a set of permission groups on the account, zones, R2 buckets or Workers, limited to a required `client_ip` filter, and deletes it when the version is revoked. The same token is delivered as R2 S3 keys with the endpoint of the privilege's jurisdiction. Hush creates no Cloudflare privileges; the reference offers common group sets as presets. On Kubernetes, deleting `client_ip` from a manifest keeps the stored filter, so the reference clears it with `all_ips: true`, and every update of the credential CR sends the root token again, which issues a new token to every policy. The floor is chart hush-am 0.34.2, and on Terraform provider 1.44.0. New `references/cloudflare.md` reference file and catalog entry in `SKILL.md`.

- `hush-uam-manifest`: the `coralogix` credential and privilege type. The credential holds a Coralogix team API key with the `APIKeys` preset, the team's `region` and its Company ID as `team_id`; Hush creates a team API key per policy version with the privilege's `presets` and `permissions`, and deletes it when the version is revoked. With `SendData` alone the key is a Send-Your-Data key, for OpenTelemetry collectors, which read it as `CORALOGIX_PRIVATE_KEY`; Coralogix refuses `SendData` beside any other grant. Grants that manage API keys are emitted only after asking. On Kubernetes, a list left out of a manifest keeps its value, so the reference clears one with `[]`. The floor is chart hush-am 0.38.1, and on Terraform a provider release after 1.48.0. New `references/coralogix.md` reference file and catalog entry in `SKILL.md`.

- `hush-uam-manifest`: `db` on MongoDB Atlas grants and the `LIST_SEARCH_INDEXES` action. A grant applies to its `db`, or to the credential's `db_name` when left out, so one Atlas credential and policy can reach several databases with different actions on each. `LIST_SEARCH_INDEXES` takes effect only with `FIND` on the same resource, and the skill puts both in the grant. Both need a Hush release that accepts them; on Terraform, `db` needs provider 1.45.0 or later. Grants that share an action need chart hush-am 0.38.0 or later, which the API does not check, so the skill raises it.

- `hush-uam-manifest`: the `unit` credential and privilege type, for Unit (unit.co). The credential holds a Unit Org API token and its `environment` (`sandbox` or `live`); Hush mints an Org API token of the same Unit user per workload with the privilege's `scopes`, limited to `source_ips` or explicitly to `all_source_ips`, and to some accounts or cards with `resources` or explicitly to every one with `all_resources`, and deletes it when the credential rotates. `source_ips` and `resources` bind only the minted token, not the tokens a workload mints from it. Revocation is partial: any Unit token can mint further tokens of its user that Hush never revokes, and the reference says so for every Unit policy. Money-moving scopes and `customer-token-write` are emitted only after asking. The floor is chart hush-am 0.38.0, and on Terraform provider 1.45.0. New `references/unit.md` reference file and catalog entry in `SKILL.md`.

- `hush-uam-manifest`: the `statsig` credential and privilege type. The credential holds a Statsig Console API key with the `omni_read_write` and `can_access_keys` scopes; Hush mints a server secret key or, with `key_type: client`, a client API key per workload, optionally limited to `environments`, a `target_app_id` and `secondary_target_app_ids`, and deletes it when the credential rotates. Statsig takes up to about five minutes to accept a new key. The floor is chart hush-am 0.34.1, and on Terraform a provider release after 1.41.0. New `references/statsig.md` reference file and catalog entry in `SKILL.md`.

- `hush-uam-manifest`: the `redis_cloud` engine on `redis`, for Redis Cloud (formerly Redis Labs) databases, which refuse the ACL commands the `redis` engine uses. Hush manages the users through the Redis Cloud API with an API account key (`api_key`) and user key (`api_secret_key`, write-only), and binds each one to the database named by `redis_cloud_subscription_id` and `database_id`; `host`/`port` stay the endpoint the workload connects to. The skill asks which endpoint the workload uses, public or private, and raises the requirements most often missed: the user key's CIDR allow list must include hush-uam's egress address, and it must belong to a user with the Owner role. The floor is chart hush-am 0.33.2, and on Terraform provider 1.39.0.

- `hush-uam-manifest`: the `pinot` credential and privilege type. Hush writes an ephemeral Pinot broker `USER` through the controller's `/users` API, limited to optional `tables`/`exclude_tables`; it gets no controller access. `exclude_tables` needs Pinot 1.4.0 on the controller and the brokers: on an older controller, or one whose version Hush cannot read, the policy fails. The cluster must keep its users in ZooKeeper, and the root user must be `ADMIN`. An optional `broker_url` lets Hush check that the broker accepts each user, and gives templates a query URL; `tls_ca` verifies it too. Kubernetes only: Terraform has no Pinot resources yet, recorded as a provider gap. The floor is chart hush-am 0.33.0.

- `hush-uam-manifest`: the `github_app` credential type, a dynamic credential that mints short-lived GitHub App installation tokens on github.com. The credential takes the App's `client_id` (or numeric App ID) and `installation_id` (a string) in `config` and the PEM private key through `secretRef.private_key`. The matching `github_app` privilege takes `repositories` (bare names, empty for every repository of the installation) and `permissions` (a map of GitHub App permission to `read`/`write`/`admin`, with the levels each one accepts listed). Its only delivery is the new seventh mode, `github_app` (`github_app_delivery_config` on Terraform), which keeps a fresh token file and a `gh` login in the pod and, with `git_credential_helper` (default `true`), configures git for github.com; it forbids `k8s:container-name`. A container with `envFrom` does not get the git helper. The floor is chart hush-am 0.33.1; on Terraform it also needs a provider release after 1.38.0. New `references/github_app.md` reference file and catalog entry in `SKILL.md`.

- `hush-uam-manifest`: `all_databases` on MongoDB grants. A grant with it applies to every database instead of the credential's `db_name`, so one privilege can read the same collection in every tenant's database. Such a privilege works only with a credential whose `auth_source` is `admin`; the skill confirms with the user before emitting it with any action outside MongoDB's built-in `read` role (`changeStream`, `collStats`, `dbHash`, `dbStats`, `find`, `killCursors`, `listCollections`, `listIndexes`, `listSearchIndexes` and `planCacheRead`), or with `all`. On Terraform it needs provider 1.33.0. With a custom role instead of `userAdminAnyDatabase`, the root user needs `grantRole` on `admin` for it.

- `tools/mcp/`: a generated copy of `hush-uam-manifest` for the Hush MCP server (lens) to serve as a document, so Ask Hush and other MCP clients can run the interview. A preamble covers what those clients may lack (a question tool, the user's repo, a filesystem) and points the agent at lens's read tools, so it can offer policy suggestions and existing credentials, privileges and policies instead of asking for them. The Claude Code skill is unchanged.

- `hush-uam-manifest`: the AccessPolicy `priority`. When two policies can match the same workload and deliver the same environment variable, file or cloud identity, the skill gives the one that should win a higher `priority`, since no attestation criterion can keep the other policy away from a workload. For two `sdk` policies it offers criteria that do not overlap instead, since the priority decides an SDK secret only between policies with identical criteria. It asks only when the request or the repo shows such an overlap, and leaves the field out otherwise. A new *Overlapping policies* section in `SKILL.md` explains the rule: the higher value wins, 0..1000, default 0, and between equal priorities the winner is arbitrary.

  The floors are recorded in Compatibility: chart hush-am 0.29.0 on either target, which on Kubernetes also brings the CRDs and the operator the field needs, and on Terraform provider 1.28.0. Below a floor the skill offers criteria that do not overlap instead. The two targets differ when the field is removed: on Kubernetes omitting `priority` leaves the value in Hush UAM alone, as with `enabled`, so the skill writes `priority: 0` on the policy that should lose, while on Terraform removing it resets it to 0. On Kubernetes the skill also says to add `priority` only after the upgrade has finished, since a priority set while the operator of an older chart still runs can be lost without any error, and how to recover one set too early: re-apply the manifest with another change to the policy's spec, such as its description.

### Changed

- `hush-uam-manifest`: UAM policies also go on `systemd` deployments, the kind of a Linux VM running any Hush component, when an access manager is installed there. Such a deployment takes only EC2 policies (`oidc_provider_id` with `aws-ec2:` criteria) and refuses `k8s:` ones, and a `k8s` deployment refuses `aws-ec2:` criteria; `jwt:` criteria are no longer accepted. The skill does not author EC2 policies yet and tells the user so, asking for the deployment's kind when the configuration does not show it. `SKILL.md` no longer calls the five `k8s:` criteria the complete set. The API refuses a policy on a deployment without an installed access manager, so one declared in the same configuration needs a second apply. EC2 policies need a Hush release that accepts them, and on Terraform a provider release later than 1.49.0: 1.48.0 lacks `oidc_provider_id`, and 1.49.0 takes it only with `jwt:` criteria.

- `tools/mcp/`: drop the interview mechanics. The copy no longer prescribes a question format, rounds or a reply shortcut, and the body loses *How to ask*, the `defaults` shortcut, *Batching strategy* and *Adding a new type*. In Ask Hush those rules produced 8 or 9 questions in one message, then a reply shortcut that picked a value the guide says to always ask. The agent now asks in its own way, under one kept rule: never invent a value the guide gives no default for.

### Fixed

- `hush-uam-manifest`: pin the Terraform provider at `~> 1.33`, the current release and the first with `all_databases`, instead of `~> 1.24`. The secret-store note no longer calls the per-kind `prefix` rules unreleased: they shipped in provider 1.25.0, and the plain-prefix advice now applies only to a provider pinned below that.
- `hush-uam-manifest`: the interview no longer offers an `I'll provide it now` option for required fields that have no default. In a live run the option gets clicked, comes back as the answer, and the field has to be asked again. The question text now says to pick `Other` and type the value, and the listed options are concrete: a contextual guess or a clearly marked placeholder.

## [hush-uam-v0.6.0] - 2026-09-18

### Added

- `hush-uam-manifest` now writes **Terraform** as well as Kubernetes. The Hush model is the same either way — same 29 credential types, same five attestation criteria, same six delivery modes, same privilege shapes, same permissions on the auth principal — so the skill stays one skill and picks a target instead of splitting in two. It infers the target from the repo (`*.tf` and `.terraform/` against `kustomization.yaml` and existing `am.hush.security` YAML), asks when the evidence is ambiguous, and reads the matching reference file before emitting anything.

  `SKILL.md` keeps what both targets share and hands the syntax to two new files. `references/terraform.md` covers the provider block and realm, the `hush_<type>_access_credential` naming, the write-only secret pattern, `deployment_ids`, `hush_secret_store`, the six delivery blocks and the `$${}` template escaping. `references/kubernetes.md` holds what used to be inline in `SKILL.md` — the fixed `hush-security` namespace, the CRD shapes, `keyMappings`, the `name`/`id`/`remoteName` ref forms and the `enabled` drift rule — unchanged in substance.

  Four differences are worth knowing before generating either form. Terraform has no namespace and an explicit `deployment_ids` instead, required on every credential and policy, capped at one and effectively immutable. It has no `secretRef`: secrets are inline arguments, and the write-only form needs `<field>_wo` **and** `<field>_wo_version` together, since the two are `RequiredWith` each other. It has no `remoteName`, so an externally created credential must be referenced by its `acr-` id or imported. And the `enabled` advice inverts — omitting it in Kubernetes opts out of drift correction, while in Terraform it simply defaults to `true` and is always reconciled.

  The sharpest one: `hush_access_policy` has no cross-field validation at all. The rules the CRD enforces at apply — WIF matching its credential type, `k8s:container-name` barred from WIF delivery, `subject_kind = service_account` needing both `k8s:ns` and `k8s:sa`, the env-name regex, static credentials refusing privileges — are checked only by the API, so a clean `terraform plan` proves nothing. The skill carries those rules itself.

  Per-type reference files gained a `## Terraform` section only where they actually diverge; twelve did. Most are renames or secret-argument notes, but several are capabilities Terraform cannot reach at all, and the skill now says so rather than emitting HCL that fails: no `hush_mariadb_access_privilege`, no `service_account_bound` on `gemini`, no EU `host` on `sendgrid`, no API-key auth on `elasticsearch`, no `graph_api_permissions` on `azure_app`, and only five of the API's sixteen `object_type` values on the postgres privilege. Two provider enums disagree with the API outright and are flagged as traps: `mysql` `ssl_mode` spells `verify-ca` with an underscore, which makes certificate verification unreachable from Terraform, and the `rabbitmq` privilege accepts a `none` tag the API rejects. All of these are recorded in HUSH-7704.

  Also corrected while auditing: `references/datadog.md` documented only the default `site`, and now lists all seven the API accepts.

### Changed

- `hush-uam-manifest` corrects three things on the Kubernetes target. The CRs do not have to live in `hush-security` as such: the operator watches the namespace the `hush-am` chart is installed in, which is `hush-security` in a standard installation, so the skill still says that but now honours a `HelmRelease`, Argo `Application` or values file that installs hush-am elsewhere. A `plaintext` credential's Secret key does not have to be called `secret`: a single-entry Secret works under any key, a multi-entry one is rejected, and `keyMappings: {secret: <key>}` is the fix. And `references/kubernetes.md` now says what happens after `kubectl apply`: order does not matter because a policy retries until its `name` refs resolve; deleting a CR deletes the Hush object, and a credential or privilege still referenced by a policy waits in `Deleting`; a re-created CR of the same name adopts the existing object while a rename creates a new one; `spec.config` may not set `foreign_id`; and `kubectl get` shows the operator's sync state beside what Hush UAM reports.

  One of those is a warning rather than a rule. Editing the referenced Secret alone does *not* re-sync the credential — the operator drops that reconcile when the CR generation and the remote `modified_at` are unchanged — so a rotated root secret needs a `spec` change on the CR as well, and the skill tells the user so.

  The three WIF references gained what the cloud side needs: the JWT subject forms for `hush_subject` and `service_account`, that the credential's `issuer_url` and `audience` are read from the Hush UI or API rather than the CR status, and the shape of trust each cloud expects. `references/mysql.md` says how a read-write preset is expressed, since the DML privileges exist only at table scope.

  Every claim above was read off the operator and chart sources, and `scripts/check-claims.py` now verifies the Kubernetes target the way it verifies Terraform (see the README).

### Fixed

- `hush-uam-manifest`: the `azure_managed_redis` client-pair freshness rule is documented as applying only when a pair is stored. A credential created without `client_id`/`client_secret` holds no secret to invalidate, so its `tenant_id` can be moved on its own; the reference previously implied every tenant change needs a matching `client_secret`, which would push a default-credential-chain credential into adopting a pair it did not ask for. Requires the midgard fix (midgard#377) to be deployed.

## [hush-uam-v0.5.0] - 2026-08-06

### Added

- `redis` credential: `azure_managed_redis` engine (`config.engine: azure_managed_redis`) alongside the existing `redis`, `elasticache`, and `aiven` engines. An Azure Managed Redis cluster (`Microsoft.Cache/redisEnterprise` — classic Azure Cache for Redis is not supported), addressed by `tenant_id` + `subscription_id` + `resource_group` + `cluster_name`, all four required at create and none unsettable later. AMR has no password users, so each credential is an Entra ID application rather than a Redis ACL user: the optional `client_id` + `secretRef.client_secret` pair is the *root* credential driving the Graph/ARM calls (both-or-neither; omit both to use hush-uam's own workload identity), while the *delivered* `client_id`/`client_secret` are a freshly minted per-credential app whose service principal object ID is the delivered `username`. Hush resolves the endpoint from ARM, so none of the redis/elasticache/aiven fields (`host`, `port`, `password`, `username`, `database`, `tls`, `tls_ca`, `cache_engine`, the ElastiCache fields, `token`, `project`, `service_name`) may be set — and the check is presence-based, so an explicit `null` is rejected too. There is no connection-string template and no `password`/`database`/`tls_ca` to deliver: the workload exchanges the client pair for an Entra token scoped to `https://redis.azure.com/.default`, so delivery is split env vars (`AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `REDIS_USERNAME`, `REDIS_HOST`, `REDIS_PORT`). The privilege schema is unchanged; the grants are carried by an AMR access policy assignment's access string, with channels always scoped explicitly and authentication tokens dropped. Auth-principal requirements documented: Graph `Application.ReadWrite.OwnedBy` (application permission, admin consent; `Application.ReadWrite.All` only when the same root credential also backs an `azure_app` credential over a pre-existing app), five `Microsoft.Cache/redisEnterprise` ARM actions, egress to `login.microsoftonline.com`/`graph.microsoft.com`/`management.azure.com`, and the `2026-05-01-preview` `Microsoft.Cache` API version — all of which fail permanently rather than retrying when unsatisfied. Documented in `references/redis.md` (and the cursor mirror); `SKILL.md` catalog, structural-decisions, and connection-string notes updated. Compatibility floor recorded as hush-uam v0.18.0 / chart 0.22.1.

- `SKILL.md` `## Compatibility`: version floors for the type- and engine-level features that were previously unrecorded — `kafka` credential type (hush-uam v0.15.0 / chart 0.19.0) and `redis` engine `aiven` (v0.17.0 / 0.21.0) — plus the input-flow wiring that acts on them. These floors are enforced by the Hush API at reconcile time, not by the CRD at apply time, so `kubectl apply` succeeds and the create fails afterwards with a version error; the section now distinguishes the two failure modes explicitly. The step-0 version probe only ever covered the `remoteName` ref form and is skipped on the fresh-trio path, which is exactly where a type/engine floor applies, so the floor check now lives in the credential block (step 2) where the type and engine are both known, and the post-manifest note (step 9) is no longer gated on `remoteName`. A shortfall never causes the chosen type/engine to be dropped — unlike `remoteName` there is no alternative manifest shape — it is generated and warned about. Floors also noted in `references/kafka.md` and `references/redis.md`, and "Adding a new type" now points at the Compatibility table.

### Fixed

- `kv` credential reference: `config.keys` does not exist in the API and is now gone from `references/kv.md` (and the cursor mirror). The correct shape is `secretRef` alone — the operator builds the API's `items` field (`{key, value}` pairs) from the Secret's entries, with `keyMappings` to select/rename — plus an optional inline `config.items` for non-sensitive values. The bogus `keys` list was forwarded as an unknown field that create tolerated (`AccessCredentialIn` allows extras) but every update rejected (`AccessCredentialChange` is strict), so a manifest generated from the old reference worked once and then failed on the first PATCH, never recording `status.foreignId` and blocking adoption by a replacement cluster (HUSH-6962). Also documented: `keys` exists only in API responses, and removing a Secret key still referenced by a policy's delivery config is rejected.

- `aws_access_key` credential reference: document the `config.permission_boundary` flag (boolean, default `false`) that was missed when the skill was authored — it predates the skill by eight days (HUSH-5638). When `true`, each provisioned IAM user is created with the privilege's first policy ARN as its permissions boundary, in addition to the normal policy attachment (HUSH-6962).

## [hush-uam-v0.4.0] - 2026-07-13

### Added

- `redis` credential: `aiven` engine (`config.engine: aiven`) alongside the existing `redis` and `elasticache` engines. An Aiven-managed Valkey service — authenticated with an Aiven REST API token via `secretRef.token`, addressed by `project` + `service_name`. Hush resolves the host/port and mints the user via the Aiven API, so none of the redis/elasticache connection or auth fields (`host`, `port`, `password`, `username`, `database`, `tls`, `tls_ca`, `cache_engine`, and the ElastiCache fields) may be set; `cache_engine` in particular is not taken (Hush resolves the valkey-family variant from the live service). `engine` is fixed at create. The `elasticache` engine now validates `cache_engine` against `redis`/`valkey`. Redis privilege `keys`/`channels` entries must each be a single whitespace-free token. Documented in `references/redis.md` (and the cursor mirror); `SKILL.md` catalog, structural-decisions, and connection-string notes updated.

- `rabbitmq` credential: `config.auto_rotate_root` flag (boolean, default `false`). When `true`, Hush periodically rotates the root/admin credential itself (the `password` in `secretRef`), not just the ephemeral per-workload users; the rotation interval is 30 days. RabbitMQ is currently the only credential type that supports root rotation. Documented in `references/rabbitmq.md` (and the cursor mirror).

## [hush-uam-v0.3.0] - 2026-06-22

### Added

- `kafka` credential type — dynamic credential that provisions an ephemeral per-workload Kafka user and ACLs. Two engines selected by the `config.engine` field (fixed at create): `native` (self-hosted brokers; admin SASL user via `secretRef.password`, with `bootstrap_servers`/`sasl_mechanism`/`tls`/`tls_ca`) and `aiven` (Aiven-managed service; API token via `secretRef.token`, with `project`/`service_name`). Each engine accepts only its own fields, enforced per-engine at the API. Matching `kafka` privilege type with `acls[]` of `{resource_type, resource_name, pattern_type, operation, permission_type, host}` (`pattern_type` is one of `LITERAL`/`PREFIXED`, `permission_type` is one of `ALLOW`/`DENY`; consumer/producer/full-access presets documented). New `references/kafka.md` reference file and catalog entry in `SKILL.md`.
- `temporal_cloud` credential type — dynamic credential that provisions ephemeral Temporal Cloud API keys via an admin API key supplied through `secretRef.api_key` (no `config` block on the credential). Matching `temporal_cloud` privilege type with `grants[]` of `{namespace, permission}` where `permission` is one of `read`, `write`, `admin` and namespaces must be unique. New `references/temporal_cloud.md` reference file and catalog entry in `SKILL.md`.

## [hush-uam-v0.2.0] - 2026-05-20

Tracks `am.hush.security/v1alpha1` as shipped in hush-uam ≥ v0.11.0 / helm chart `hush-am` ≥ 0.16.0.

### Added

- Support `remoteName` + `type` as a third form for `accessCredentialRef` and `accessPrivilegeRefs`, alongside the existing `name` and `id` forms. Resolves an externally-managed credential or privilege by its Hush UAM display name. Requires hush-uam ≥ v0.11.0 and helm chart `hush-am` ≥ 0.16.0.
- `## Compatibility` section in `SKILL.md` with a per-feature version-floor table, plus a conditional installed-versions probe in the input flow: when the user reports an older cluster, the skill drops `remoteName` from the offered ref forms and emits an "upgrade to unlock" tip.
- Post-manifest warning when `remoteName` is used, covering both the version floor and the name+type uniqueness requirement (ambiguous resolution turns the policy status to `error`).

### Fixed

- `plaintext` credentials no longer emit an empty `config: {}` block — the type has no `config` fields, so the key should be omitted entirely.
- `mysql` / `mariadb`: `ssl_mode` enum values are now the lowercase-hyphenated wire form (`disabled`, `preferred`, `required`, `verify-ca`, `verify-identity`) instead of the uppercase Python enum names — the backing enum is `HyphenatedStrEnum`.
- `snowflake`: `auth_method` value `key-pair` (hyphenated) instead of `key_pair` — same `HyphenatedStrEnum` rule. Connection-string-template note updated to match.
- `kv`: config field is `keys: List[str]` (flat string list), not `items: [{key: <name>}]`. The previous shape would have been rejected by the Pydantic model.
- `elasticsearch`: `port` and `tls` are required (no Pydantic defaults); they were previously labeled `# default` and `tls` was emitted as `false`, which is a poor production recommendation. Now labeled as required with `tls: true` shown in the example.

## [hush-uam-v0.1.0] - 2026-05-10

Initial public release of the `hush-uam` plugin. Tracks operator API version `am.hush.security/v1alpha1`.

### Added

- `hush-uam-manifest` skill for authoring `AccessCredential`, `AccessPrivilege`, and `AccessPolicy` CRDs.
- Per-type reference files under `references/` covering all 26 supported credential types.
- Auth-principal permission lists for every type that has them.
- Connection-string templates for DB-style types.
- Drift-correction handling for the `enabled` field on `AccessPolicy`.
- Resource-grouped, policy-first structured input flow via `AskUserQuestion`.
- Cursor wrapper at `tools/cursor/hush-uam/` generated from canonical content by `scripts/sync-tools.sh`.

[Unreleased]: https://github.com/hushsecurity/agent-skills/compare/hush-uam-v0.6.0...HEAD
[hush-uam-v0.6.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.6.0
[hush-uam-v0.5.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.5.0
[hush-uam-v0.4.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.4.0
[hush-uam-v0.3.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.3.0
[hush-uam-v0.2.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.2.0
[hush-uam-v0.1.0]: https://github.com/hushsecurity/agent-skills/releases/tag/hush-uam-v0.1.0
