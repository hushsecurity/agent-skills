# cloudflare

Cloudflare credentials and privileges. Dynamic credentials: with the root token, the access manager creates a Cloudflare account API token per policy version, scoped by the privilege, and deletes it when the version is revoked. The token can reach most Cloudflare products: DNS, Workers, Pages, WAF, R2 and more. The same token also yields S3 keys for R2. A privilege names no account, so one privilege can serve credentials of several accounts.

## Credential

```yaml
config:
  account_id: "<account-id>"   # 32 lowercase hex characters; quote it
secretRef:
  name: <k8s-secret>
  # canonical key: api_token
```

`secretRef` keys: `api_token`.

- `account_id` -- the 32 lowercase hex characters on the account's home page and in the dashboard URL. Any other value is rejected. Quote it in YAML: an ID of digits only would read as a number.
- `api_token` -- the root token, 1 to 4096 characters. Hush creates and deletes the workloads' tokens with it; it never reaches a workload. It must hold no space, newline or control character, and a pasted token often ends in a newline. See the permissions below.

Every time the root token is sent, every policy on the credential gets a new token. **On Kubernetes the operator sends it with every update of the credential CR**, so any `spec` change, even to `description`, issues a new token to every policy that uses the credential. Each old token counts against the token quota below until it is revoked.

A root token works only in its own account, so a new `account_id` needs the new account's root token in the same change. On Kubernetes, update the Secret first, then `account_id`: the operator sends whatever token the Secret holds, so the API cannot tell an old token from a new one, and a policy attached later fails with an authentication error (Cloudflare answers `403`, code `9109`). The API refuses to change the account (409) while any policy or dynamic credential uses the credential, or while a token issued from it awaits revocation. To move to another account, create a credential for it.

## Privilege

```yaml
config:
  grants:                                    # 1 to 10, in order; at least one allow
    - effect: allow                          # allow or deny
      permission_groups: ["DNS Write", "Zone Read"]
      resources:
        type: zones                          # account, zones, r2_buckets or worker_scripts
        zones: ["023e105f4ecef8ad9ca31a8372d0c353"]   # or all_zones: true
    - effect: allow
      permission_groups: ["Workers R2 Storage Bucket Item Read"]
      resources:
        type: r2_buckets
        buckets: ["photos"]                  # or all_buckets: true
        jurisdiction: eu                     # default (when omitted), eu, fedramp or us
  client_ip:                                 # required
    in: ["192.0.2.0/24"]                     # or all_ips: true
    not_in: ["192.0.2.10/32"]                # optional
```

Each grant becomes one policy of the token. A `deny` grants nothing by itself: it only narrows an `allow`, and the token refuses everything no `allow` names.

| `resources.type` | Fields | Permission group scope |
| --- | --- | --- |
| `account` | none | account |
| `zones` | `zones` (1 to 300 zone IDs) or `all_zones: true` | zone |
| `r2_buckets` | `buckets` (1 to 300) or `all_buckets: true`, and `jurisdiction` | R2 bucket |
| `worker_scripts` | `scripts` (1 to 800 Worker tags) or `all_scripts: true` | Worker script |

