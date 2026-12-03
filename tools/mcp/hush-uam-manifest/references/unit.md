# unit

Unit (unit.co, banking-as-a-service) credentials and privileges. Dynamic credentials — provisions an ephemeral Unit **Org API token** per workload, for the same Unit user as the credential's own token, and deletes it when the credential rotates.

**Revocation is partial; say so whenever you emit a Unit policy.** Any Unit Org API token can create, list and delete the tokens of its user, with no scope needed, and Unit has no way to stop it. A workload can mint itself a token, valid up to a year, that Hush never revokes: Hush deletes only the tokens it minted. Scopes are enforced: a minted token can never hold a scope its parent lacks. A workload can also delete any token of the user, the credential's own included, which stops Hush minting until the token is replaced.

## Credential

```yaml
config:
  environment: live            # sandbox or live
secretRef:
  name: <k8s-secret>
  # canonical key: api_token
```

`secretRef` keys: `api_token` — an Org API token (it starts with `v2.public.`). A Customer Token is refused.

- `environment` — `sandbox` (`api.s.unit.sh`) or `live` (`api.unit.co`); the token must belong to it. Changing it needs a new `api_token` in the same change, and is refused while any access policy uses the credential: Hush could not revoke the old environment's tokens.
- Hush reads the token's Unit user from the token itself and shows it as `user_id`. Replacing the token with one of **another Unit user** is refused while the credential is in use, for the same reason; a new token of the same user is fine.

## Privilege

```yaml
config:
  scopes: [customers, accounts]   # Unit scope names
  source_ips: [203.0.113.7]       # IPv4 addresses the token works from ...
  # all_source_ips: true          # ... or any address; one of the two is required
  resources:                      # optional: only these accounts or cards
    - type: account               # account or card, each type once
      ids: ["10000"]              # Unit ids, digits only
```

- `scopes` — at least one, no duplicates; order does not matter. Unit's Org API token scopes: read `applications`, `customer-token`, `customers`, `accounts`, `cards`, `transactions`, `authorizations`, `statements`, `payments`, `counterparties`, `events`, `webhooks`, `authorization-requests`, `batch-releases`, `check-deposits`, `check-payments`, `received-payments`, `chargebacks`, `rewards`, `wire-drawdowns`; write: the same names with `-write` (no `authorizations-write` or `statements-write`), plus `customer-tags-write`, `payments-write-counterparty`, `payments-write-linked-account`, `payments-write-ach-debit`, `ach-payments-write`, `wire-payments-write`. `cards-sensitive` and `cards-sensitive-write` are refused: Unit allows them on Customer Tokens only.
- **Ask before emitting a scope that moves money or mints tokens**, and say why in a post-generation note: `payments-write*`, `ach-payments-write`, `wire-payments-write`, `wire-drawdowns-write`, `check-payments-write`, and `customer-token-write` (mints Customer Tokens, which Hush never revokes either).
- `source_ips` — single IPv4 addresses, at least one, no duplicates. Unit refuses ranges and IPv6. This is the strongest limit available: a token used from any other address gets 401. Prefer it whenever the workload's egress addresses are known.
- `all_source_ips: true` — any address. Exactly one of `source_ips` and `all_source_ips: true` is required: leaving both out is refused, so removing `source_ips` from a manifest never widens a token silently.
- `resources` — optional; restricts the token to some accounts or cards, Unit's own token restriction. One entry per type, `account` or `card`, each with at least one id (digits only, no duplicates). **Unit restricts each type on its own**: a `card` entry leaves every account open, and an `account` entry covers that account's cards, payments and transactions. Neither Unit nor Hush checks that the ids exist, so a wrong id yields a token that reaches nothing of that type. Left out, the token reaches every account and card. Removing `resources` from an existing manifest keeps the restriction; set `all_resources: true` to drop it.

No predefined privileges.

## Required permissions on the auth principal

The `api_token` must hold **every scope the privileges hand out**: Unit refuses a token with a scope its parent lacks (403 "Scope Not Allowed"), and the policy fails with a permission error. Use a dedicated Unit user for the credential's token where possible: every token Hush mints belongs to that user.

Hush reaches `api.unit.co` (or `api.s.unit.sh`) from the cluster. If the credential's own token has a `sourceIp` restriction, it must include the cluster's egress address.

## Unit limits

- Tokens expire after a year, Unit's limit; revoke ends them sooner. A revoked token gets 401 at once.
- Rate limit: 1,000 requests per minute per IP, per environment.

## Connection-string template

None. The default delivery exposes:

| Env var | Field |
| --- | --- |
| `UNIT_API_TOKEN` | `api_token` |
| `UNIT_API_URL` | `api_url` (`https://api.unit.co` or `https://api.s.unit.sh`) |

Unit's SDKs take both: the token and the API URL.

## Terraform

`hush_unit_access_credential` takes `environment` and `api_token` / `api_token_wo` + `api_token_wo_version`, and exports `user_id`; changing `environment` fails the plan unless the same change carries a new token (or bumps the version). `hush_unit_access_privilege` takes `scopes` and exactly one of `source_ips` or `all_source_ips = true` as top-level arguments, and optional `resources { type = "account", ids = [...] }` blocks, one per type; `scopes`, `source_ips` and `resources` are sets. In Terraform, removing the `resources` blocks drops the restriction. Both need a provider release after 1.43.0.
