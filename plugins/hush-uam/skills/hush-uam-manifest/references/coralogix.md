# coralogix

Coralogix credentials and privileges. Dynamic credentials: with the root key, the access manager creates a Coralogix **team API key** per policy version, with the privilege's presets and permissions, and deletes it when the version is revoked. The privilege picks the kind of key: with the `SendData` preset alone it is a Send-Your-Data key, for OpenTelemetry collectors and log shippers; otherwise it is a team key with those grants, such as for queries and management. One credential is one Coralogix team: teams that are separate in Coralogix, such as production and staging, need one credential each, and the same privilege can serve all of them.

## Credential

```yaml
config:
  region: eu2                  # us1, us2, us3, eu1, eu2, ap1, ap2, ap3 or gov1
  team_id: "4011234"           # the team's Company ID; quote it
secretRef:
  name: <k8s-secret>
  # canonical key: api_key
```

`secretRef` keys: `api_key`.

- `region` -- one of the values below. The host name the user opens Coralogix at tells which:

  | `region` | `domain` | Team host name |
  | --- | --- | --- |
  | `us1` | `us1.coralogix.com` | `<team>.app.coralogix.us` |
  | `us2` | `us2.coralogix.com` | `<team>.app.cx498.coralogix.com` |
  | `us3` | `us3.coralogix.com` | `<team>.app.us3.coralogix.com` |
  | `eu1` | `eu1.coralogix.com` | `<team>.coralogix.com` |
  | `eu2` | `eu2.coralogix.com` | `<team>.app.eu2.coralogix.com` |
  | `ap1` | `ap1.coralogix.com` | `<team>.app.coralogix.in` |
  | `ap2` | `ap2.coralogix.com` | `<team>.app.coralogixsg.com` |
  | `ap3` | `ap3.coralogix.com` | `<team>.app.ap3.coralogix.com` |
  | `gov1` | `gov1.coralogixgov.us` | `<team>.app.gov1.coralogixgov.us` |

- `team_id` -- the team's **Company ID**, from **Settings > Send Your Data** in Coralogix: 1 to 18 digits, no leading zero. Not the team's name. Quote it in YAML, or it reads as a number.
- `api_key` -- the root key; see the permissions below. It never reaches a workload. It must hold no space, newline or control character, and a pasted key often ends in a newline.

Every time the root key is sent, every policy on the credential gets a new key. **On Kubernetes the operator sends it with every update of the credential CR**, so any `spec` change, even to `description`, issues a new key to every policy that uses the credential.

A root key works only in its own team and region, so a new `region` or `team_id` needs the new team's root key in the same change. On Kubernetes, change the Secret and the field in the same commit: the operator always sends the Secret, so the API accepts the old key with the new field. The policies attached after that then fail: for another team, with a configuration error that names both teams; for another region, with an authentication error (Coralogix answers `401`) that says to check the key and the region. The API refuses to change either (409) while any policy or dynamic credential uses the credential, or while a key issued from it awaits revocation. To move to another team, create a credential for it.

## Privilege

```yaml
config:
  presets: ["DataQuerying"]                       # Coralogix preset names ...
  # permissions: ["metrics.data-api#high:ReadData"] # ... and/or permission names
```

