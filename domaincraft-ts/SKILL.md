---
name: domaincraft-ts
description: TypeScript data layer — use when working with the ts-core+ts-client generated client under src/generated/, or wiring any frontend to a DomainCraft API. Triggers: typed query DSL (filter/sort/search/include/pagination), tokens and refresh, OAuth callback, email verification, password reset, custom actions, file upload/download, create/update/patch payload exclusions, can() permissions, ApiError and Zod field errors.
license: Apache-2.0
---

# DomainCraft — TypeScript data layer (`ts-core` + `ts-client`)

Canonical data-layer skill for the composed `ts-client` bridge (`ts-client` extends `ts-core`). Always load `domaincraft-core` alongside this skill — the model, workflow and never-edit-generated rule live there; this file is the TS contract: modules, wire projections, query DSL, client/auth semantics, actions and files. Framework adapters (`react-rest`, `vue-rest`) add only hooks/composables on top — their skills point here for everything below.

## Architecture (6 modules, no barrel)

`ts-core` emits `types.ts`, `query.ts`, `permissions.ts`; `ts-client` extends it and adds `schemas.ts`, `client.ts`, `api.ts` — six modules under `src/generated/`, dependencies one-way. The composed data layer alone ships **no barrel**: import from `./generated/<module>` directly. Adapters add the barrel `src/index.ts` (see their skills).

## Contract, as it meets you in types

- **Read projections per entity, from one field surface:**
  - `XListItem` — list row; `[many]` relations are optional in the type. Runtime truth (spec/query.md): an **omitted `include` loads every `[many]` relation** server-side; the typed client serializes `include` only when non-empty, so it cannot send an empty `include=` to request none. Pass `include` to narrow the type, and to restrict what loads.
  - `XWith<I>` — list row with the `[many]` relations named in `I` required.
  - `XDetail`, alias `X` — get-by-id row, every `[many]` relation required.
  - To-one relations expose only their FK id; `hidden` and password fields are absent from responses (compile-time).
- **Payloads mirror server validation.** `XCreateSchema`/`XUpdateSchema`/`XPatchSchema` are generated from the same rules the API enforces (required, email, url, ipv4, min/max length, gte/gt/lte/lt, regex); inferred types are the payload shapes. `hidden` fields **enter** create/update requests (client-settable, response-absent); primary, `readonly`, feature and password fields stay out, and `[many]` relations stay out of create/update. `XPatchSchema` additionally excludes enums, arrays, json/jsonb and `[many]` — patch carries scalars and single FKs, plus `version` on optimistic-lock entities. `zodFieldErrors(zodError)` flattens to `Record<field, message>`, the same shape `ApiError.fieldErrors()` returns.
- **Enums are wire-value unions** (snake_case), with a const object mapping declared names to wire values. Filters and payloads use wire values.
- **Optimistic locking:** `version` rides update/patch payloads — echo it back; a stale version gets HTTP 409.

## Typed query DSL (`query.ts`) — invalid filters are compile errors

```ts
import { listOrders } from "./generated/api";

const page = await listOrders({
  filter: {
    totalAmount: { gte: 100, lt: 500 },   // numeric ops only on numbers…
    status: { in: ["pending", "shipped"] }, // …enums allow eq/ne/in only
    "user.firstName": { contains: "Ana" },  // one-hop relation path
    json:  { "shippingAddress.city": { eq: "Berlin" } }, // plain json column: TEXT ops only
    jsonb: { "metadata.score": { gte: 10 } },            // jsonb column: + gt/gte/lt/lte (numeric cast)
  },
  search: "widget",                 // free text over orderSearchableKeys fields
  sort: ["-totalAmount", "orderNumber"],
  include: ["items"],               // restricts loaded [many]; omitted ⇒ server loads all
  page: 2, pageSize: 20,           // offset mode (PAGINATION.maxPageSize caps it when exported)
  // cursor: 42,                    // keyset mode; on a uuid-PK entity the server ignores it and falls back to offset
});
```

