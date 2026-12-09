# mongodb_atlas

MongoDB Atlas credentials and privileges. Dynamic credentials — provisions ephemeral DB users via the Atlas Admin API.

## Credential

```yaml
config:
  group_id: <atlas-project-id>
  db_name: <database-name>
  host: <cluster-hostname>
  # exactly one auth pair:
  client_id: <atlas-oauth-client-id>     # OAuth pair
  public_key: <atlas-public-key>         # API Key pair
secretRef:
  name: <k8s-secret>
  # canonical keys depend on auth pair:
  #   OAuth → client_secret
  #   API Key → private_key
```

`secretRef` keys: `client_secret` and/or `private_key` (whichever pair is in use).

### Auth method choice

- **OAuth** — requires `client_id` (config) + `client_secret` (secret).
- **API Key** — requires `public_key` (config) + `private_key` (secret).

Provide exactly one pair. Mixing the two is rejected.

## Privilege

```yaml
config:
  grants:
    - privileges: [FIND, INSERT]      # uppercase snake-case; or ["all"] (lowercase)
      resource_type: collection        # or "database"
      resource_names: [my_collection]  # forbidden when resource_type=database
      db: <database-name>              # optional; defaults to the credential's db_name
```

Use `all` (lowercase) to grant every action allowed for the resource type.

### Grants on other databases

A grant applies to its `db`, or to the credential's `db_name` when `db` is left out. Grants with different `db`s let one credential, privilege and policy reach several databases of the cluster, with different actions on each; there is no need for a credential per database. Atlas users always authenticate against `admin`, so unlike `mongodb` there is no `auth_source` rule.

```yaml
config:
  grants:
    - privileges: [FIND, LIST_SEARCH_INDEXES]
      resource_type: database
      db: app
    - privileges: [FIND]
      resource_type: collection
      resource_names: [events]
      db: analytics
```

- `db` must be a MongoDB database name: 1 to 64 characters, none of `/\. "$*<>:|?` or a space. Leave it out rather than writing `db: ""`.
- Needs a Hush release with grant databases: before it, the API rejects a grant with `db`. On Terraform, `db` needs provider 1.45.0 or later.
- Grants that share an action, like `FIND` in both grants above, need chart hush-am 0.38.0 or later, and the API does not check it. With an older access manager the policy's credentials fail to create: Atlas refuses a role that names an action twice.
- There is no `all_databases` here, unlike on `mongodb` grants, and the API rejects the field. Name each database in its own grant.

### Search indexes

`LIST_SEARCH_INDEXES` lets the user run `$listSearchIndexes` (`db.collection.getSearchIndexes()`). It takes effect only together with `FIND` on the same database or collection: `$listSearchIndexes` is an aggregation, and Atlas refuses it without `find`. Put both in the grant, or the policy delivers a user that cannot list the indexes. Like `db`, it needs a Hush release that accepts it.

### Built-in roles

Some privileges have no Atlas custom-role action, `indexStats` (`$indexStats`) among them; only Atlas built-in roles carry them. Grant those with `builtin_roles`, which are granted on the admin database:

```yaml
config:
  builtin_roles: [clusterMonitor]     # the only role the API accepts
  grants:                             # optional once builtin_roles is set
    - privileges: [FIND]
      resource_type: collection
```

- `clusterMonitor` is the only accepted value, and the narrowest role that carries `$indexStats`. It grants `$indexStats` and the cluster's monitoring commands. It cannot write, but it reads the `local` and `config` databases, the oplog included, and the profiler of every database. So it sees documents and queries from the whole cluster, not only from the credential's `db_name`.
- A privilege needs at least one grant or built-in role. `grants` may be empty or left out when `builtin_roles` is set and the privilege is created.
- Removing `builtin_roles` from an existing manifest does **not** revoke the role: the operator sends the manifest as a PATCH, which keeps a key left out. Write `builtin_roles: []`. Likewise, write `grants: []` to drop every grant. Terraform sends `[]` when the attribute is removed.
- Needs a `hush-am` release after chart 0.33.2, and the API does not check it. With an older access manager:
  - a privilege that also has `grants` mints users without the built-in roles and still reports the credential as ready, so `$indexStats` is refused as unauthorized;
  - a privilege with only `builtin_roles` fails to create its credentials: Atlas rejects the role with "Custom roles must have one or more user privilege actions or inherited roles".
- On Terraform, `builtin_roles` needs a provider release after 1.40.0.

Valid privileges for `resource_type: database`:

`ANALYZE_SHARD_KEY`, `BYPASS_DOCUMENT_VALIDATION`, `CHANGE_STREAM`, `CLEAR_JUMBO_FLAG`, `COLL_MOD`, `COLL_STATS`, `COMPACT`, `CONVERT_TO_CAPPED`, `CREATE_COLLECTION`, `CREATE_INDEX`, `DB_HASH`, `DB_STATS`, `DROP_COLLECTION`, `DROP_DATABASE`, `DROP_INDEX`, `ENABLE_PROFILER`, `FIND`, `INSERT`, `KILL_ANY_CURSOR`, `LIST_COLLECTIONS`, `LIST_INDEXES`, `LIST_SEARCH_INDEXES`, `MOVE_CHUNK`, `RE_INDEX`, `REFINE_COLLECTION_SHARD_KEY`, `REMOVE`, `RENAME_COLLECTION_SAME_DB`, `RESHARD_COLLECTION`, `SPLIT_CHUNK`, `UPDATE`, `VALIDATE`.

Valid privileges for `resource_type: collection`:

`ANALYZE_SHARD_KEY`, `BYPASS_DOCUMENT_VALIDATION`, `CHANGE_STREAM`, `CLEAR_JUMBO_FLAG`, `COLL_MOD`, `COLL_STATS`, `COMPACT`, `CONVERT_TO_CAPPED`, `CREATE_COLLECTION`, `CREATE_INDEX`, `DB_HASH`, `DROP_COLLECTION`, `DROP_INDEX`, `FIND`, `INSERT`, `KILL_ANY_CURSOR`, `LIST_INDEXES`, `LIST_SEARCH_INDEXES`, `MOVE_CHUNK`, `RE_INDEX`, `REFINE_COLLECTION_SHARD_KEY`, `REMOVE`, `RESHARD_COLLECTION`, `SPLIT_CHUNK`, `UPDATE`, `VALIDATE`.

## Required permissions on the auth principal

The Atlas key/OAuth principal must have organization-level permissions to manage database users in the target project — typically the **Organization Owner** role, or a custom role with database-user-management permissions.

## Connection-string template

```
mongodb+srv://${username}:${password}@${host}
```

Note: `${username}` and `${password}` are auto-generated by Hush — they're available in templates even though they're not user-supplied in the credential config.