- `presets` and `permissions` -- lists of Coralogix names. At least one name in all is required, and an empty list counts as none. Each name is 1 to 255 characters, with no leading or trailing whitespace. Quote the names in YAML: permission names hold `#` and `:`.
- Coralogix reads names in any case, so a name listed twice in another case is refused. Order does not matter.
- The names are free text. They are in Coralogix's [permissions list](https://coralogix.com/docs/user-guides/aaa/access-control/permissions/permissions-list/), in upper case there; the list does not show the `SendData` preset. Neither Hush nor the plan checks them: Coralogix refuses an unknown name when the key is created, and the policy shows its message. A preset is a named set of permissions; prefer single permissions when the workload needs only a few.
- **`SendData` alone.** It makes a Send-Your-Data key, and Coralogix refuses it beside any other preset or permission: "Permissions should either be only send data or only management permissions". The refusal comes when the key is created, not when the privilege is saved, so never emit `SendData` with another name. A workload that both sends and queries needs two policies, one for each key, with different env names. Coralogix's docs say the same of the `SendRUMData` preset, for browser RUM: emit it alone too (not tested here).
- **Ask before emitting a grant that manages API keys**: the `APIKeys` preset, or a permission from it written alone (`team-api-keys:Manage`, `team-custom-api-keys:Manage`, `data-ingest-api-keys:Manage`, `personal-custom-api-keys:Manage`, `user-legacy-logs-query-api-keys:Manage` or `user-legacy-other-api-keys:Manage`). Say why in a post-generation note. The workload can then create keys that Hush does not know and never deletes, delete other keys of the team, Hush's included, and read the value of every key that is not hashed.
- A team key reads all the data of its kind in the team. Coralogix cannot limit it to some applications or subsystems: say so when the user asks for that.

### Changing a privilege

Changing `presets` or `permissions` issues a new key to every policy that uses the privilege; `name` and `description` do not. The same names in another order or case are no change.

On Kubernetes the operator sends `config` as written, and a list left out of the manifest **keeps its stored value**. To remove a list, set it to `[]`. Moving a privilege from `presets: ["SendData"]` to `permissions` therefore needs `presets: []` beside the new list: without it, the stored `SendData` stays, and the next key fails.

### Common privileges

No predefined privileges. Write one unless the user already has one, made in Coralogix's UI, the API or another repository, to reference by `remoteName` or ID. Policies that need the same grants can share one; a change to it then issues a new key to all of them. These were checked against a real team. Offer them as presets:

| Task | `presets` | `permissions` |
| --- | --- | --- |
| Send telemetry (collector, log shipper) | `SendData` | |
| Query metrics (PromQL) | | `metrics.data-api#high:ReadData` |
| Query metrics and logs | | `metrics.data-api#high:ReadData`, `logs.data-api#high:ReadData`, `logs.data-api#low:ReadData` |
| Query all of the team's data: metrics, logs, spans, CPU profiles, team and system datasets, legacy archive queries | `DataQuerying` | |

The two log permissions are from the `DataQuerying` preset's contents; they were not tried alone. Say what `DataQuerying` covers when you offer it.

## Required permissions on the auth principal

The `api_key` must be a **team** API key, not a personal one, with only the `APIKeys` preset. By default only the Platform Admin role can create it:

1. Turn on **Settings > API Key Security Settings**. Coralogix then shows the value of a new key only once. Without it, Coralogix keeps the value readable, and returns it to every key that can list the team's keys.
2. Under **Settings > Users and Teams > API Keys**, create a team key with the `APIKeys` preset.

The root key reads no data, but it can create keys with any grant: treat it like a team admin key. A new root key of the same team can be set at any time; wait until the credential and its policies are back to `ok` before deleting the old one in Coralogix.

## Coralogix limits

- **Network egress.** The access manager must reach `api.<domain>` on 443. Workloads reach `api.<domain>` on 443 for queries and management, and `ingress.<domain>` on 443 to send telemetry.
- **A deleted key works for about 7 to 8 minutes more**, for queries and for sending, while Hush already reports it as revoked.
- **Keys have no expiry.** The access manager deletes them with the credential's newest root key. Keep that key valid, and of the team `team_id` names, while any key issued from the credential awaits revocation. A revocation that failed for good leaves the key alive: delete it by hand in Coralogix.
- **The keys are team-wide.** Each version's key shows under **API Keys** as `_hush_<policy id without dashes>_<version>_<creation time>`, beside the team's own keys. They must not be edited or deleted by hand: pods that use a deleted one lose access until they restart on a new version.
- **Errors are not retried.** An unknown name, `SendData` beside another grant, a root key of another team, or a rejected root key (`401`, or `403` when it lacks `APIKeys`) fails the policy until the credential or the privilege is fixed. On Kubernetes the policy CR shows Coralogix's message in `status.statusDetail`, with `uamStatus: warning` while an older key still works. A wrong `region` or `team_id` cannot be fixed in place once a policy uses the credential: the API refuses the change (409). Create a credential with the right values and point the policy to it. Rate limits (`429`), network errors and `5xx` are retried.