- Per-entity surface is closed: `XFilter` keys, `XSortKey`, `XInclude` — anything else fails `tsc`. With no sortable fields, `XSortKey` is plain `string`.
- `<entity>SearchableKeys` is the literal export name (`orderSearchableKeys`) — the exact fields `search` hits; show them in your UI hint.
- `encodeFilter`/`buildQueryParams` serialize to the `path:op:value` grammar; you rarely call them directly.
- `PAGINATION` (`defaultPageSize`/`maxPageSize`) is exported only when `project.pagination` is declared — check before importing it.

## Client, routes, actions, files (`client.ts`, `api.ts`)

- **`api<T>(path, init)`** attaches the bearer token and JSON content type. Token storage is fixed: `localStorage` keys `domaincraft_token` and (with refresh enabled) `domaincraft_refresh_token`; there is no storage-injection API — the generated auth hooks manage `setToken`/`setRefreshToken` for you.
- **Refresh (when `auth.endpoints.refresh` is on):** `AuthResponse.refreshToken` rides login/refresh responses; `getRefreshToken()`/`setRefreshToken()` persist it. `api()` auto-refreshes **once** on a 401 (auth paths excluded): it exchanges the stored refresh token and replays the original request; a failed refresh surfaces the original 401.
- **Error taxonomy** — branch on intent via `ApiError`:
  - `isValidationError()` + `fieldErrors()` → 400 per-field messages (maps 1:1 onto `zodFieldErrors` output);
  - `isConflict()` — any 409; `isConcurrencyConflict()` — optimistic-lock (409 + `CONCURRENCY_CONFLICT`); unique-violation 409s are conflicts but not concurrency;
  - `isRateLimited()` — 429 already retried with backoff honoring `Retry-After` (`configureRetry`/`resetRetry` tune it); `retryAfterSeconds` survives on the final error.
- **Routes come from the model:** `ordersRoutes.list/get/create/update/patch/delete` — never hand-write `"api/orders"` strings. Entity actions add `action_<name>` keys (the declared action name verbatim).
- **Actions:** an entity action `ship` on `Order` generates `shipOrder(id, input)` in `api.ts`, `OrderShipRequestSchema`/`OrderShipRequest` in `schemas.ts`, and the `ordersRoutes.action_ship` route. Call the function; validate input through its schema first.
- **Files (emitted only when the model declares a `file` field):** `uploadFile(file)` resolves to `{key, fileName, size, contentType}` — put `.key` into the `file` field of your payload; `downloadFile(key)` resolves to a `Blob`. Framework adapters point here instead of shipping their own upload surface.
- **`configureApiBase(origin)`** points the client at the backend (dev proxy, env var).

## Permissions — canonical semantics

`can(roles, entity, op)` (`permissions.ts`) reads the matrix compiled from `domain.yaml`: `*` grants everyone, `@`-tokens return `true` as "you may be able to" — ownership is enforced per record server-side. Treat `can()` as a UI affordance only; **the server stays authoritative**. Roles come from `auth.roles`; the current user's role arrives from the `/me` profile (see the adapter skills for how their `useCan` derives it).

## Building on this layer

Zero UI by design — bind any view layer to the functions above:

- Call `listX`/`getX`/`createX`/action functions from your store/composable/component — no fetch, no URL strings, no manual JSON.
- Render enum selects from the const objects (wire values), not hard-coded labels.
- Submit forms through the Zod schema first, then map server errors with `err.fieldErrors()`.
- React/Vue screens: load `domaincraft-react` / `domaincraft-vue` for hooks/composables, auth wiring and cache semantics.

## Completion criteria

- Consuming code typechecks (`tsc --noEmit`) against the generated types — invalid filters/sorts/payloads fail compilation, and none remain.
- No hand-written fetch/URL strings for entity routes; screens call the generated functions.
- `src/generated/` holds no hand edits — model changes went through `domain.yaml` + regenerate (core rule).
