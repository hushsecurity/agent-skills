# cloudflare

Cloudflare credentials and privileges. Dynamic credentials: with the root token, the access manager creates a Cloudflare account API token per policy version, scoped by the privilege, and deletes it when the version is revoked. The token can reach any Cloudflare product: DNS, Workers, Pages, WAF, R2 and more. The same token also yields S3 keys for R2.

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
- `api_token` -- the root token. Hush creates and deletes the workloads' tokens with it; it never reaches a workload. It must hold no space, newline or control character, and a pasted token often ends in a newline. See the permissions below.

Every time the root token is sent, every policy on the credential gets a new token. **On Kubernetes the operator sends it with every update of the credential CR**, so any `spec` change, even to `description`, issues a new token to every policy that uses the credential. Each old token counts against the token quota below until it is revoked.

A new `account_id` needs the new account's root token in the same change, since a root token works only in its own account. On Kubernetes, change the Secret and `account_id` in the same commit. The API refuses to change the account (409) while any policy or dynamic credential uses the credential. To move to another account, create a credential for it.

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
    in: ["10.0.0.0/8"]                       # or all_ips: true
    not_in: ["10.0.0.1/32"]                  # optional
```

Each grant becomes one policy of the token. Cloudflare applies a `deny` first, then an `allow`, and denies everything else, so a `deny` only narrows an `allow`.

| `resources.type` | Fields | Permission group scope |
| --- | --- | --- |
| `account` | none | account |
| `zones` | `zones` (1 to 300 zone IDs) or `all_zones: true` | zone |
| `r2_buckets` | `buckets` (1 to 300) or `all_buckets: true`, and `jurisdiction` | R2 bucket |
| `worker_scripts` | `scripts` (1 to 800 Worker tags) or `all_scripts: true` | Worker script |

- **Every zone, bucket or Worker is the `all_*` flag.** A grant sets its list or its flag, never both and never neither. Never an empty list, never `null`. Offer the flag only when the user asks for every zone, bucket or Worker. A field of another type is rejected, even `false` or `[]`.
- `permission_groups` -- 1 to 50 names, exactly as Cloudflare's API spells them, case-sensitive: `DNS Write` where the dashboard says `DNS: Edit`. Each must apply to the grant's type: `DNS Write` on an `account` grant fails. Quote each name in YAML, as some hold a colon (`Load Balancing: Monitors and Pools Write`).
- **The API does not check the names.** An unknown name, a group of another scope, a group the root token cannot grant, or a zone ID outside the account fails the policy when its token is created. It stays in error until the privilege is fixed. Confirm the names with the user. This lists the groups the root token can grant, and the scope tells which `resources.type` takes each:

  ```shell
  curl -H "Authorization: Bearer <root token>" \
    "https://api.cloudflare.com/client/v4/accounts/<account_id>/tokens/permission_groups" |
    jq -r '.result[] | "\(.name) | \(.scopes | join(",")) | selectable=\(.is_selectable)"'
  ```

  `com.cloudflare.api.account` is `account`, `com.cloudflare.api.account.zone` is `zones`, `com.cloudflare.edge.r2.bucket` is `r2_buckets`, and `com.cloudflare.edge.worker.script` is `worker_scripts`. A group with `selectable=false` is one the root token cannot grant.
- The API refuses `Account API Tokens Write`, `Page Rules Read` and `Page Rules Write`: no token Hush issues can use them.
- **A deny takes the reads too.** Denying a Write group also takes away its reads, even when the Read group is allowed. To make one zone read-only and the others writable, allow `DNS Write` on the writable zones and `DNS Read` on the read-only one. Do not deny.
- `zones` -- zone IDs, 32 lowercase hex characters each, from the zone's **Overview** page. Not domain names.
- `scripts` -- **Worker tags, never names**: 32 lowercase hex characters, the field `tag` of `GET /accounts/<account_id>/workers/scripts`. Cloudflare takes a name, or a mistyped tag, with no error, and the token then has no access to the Worker. A Worker deleted and created again gets a new tag. A token for one Worker can deploy it but cannot create a Worker: the first deploy needs `Workers Scripts Write` on an `account` grant.
- `buckets` -- R2 bucket names. They are not checked against the account: the root token cannot list buckets. A misspelled name, or the wrong `jurisdiction`, gives keys that S3 refuses (`404 NoSuchBucket` or `403 AccessDenied`). Confirm the exact names.
- `jurisdiction` -- sets only the delivered `endpoint`, so all `r2_buckets` grants of a privilege share one. `all_buckets` covers every bucket, in every jurisdiction. A workload with buckets in two jurisdictions gets two policies, delivered under different env names.
- Quote zone IDs, Worker tags and bucket names in YAML, for the same reason as `account_id`.

### Client IP filter

`client_ip` is required. Ask for the workload's egress CIDRs; use `all_ips: true` only when the user wants any address.

| `client_ip` | The token works from |
| --- | --- |
| `in: [A]` | A only |
| `in: [A]`, `not_in: [B]` | A, except B |
| `all_ips: true` | any address |
| `all_ips: true`, `not_in: [B]` | any address except B |

- `in` or `all_ips: true`, never both. `not_in` is optional. Each list takes up to 50 CIDRs.
- A bare address (`10.0.0.1`), a `/0` and a CIDR with host bits set (`10.0.0.1/8`) are rejected. Write `10.0.0.1/32` for one address and `all_ips: true` for every address.
- An `in` CIDR that a `not_in` CIDR covers is rejected, as the token would work from no address in it.
- The S3 keys keep the filter too. A call from outside it answers `401`, code `10000`, the same as an unknown token.

### Changing a privilege

Changing `grants` or `client_ip` issues a new token to every policy that uses the privilege; `name` and `description` do not. Reordering the grants is a change; the order of the names inside a list is not.

On Kubernetes the operator sends `grants` and `client_ip` whole, so removing a list, `not_in` or `jurisdiction` takes effect. Deleting `client_ip` from the manifest keeps the stored filter: set `all_ips: true` instead.

### Common group sets

Hush creates no Cloudflare privileges, so there is none to reference by `remoteName` or ID: write a privilege for each policy. These group sets were checked against a real account. Offer them as presets. Copy the groups into `permission_groups` as written; the Task column only names the job. Then ask for the zones, buckets and `client_ip` the workload needs.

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

## Required permissions on the auth principal

The `api_token` must be an **account API token** (dashboard: **Manage Account > Account API Tokens**), created as a custom token with:

- **Permissions**: `Account` | `Account API Tokens` | `Edit`. The API calls it `Account API Tokens Write`. It needs no other permission.
- **Account Resources**: the account.

Create it as a Super Administrator of the account. With this one permission the token can create tokens with every other permission group, so treat it like an admin key.

- A token limited to client IP addresses must allow the access manager's egress address.
- A token with an expiry must be replaced before then. Once it expires, new versions and revocations fail with an authentication error.

## Cloudflare limits

- **Token quota.** An account holds at most 500 account API tokens. Each live policy version holds one, named `hush-am-cf-<policy id>-<version>`. An old version keeps its token until it is revoked: at least 4 hours after the next version, and only once no pod holds it. These tokens share the quota with the account's own, and must not be edited or deleted by hand: pods that use a deleted one lose access until they restart on a new version.
- **Network egress.** The access manager must reach `api.cloudflare.com` on 443. Workloads reach `api.cloudflare.com` on 443, and for R2 the S3 endpoint on 443: `https://<account_id>.r2.cloudflarestorage.com`, or `https://<account_id>.<jurisdiction>.r2.cloudflarestorage.com` for `eu`, `fedramp` and `us`.
- **Errors are not retried.** A bad permission group or zone ID, a group the root token cannot grant, or a rejected root token fails the policy, with Cloudflare's error code and message in its status. It stays failed until the credential or the privilege is fixed. Rate limits (`429`), network errors and `5xx` are retried.