## Connection-string template

None. The workload gets three generated items: `api_key` (this version's key, not the root key), `region` (such as `eu2`) and `domain` (such as `eu2.coralogix.com`). The default delivery uses the names Coralogix's Terraform provider reads:

| Env var | Field |
| --- | --- |
| `CORALOGIX_API_KEY` | `api_key` |
| `CORALOGIX_DOMAIN` | `domain` |

`region` has no default. A URL is not an item: build it with a template on the domain, such as `https://api.${domain}/metrics/api/v1`.

## Workload setup

Raise these in the post-generation note; the delivery does none of them.

- **OpenTelemetry collectors.** Coralogix's `otel-integration` Helm chart reads the key from `CORALOGIX_PRIVATE_KEY`, not the default name: map `api_key` to it, with a `SendData` privilege. The chart takes the domain from its `global.domain` value: set it to the credential's `domain`, such as `us1.coralogix.com`. Its pods take `CORALOGIX_PRIVATE_KEY` from the key `PRIVATE_KEY` of a Secret named `coralogix-keys`, and Kubernetes does not start a pod whose Secret or key is missing: keep the Secret, with that key and a placeholder value. Hush sets the env var when the process starts, over the Secret's value. Admission and injection fail open by default: a collector that Hush did not inject starts with the placeholder, and Coralogix refuses everything it sends, so its telemetry is lost. To keep such a pod from starting, set the hush-am chart's `admissionController.failurePolicy: Fail` and `admissionController.injectorFailureStrategy: abort`.
- **Restart long-running pods.** A workload reads its key when it starts. A collector that runs for weeks keeps its first key, and Hush keeps that key alive for it. Restart the collectors from time to time, so that they take the new key and the old one is deleted.
- **A bad key looks different on each API.** The management API answers an unknown or deleted key with `401` and no message, and a key of another region the same way: check the region before suspecting the key. The metrics API answers with a `302` redirect, so a client that follows redirects reports another error. A `403` means the key is good but lacks the permission.
- A new key works at once, for queries and for sending. No retry is needed at start.

## Terraform

`hush_coralogix_access_credential` takes `region`, `team_id` and exactly one of `api_key` or `api_key_wo` + `api_key_wo_version`. Unlike the operator, the provider sends the key only when `api_key` or `api_key_wo_version` changes, so a `description` change issues no keys. Moving from `api_key` to `api_key_wo` sends it too, and so does the first apply after `terraform import`. A change to `region` or `team_id` fails the plan unless the same change sets a new `api_key` or bumps `api_key_wo_version`. When the API refuses the change (409), the state keeps the old values, so the same configuration applies once nothing uses the credential.

`hush_coralogix_access_privilege` takes `presets` and `permissions`, both sets. The plan refuses a privilege with no name and a name listed twice in another case. Removing `presets` or `permissions` from the configuration clears it in Hush, unlike a manifest.

```hcl
resource "hush_coralogix_access_privilege" "send_data" {
  name    = "coralogix-send-data"
  presets = ["SendData"]
}

resource "hush_access_policy" "collectors" {
  # ...
  access_credential_id = hush_coralogix_access_credential.team.id
  access_privilege_ids = [hush_coralogix_access_privilege.send_data.id]

  env_delivery_config {
    name = "CORALOGIX_PRIVATE_KEY"
    key  = "api_key"
  }
}
```

- In HCL, escape the template's `${domain}` as `$${domain}`.
- Right after a create, a plan can report "Objects have changed outside of Terraform" for the list the configuration leaves out: it reads back empty, not null. Nothing changed and no change is planned.

Both resources need a provider release after 1.48.0; on 1.48.0 or older the plan fails with an unsupported resource type.