- **Every zone, bucket or Worker is the `all_*` flag.** A grant sets its list or its flag, never both and never neither, and never an empty list. Offer the flag only when the user asks for every zone, bucket or Worker. A field of another type is rejected, even `false` or `[]`.
- `permission_groups` -- 1 to 50 names, each listed once, exactly as Cloudflare's API spells them, case-sensitive: `DNS Write` where the dashboard says `DNS: Edit`. Each must apply to the grant's type: `DNS Write` on an `account` grant fails. Quote each name in YAML, as some hold a colon (`Load Balancing: Monitors and Pools Write`). A few names have one group per scope, such as `Logs Write`: the one that fits the grant's type is used.
- **The API does not check the names.** The access manager looks each one up when it creates the policy's token, before it creates anything. An unknown name fails the policy with `no permission group named "<name>"`, a group of another scope with `does not apply to resources of type ...`, and a group the root token cannot grant with `the root token cannot grant "<name>"`. A zone ID outside the account fails when Cloudflare creates the token. The policy stays in error until the privilege is fixed. Confirm the names with the user. This lists the groups the root token can grant, and the scope tells which `resources.type` takes each:

  ```shell
  curl -H "Authorization: Bearer <root token>" \
    "https://api.cloudflare.com/client/v4/accounts/<account_id>/tokens/permission_groups" |
    jq -r '.result[] | "\(.name) | \(.scopes | join(",")) | selectable=\(.is_selectable)"'
  ```

  `com.cloudflare.api.account` is `account`, `com.cloudflare.api.account.zone` is `zones`, `com.cloudflare.edge.r2.bucket` is `r2_buckets`, and `com.cloudflare.edge.worker.script` is `worker_scripts`. A group with `selectable=false` is one the root token cannot grant. Groups for user tokens, such as `User Details Read`, are not in this list and fail as unknown names.
- The API refuses `Account API Tokens Write`, `Page Rules Read` and `Page Rules Write`, in `deny` grants too: no token Hush issues can use them. Cloudflare's account-token compatibility matrix also marks Intel Data Platform, Registrar, Super Bot Fight Mode and Zero Trust Client Platform as unsupported. Hush does not refuse their groups: tell the user such a token may not work. The matrix marks Turnstile too, but it works: `Turnstile Sites Read` and `Turnstile Sites Write` were checked against a real account.
- **Ask before emitting `Account Settings Write` or `SCIM Provisioning`**, and say why in a post-generation note. By Cloudflare's docs, either lets the workload add members to the account. Hush does not know of that access and never revokes it, so it outlives the token.
- **A deny takes the reads too.** Denying a Write group also takes away its reads, even when the Read group is allowed. To make one zone read-only and the others writable, allow `DNS Write` on the writable zones and `DNS Read` on the read-only one. Do not deny.
- `zones` -- zone IDs, 32 lowercase hex characters each, from the zone's **Overview** page. Not domain names.
- `scripts` -- **Worker tags, never names**: 32 lowercase hex characters, the field `tag` of `GET /accounts/<account_id>/workers/scripts`. Hush refuses a name, but not a mistyped tag: the token then has no access to the Worker. A tag survives a rename of the Worker; a Worker deleted and created again gets a new one. Grants on Workers take the `Individual Workers ...` groups, such as `Individual Workers Editor`, with which a token can deploy the Worker; the command above lists them under `com.cloudflare.edge.worker.script`. `Workers Scripts Write` is an account group. A token for one Worker cannot create a Worker: the first deploy needs `Workers Scripts Write` on an `account` grant.
- `buckets` -- R2 bucket names: 3 to 63 lowercase letters, digits and hyphens, with no hyphen at either end. They are not checked against the account: the root token cannot list buckets. A misspelled name gives keys that S3 refuses: `404 NoSuchBucket` on the misspelled name, `403 AccessDenied` on the real bucket. Confirm the exact names.
- `jurisdiction` -- the jurisdiction of the listed buckets. It goes into each bucket's resource in the token, and it sets the delivered `endpoint`: a bucket of another jurisdiction answers `403`. All `r2_buckets` grants of a privilege share one, `all_buckets` grants included, and leaving it out means `default`. `all_buckets` reaches every bucket of the account, but the `endpoint` still names one jurisdiction. A workload with buckets in two jurisdictions needs two policies, each with its own privilege, delivered under different env names.
- Quote zone IDs, Worker tags and bucket names in YAML, for the same reason as `account_id`.

### Client IP filter

`client_ip` is required when the privilege is created. Ask for the workload's egress CIDRs; use `all_ips: true` only when the user wants any address.

