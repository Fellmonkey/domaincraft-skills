---
name: domaincraft-core
description: Domain model — use when writing or editing domain.yaml, or generating/validating a DomainCraft project. Triggers: entities, fields, relations, enums, features, auth, permissions, actions, scope, renames, CLI validate/generate/prune/migrate.
license: Apache-2.0
---

# DomainCraft — Core (domain.yaml)

DomainCraft is a domain-driven compiler: one `domain.yaml` compiles through pluggable bridges into consistent code for every layer. Types, validation, query grammar, enum wire values, error contract and the permission matrix come from the same IR, so layers cannot drift apart. Run `domaincraft bridges` for the installed bridge list — this file points at the CLI instead of caching a list. Chains: `csharp-rest` = core → domain → efcore → rest; `ts-client` extends `ts-core` (6 modules together), `react-rest`/`vue-rest` extend `ts-client`; `go-rest` (core → domain → persistence → rest) exists alongside them. Screens are built by you or an agent against the generated client, following the frontend bridge skill.

## Workflow

1. Write `domain.yaml`.
2. `domaincraft validate` must print `✓ Schema valid`. Fix exactly the reported error, then re-run — one fix, one validate.
3. `domaincraft generate --domain domain.yaml --bridge <id>`.
4. Implement logic in `overwrite: false` custom files; build screens outside generated code (see the bridge skill for hook shapes and recipes).
5. Run the project's own artifact in place (e.g. the generated `docker compose up -d --build`, then its benchmark/test command there); missing binary ⇒ ask the user.

**Golden rule:** generated code stays untouched — value flows through the model in `domain.yaml` plus logic in custom files. Change the model and regenerate, or edit your custom files; a regeneration overwrites everything else.

## Responsibilities

1. **Write `domain.yaml`** — entities, relations, features, permissions.
2. **Attach logic to the ready CRUD** — hooks and implementations in custom (`overwrite: false`) files; exact shapes are bridge-specific.
3. **Build screens against the generated client** — bind any UI to the typed hooks/client; the client already provides validation, filters and permission checks.
4. **Renames** — declare the previous name so the tool renames custom files and migrates schema: entity key `old_name: <previous>` or field modifier `old_name:<previous>`.
5. **CLI:** `validate` · `generate --bridge <id>` · `bridges` · `--prune` (auto-clean orphans, CI) · `--migrate` (bridge-declared DB migrations) · `--admin` (also generate an admin panel into `<output>/admin/`).

## Reference — gotchas only

Authoritative keys, types and shapes: `references/domain.schema.json` — open it **only when unsure a key exists**; the list below covers the common cases and the traps validation actually hits.

- **Where keys live.** Only `project:` and `auth:` are nested blocks. `database`, `api_style`, `entities`, `enums`, top-level `actions` are siblings of `project:`, not inside it.
- **Fields are strings** — `<type> [modifiers]`, e.g. `string [required, max:255]`. Types: `string`, `text`, `int`, `bigint`, `float`, `decimal`, `boolean`, `date`, `datetime`, `uuid`, `json`, `jsonb`, `file`, `array(Type)`, `enum(Name)`, `relation(Target)`. Modifiers: `required`, `optional`, `unique`, `hidden`, `readonly`, `primary`, `email`, `url`, `ipv4`, `many`, `min:N`, `max:N`, `gte:N`, `gt:N`, `lte:N`, `lt:N`, `regex:"..."`, `default:...`, `old_name:<previous>`.
- **Relations are fields — there is no `relations:` block.** `relation(Target)` already creates the FK column and inverse side: `orderId: relation(Order) [required, on_delete:cascade]` (many-to-one), `tags: relation(Tag) [many]` (many-to-many), `profile: relation(Profile) [optional, unique]` (one-to-one). `on_delete`: `cascade`, `restrict`, `set_null`, `no_action`. Never add a separate scalar FK field for a relation, and never repeat a field name.
- **`hidden` vs `readonly`:** `hidden` stays client-settable in requests and disappears from responses. `readonly` is returned in responses and excluded from create/update/patch requests — server-owned. Pick `readonly` for computed/ledger values, `hidden` for values the client must never read.
- **Features** per entity: `audit`, `audit_log`, `soft_delete`, `optimistic_lock`, `event_sourced`, `cacheable` (auto-add `createdAt`, `updatedAt`, `createdBy`, `updatedBy`, `deletedAt`, `version`).
- **Auth:** `type` (`jwt`|`none`), `entity` (auto-detected: first entity with `email`+`password`), `roles`, `providers` (`google`, `github`), `endpoints` (`login`, `register`, `me`, `setup` on by default; `verify`, `reset`, `refresh` opt-in). Declare a `role` field on the auth entity; each bridge maps it to claims/policies. `register` creates the account with the **default role, never Admin**; `setup` bootstraps the first account only (Admin or first declared role — bridge-dependent) and refuses once any account exists.
- **Permissions** per entity: `read`/`create`/`update`/`delete` role lists; `*` = everyone, `"@Owner"` = record owner (**quote it** — bare `@Owner` fails YAML parsing). Roles other than `*`/`@Owner` left out of `auth.roles` produce a **warning**, not an error.
- **Actions:** entity `actions.<name>` = `{method, roles, input (field definitions), output (void or omitted = the entity), emits}` on `POST /api/<plural>/{id}/actions/<name>` (method overridable). Top-level `actions.<name>` = `{webhook: true, path}` — an anonymous raw-body receiver at `POST api/<path>`.
- **Scope** (per entity, membership-mediated read visibility): `scope: {via, tenant, key, user, active_field, active_value}`. A row is visible to a non-privileged caller when a `via` row links them in: `via.user` = caller, `via.key` = the row's `tenant` value, and (when declared) `via.active_field` = `active_value`.
- **`project.jobs[]`** — `{name, schedule}` (five-field cron) or `{name, on_event}` (event-handled job), exactly one trigger.
- **`project.email`** — `{provider: log|smtp, from}` outbound-mail declaration.
- **`project.events.outbox`** — `true` persists events in the same transaction (generated relay publishes them); off publishes post-commit only.
- `seed`, `indexes`, `cache` and the rest: see the schema pointer above.

### Rules validation enforces

- **Exactly one `[primary]` per entity, on every entity** — add `id: uuid [primary]`; omitting it anywhere fails the whole validation.
- **Enums in two places:** declare under top-level `enums:` and reference as `enum(Name)`. A bare enum name as a type is invalid. Unused enums are only a warning.
- **`min`/`max` are string length, not numeric bounds** — numbers use `gte`/`gt`/`lte`/`lt` (`price: decimal [required, gte:0]`).
- **`on_delete:set_null` requires `optional`** on the relation field.
- **No space after `:` inside a field definition string** — `default:5`, not `default: 5` (quoted: `default:"pending"`).

### Minimal model

```yaml
project:
  name: MyApp
database: postgresql          # top-level — sibling of project, not nested
api_style: rest               # top-level — sibling of project, not nested
entities:
  OrderItem:
    fields:
      id: uuid [primary]      # every entity needs exactly one [primary]
  Order:
    fields:
      id: uuid [primary]
      number: string [required, unique]
      total: decimal [required, gte:0]
      items: relation(OrderItem) [many]   # FK column is created for you
```

## Completion criteria

- `domaincraft validate` prints `✓ Schema valid`.
- `domaincraft generate` exits cleanly (0).
- The diff holds no hand edits in generated files — logic lives only in `overwrite: false` custom files or your own screens.
- Every rename is declared (`old_name` on the entity, `old_name:<previous>` on the field).