## Connection-string template

None. The workload gets five generated items: `api_token` (this version's token, for Cloudflare's REST API), `account_id`, `access_key_id` and `secret_access_key` (the same token as R2 S3 keys), and `endpoint` (the S3 endpoint of the privilege's jurisdiction). The root token is never delivered. The default delivery uses the names wrangler, the Cloudflare Terraform provider and cloudflare-go read:

| Env var | Field |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | `api_token` |
| `CLOUDFLARE_ACCOUNT_ID` | `account_id` |

The S3 items have no default. Map them when the workload uses R2.

## Workload setup

Raise these in the post-generation note; the delivery does none of them.

- **R2 names.** A pod that calls only R2 can take the S3 items as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_ENDPOINT_URL_S3`, which every AWS SDK reads. Ask whether the pod also calls AWS before emitting them: a delivered value replaces the pod's own. If it does, deliver under other names, such as `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `R2_ENDPOINT`, and have the app build its R2 client from them.
- **R2 region.** Hush does not deliver one. R2 takes `auto`, and `us-east-1` as an alias; it answers any other AWS region with `400 InvalidRegionName`. The AWS SDK for Go v2 fails without a region: set `AWS_REGION=auto` in the pod spec, or the region in code. boto3 works without one, but a pod that sets `AWS_DEFAULT_REGION` to an AWS region must give the R2 client `region_name="auto"`.
- **Retry the first calls.** A new token works on most of Cloudflare's API at once, but the cache purge endpoint answers `401` for up to about 20 seconds, and R2's S3 endpoint for a few seconds. The workload should retry a `401` at start for up to about 30 seconds, after a new policy or a rotation alike.
- **A filtered address looks like a bad token.** Outside `client_ip` the answer is `401`, code `10000`, "Authentication error". Check the pod's egress address before suspecting the token.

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

- The plan checks the shape rules above: list or flag, the fields of each type, the sizes, an `allow`, one jurisdiction and the CIDRs. The three refused permission groups fail at apply. Permission group names and zone IDs are checked only when the token is created, and bucket names never.
- Write each CIDR in the form Hush stores, or the plan refuses it: the network address, and IPv6 compressed and lowercase (`2001:db8::/32`).
- Right after a create, a plan can report "Objects have changed outside of Terraform" for the lists the configuration leaves out: they read back empty, not null. Nothing changed and no change is planned.

Both resources need a provider release after 1.43.0; on 1.43.0 or older the plan fails with an unsupported resource type.