| `client_ip` | The token works from |
| --- | --- |
| `in: [A]` | A only |
| `in: [A]`, `not_in: [B]` | A, except B |
| `all_ips: true` | any address |
| `all_ips: true`, `not_in: [B]` | any address except B |

- Cloudflare sees the workload's public egress address, such as its NAT gateway's, never a pod or private address. A private range such as `10.0.0.0/8` gives a token that works from nowhere, and Hush does not refuse one.
- `in` or `all_ips: true`, never both. `not_in` is optional. Each list takes up to 50 CIDRs.
- A bare address (`10.0.0.1`), a `/0` and a CIDR with host bits set (`10.0.0.1/8`) are rejected. Write `10.0.0.1/32` for one address and `all_ips: true` for every address.
- An `in` CIDR that a `not_in` CIDR covers is rejected, as the token would work from no address in it.
- Cloudflare refuses some very wide ranges, such as `0.0.0.0/1`, when it creates the token, though Hush accepts them. For almost every address, write `all_ips: true` with `not_in`.
- The S3 keys keep the filter too.

### Changing a privilege

Changing `grants` or `client_ip` issues a new token to every policy that uses the privilege; `name` and `description` do not. Reordering the grants is a change; the order of the names inside a list is not, and neither is sending the same privilege again.

On Kubernetes the operator sends `grants` and `client_ip` whole, so a key removed inside them takes effect: a removed `not_in` clears the exclusions, and a removed `jurisdiction` is `default`. Deleting `client_ip` or `grants` from the manifest keeps the stored value with no error. To remove a filter, set `client_ip: {all_ips: true}`.

### Common group sets

No predefined privileges. Write one unless the user already has one, made in the Hush UI, the API or another repository, to reference by `remoteName` or ID. Policies that need the same grants can share one; a change to it then issues a new token to all of them. These group sets were checked against a real account. Offer them as presets. Copy the groups into `permission_groups` as written; the Task column only names the job. Then ask for the zones, buckets and `client_ip` the workload needs.

| Task | Permission groups | `resources.type` |
| --- | --- | --- |
| DNS Edit | DNS Write, Zone Read | `zones` |
| DNS Read | DNS Read, Zone Read | `zones` |
| Cache Purge | Cache Purge | `zones` |
| Analytics Read | Analytics Read, Zone Read | `zones` |
| Workers Deploy | Workers Scripts Write, Workers KV Storage Write, Workers Tail Read, Account Settings Read; Workers Routes Write | `account`; `zones` |
| Pages Deploy | Pages Write, Account Settings Read | `account` |
| Zone WAF Edit | Zone WAF Write, Zone Read | `zones` |
| Account WAF Edit | Account WAF Write | `account` |
| Zone IP Access Rules Edit | Firewall Services Write, Zone Read | `zones` |
| Account IP Access Rules Edit | Account Firewall Access Rules Write | `account` |
| Health Checks Edit | Health Checks Write, Zone Read | `zones` |
| Load Balancing Monitors Edit | Load Balancing: Monitors and Pools Write | `account` |
| R2 Object Read/Write | Workers R2 Storage Bucket Item Write | `r2_buckets` |
| R2 Object Read Only | Workers R2 Storage Bucket Item Read | `r2_buckets` |

- Workers Deploy takes two grants: the first four groups on `account`, and `Workers Routes Write` on `zones`. It is a zone group, so on the `account` grant it fails when the token is created.
- `Account WAF Write` also edits the WAF custom rules of every zone in the account. Writing the account's own rulesets needs an Enterprise plan.
- The account IP Access rules group does not reach a zone's rules, and the zone group does not reach the account's. Pick the level the user needs.
- Health checks and Load Balancing monitors need the matching Cloudflare plan or subscription. Without it, the token can list them, but Cloudflare refuses a create.
- The two R2 Object sets work only through R2's S3 API, not Cloudflare's REST API, and the default delivery has no S3 items: map `access_key_id`, `secret_access_key` and `endpoint` (see Workload setup). Listing or creating buckets takes `Workers R2 Storage Read` or `Workers R2 Storage Write` on an `account` grant.

