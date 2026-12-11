---
name: domaincraft-vue
description: Vue composables — use when building Vue screens on a DomainCraft-generated vue-rest client. Triggers: Vue Query composables and optimistic updates, auth flows (login/register/setup/me/logout), token refresh, OAuth sign-in and callback route, email verification, password reset, custom action mutations, file upload/download wiring, useCan permission gating, lists with filters/sort/include/pagination.
license: Apache-2.0
---

# DomainCraft — Vue (`vue-rest` extends `ts-client`; delta only)

Always load `domaincraft-ts` alongside this skill — the whole data-layer contract (types, query DSL, `can()`, client, actions, files) lives there canonically. This file adds only the Vue delta: generated composables, auth composables and screen recipes. Core workflow and enforced rules: `domaincraft-core` (one-line pointer).

## Generated layout

Output root `frontend/` (the adapter owns `output_dir`). On the six `ts-client` modules from `domaincraft-ts`:

```
frontend/
├─ src/generated/
│  ├─ …six ts-client modules (types/schemas/query/client/api/permissions)
│  ├─ composables.ts  # per-entity Vue Query composables + query keys (+ applyFieldErrors)
│  └─ auth.ts         # auth functions + composables (only when auth enabled; each
│                     #   function exists only if its endpoint is enabled)
├─ src/index.ts       # barrel: everything importable from "./index"
├─ package.json       # dependencies + typecheck script — read versions here
├─ tsconfig.json
└─ README.md
```

The six data-layer modules match the `react-rest` output for the same model; only `composables.ts`/`auth.ts` and your screens are Vue-shaped. App code imports from the barrel (or `./generated/<module>`); keep your own Vite/router setup in your app package.

## Setup (once)

```ts
import { VueQueryPlugin } from "@tanstack/vue-query";
import { configureApiBase } from "./index";

configureApiBase("http://localhost:9000"); // backend origin (dev/prod); same-origin behind a proxy

const app = createApp(App);
app.use(VueQueryPlugin); // Vue Query: install before mounting
app.mount("#app");
```

## Composables per entity (`composables.ts`)

Names and semantics mirror `react-rest`; every composable takes its query/mutation `options` as the **second argument**:

- `use<Plural>(query?, options?)` — list (`ListResult<XWith<I>>`); `use<Entity>(id, options?)` — detail, every `[many]` loaded.
- `useCreate<Entity>(options?)` — not optimistic (server assigns PK), invalidates on success.
- `useUpdate<Entity>(id, options?)` / `usePatch<Entity>(id, options?)` — optimistic with rollback; `{ optimistic: false }` opts out. Generated PATCH DTOs exclude enums by contract — status-like fields change via the full-update composable.
- `useDelete<Entity>(options?)` — optimistic delete with rollback.
- `useInfinite<Plural>(query?, options?)` — keyset pagination, emitted only for int/bigint-PK entities.
- `use<Action><Entity>(id, options?)` — custom-action mutation (domain.yaml `actions:`). Actions invalidate **only their own entity key, never parents** embedding it via `include`; CRUD mutations invalidate parents too.
- `applyFieldErrors(errors, setError)` — wire `ApiError.fieldErrors()` / `zodFieldErrors()` into your form errors.

Filters are typed end to end (`path:op:value`, spec/query.md): an invalid operator is a compile error, not a runtime 400. Query keys (`<entity>Keys`, `meKeys`) are exported for manual cache surgery; screens prefer composable return values and let mutations invalidate.

## Auth (`auth.ts`) — generated per enabled endpoint

| Surface | When | Notes |
|---|---|---|
| `login`/`useLogin`, `register`/`useRegister`, `setup`/`useSetup(options?)` | endpoint enabled | `useLogin` stores the JWT (and refresh token, below); `setup` is the one-shot first-admin bootstrap (409 once any account exists) |
| `me`/`useMe(options?)` | `me` enabled | current profile; a 401 clears the access token |
| `useLogout()` | auth enabled | drops the JWT and the whole query cache; with refresh enabled it drops the refresh token locally and revokes it server-side (fire-and-forget) |
| `refreshNow()`/`useRefresh(options?)` | `refresh` enabled | exchanges the stored refresh token for a rotated pair and invalidates `/me`; semantics in `domaincraft-ts` |
| `oauthStartUrl(provider)`/`beginOAuth(provider)`/`consumeOAuthTokenFromUrl()` | `auth.providers` declared | start at the backend challenge; consume the fragment token once at boot — implement the `/auth/callback` route that calls it |
| `useVerifyEmail`/`useResendVerification`, `useForgotPassword`/`useResetPassword` (+ plain functions) | `verify`/`reset` enabled | token pages read the token from the query string |
| `useCan()` | auth enabled | reads the role from `useMe()`; role field/me caveats and `can()` semantics live in `domaincraft-ts` |

## Forms, lists, files

- **Forms:** validate with the generated Zod schemas (`XCreateSchema` etc.) before submit; on `ApiError`, render `err.fieldErrors()` per field. Optimistic-lock conflicts surface as `err.isConcurrencyConflict()` (409) — offer a refetch instead of overwriting.
- **Lists:** `use<Plural>({ filter, sort, search, include })` compiles against per-type operators. The pagination envelope is `items/totalCount/page/pageSize`, plus `nextCursor` in keyset mode and optional `totalPages`/`hasNextPage`/`hasPreviousPage` in offset mode. Keep URL state (page/sort/search) in the router query so views are shareable.
- **Permissions:** gate buttons with `useCan()("Entity", "create"|"update"|"delete")`.
- **Files:** use `uploadFile`/`downloadFile` from `domaincraft-ts` (emitted when the model declares a `file` field); put the returned key into the field.

## Completion criteria

- The generated `typecheck` script (`tsc --noEmit`, see `package.json`) passes.
- No edits inside `src/generated/`; screens, forms and routes live in your own files.