## Required permissions on the auth principal

The `api_token` must be an **account API token** (dashboard: **Manage Account > Account API Tokens**), created as a custom token with:

- **Permissions**: `Account` | `Account API Tokens` | `Edit`. The API calls it `Account API Tokens Write`. It needs no other permission.
- **Account Resources**: the account.

Create it as a Super Administrator of the account. The root token has no rights of its own on any product, but with this one permission it can create tokens with every other permission group, so treat it like an admin key.

- A token limited to client IP addresses must allow the access manager's egress address.
- A token with an expiry must be replaced before then. Once it expires, new versions fail with an authentication error, and revocations fail: the tokens they would delete stay in Cloudflare until their own expiry.

## Cloudflare limits

- **Token quota.** An account holds at most 500 account API tokens. Each live policy version holds one, named `hush-am-cf-<policy id>-<version>`, and up to 3 while the access manager retries a failed attempt. Policies get a new version every 7 days, and a replaced version keeps its token until it is revoked: 4 hours after the next version, and on Kubernetes only once no pod of that version runs. When a policy is deleted, its current token is revoked within about 10 minutes, on Kubernetes once its pods stop; a replaced one still waits out its 4 hours. These tokens share the quota with the account's own, and must not be edited or deleted by hand: pods that use a deleted one lose access until they restart on a new version.
- **Tokens expire after 730 days.** A pod that stays on one version that long loses access. A token whose revocation failed lives until then: delete it by hand in Cloudflare, where its name holds the policy ID and the version.
- **Network egress.** The access manager must reach `api.cloudflare.com` on 443. Workloads reach `api.cloudflare.com` on 443, and for R2 the S3 endpoint on 443: `https://<account_id>.r2.cloudflarestorage.com`, or `https://<account_id>.<jurisdiction>.r2.cloudflarestorage.com` for `eu`, `fedramp` and `us`.
- **Errors are not retried.** A bad permission group, a group the root token cannot grant, a zone ID outside the account, or a rejected root token (`401`, or `403` with code `9109`: an unknown token, or one of another account) fails the policy until the credential or the privilege is fixed. Cloudflare's own errors show its code and message in the policy's status; on Kubernetes the policy CR shows them in `status.statusDetail`. A wrong `account_id` cannot be fixed in place once a policy uses the credential: the API refuses the change (409). Create a credential with the right values and point the policy to it. Rate limits (`429`), network errors and `5xx` are retried for up to 2 hours. After that the policy stays failed, and the weekly rotation skips it, until it is rotated (`POST /v1/access_policies/<id>/rotate`), its privilege or credential changes, or the access manager restarts.

## Connection-string template

None. The workload gets five generated items, all five even without an R2 grant: `api_token` (this version's token, for Cloudflare's REST API), `account_id` (the root token's account), `access_key_id` and `secret_access_key` (the same token as R2 S3 keys: its ID and the SHA-256 hex digest of its value), and `endpoint` (the S3 endpoint of the privilege's jurisdiction, or the default one). The root token is never delivered. The default delivery uses the names wrangler reads; the Cloudflare Terraform provider and cloudflare-go read `CLOUDFLARE_API_TOKEN` too:

| Env var | Field |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | `api_token` |
| `CLOUDFLARE_ACCOUNT_ID` | `account_id` |

The S3 items have no default. Map them when the workload uses R2.

## Workload setup

Raise these in the post-generation note; the delivery does none of them.

- **R2 names.** A pod that calls only R2 can take the S3 items as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_ENDPOINT_URL_S3`. Every AWS SDK reads the keys, but the SDKs for Go v1, Java 1.x and JavaScript v2 ignore `AWS_ENDPOINT_URL_S3`: a pod on one of them must set the endpoint in code. Ask whether the pod also calls AWS before emitting them: a delivered value replaces the pod's own. If it does, deliver under other names, such as `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `R2_ENDPOINT`, and have the app build its R2 client from them.
- **R2 region.** Hush does not deliver one. R2 takes `auto`, and `us-east-1` as an alias; it answers any other AWS region with `400 InvalidRegionName`. The AWS SDK for Go v2 reads `AWS_REGION`, then `AWS_DEFAULT_REGION`, and fails with neither: set `AWS_REGION=auto` in the pod spec, or the region in code. boto3 reads only `AWS_DEFAULT_REGION` and signs for `us-east-1` without one; a pod that sets it to another AWS region must give the R2 client `region_name="auto"`. A region set in code wins over the environment in both.
- **Retry the first calls.** A new token works on most of Cloudflare's API at once, but the cache purge endpoint answers `401` for up to about 20 seconds, and R2's S3 endpoint for a few seconds. The workload should retry a `401` at start for up to about 30 seconds, after a new policy or a rotation alike.
- **A filtered address looks like a bad token.** Outside `client_ip`, account endpoints answer `401`, code `10000`, "Authentication error", and zone endpoints `403`, code `9109`, while `tokens/verify` still answers `active`. Check the pod's egress address before suspecting the token.
- **A missing group can look like an empty list.** Listing Workers without a Workers group answers `200` with an empty list, not `403`.

## Terraform

`hush_cloudflare_access_credential` takes `account_id` and exactly one of `api_token` or `api_token_wo` + `api_token_wo_version`. Unlike the operator, the provider sends the token only when `api_token` or `api_token_wo_version` changes, so a `description` change issues no tokens. Moving from `api_token` to `api_token_wo` sends it too, and so does the first apply after `terraform import`. A change to `account_id` fails the plan unless the same change sets a new `api_token` or bumps `api_token_wo_version`.

`hush_cloudflare_access_privilege` takes `grants` blocks, each with one `resources` block, and one `client_ip` block. `permission_groups`, `zones`, `buckets`, `scripts`, `in` and `not_in` are sets. Every zone, bucket or Worker is `all_zones = true`, `all_buckets = true` or `all_scripts = true`, not a missing list.

```hcl
resource "hush_cloudflare_access_privilege" "dns" {
  name = "dns-edit-two-zones"

  grants {
    effect            = "allow"
    permission_groups = ["DNS Write", "Zone Read"]
    resources {
      type  = "zones"
      zones = ["023e105f4ecef8ad9ca31a8372d0c353", "9a7806061c88ada191ed06f989cc3dac"]
    }
  }

  client_ip {
    in = ["192.0.2.0/24"]
  }
}
```

- The plan checks the shape rules above: list or flag, the fields of each type, the sizes, an `allow`, one jurisdiction and the CIDRs, and the format of zone IDs, Worker tags and bucket names, so a Worker name fails the plan. The three refused permission groups fail at apply. Whether a group or a zone exists is checked only when the token is created, and a bucket never. A value unknown at plan skips these checks.
- Write each CIDR in the form Hush stores, or the plan refuses it: the network address, and IPv6 compressed and lowercase (`2001:db8::/32`). An IPv4-mapped IPv6 address is refused.
- Right after a create, a plan can report "Objects have changed outside of Terraform" for the lists the configuration leaves out: they read back empty, not null. Nothing changed and no change is planned; the next apply of the privilege clears it.
- The credential needs hush-am chart 0.34.2 or later: on an older chart the apply fails.
- Provider 1.44.0 removed `hush_cloudflare_r2_access_credential` and `hush_cloudflare_r2_access_privilege`, as the Hush API no longer serves that type. A configuration that still declares them fails the plan: move the workload to `cloudflare`, then remove the old resources from the configuration and with `terraform state rm`.

Both resources need provider 1.44.0 or later; on 1.43.0 or older the plan fails with an unsupported resource type.
