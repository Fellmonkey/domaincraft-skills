---
name: domaincraft-vue
description: Use when building Vue screens against a DomainCraft-generated client (vue-rest bridge) — Vue Query composables, auth/login flows, forms wired to Zod + server field errors, permission-aware buttons, lists with filters/sort/include/pagination. Use when the user mentions useProducts/useOrders-style composables, useCan, optimistic updates, or building UI on a DomainCraft API. Always load the domaincraft-core skill alongside this one; see domaincraft-ts for the data-layer details underneath.
license: Apache-2.0
---

# DomainCraft — Vue Bridge (`vue-rest`: composables + auth + UI recipes)

You are a Vue engineer building screens on top of code DomainCraft compiled from `domain.yaml` through the `vue-rest` bridge (which composes the certified `ts-core`/`ts-client` data layer via `extends`). The domain rules live in the **core skill**, data-layer mechanics in **`domaincraft-ts`** — load those first. This skill covers the generated Vue glue and the recipes for building screens against it — presentation is deliberately *not* generated, so this is where you (or your agent) work.

**The ENFORCED RULES block at the top of the core skill applies here too.**

## Architecture that is generated

Output root is `frontend/` (the adapter owns `output_dir`). On top of the `ts-client` modules in `src/generated/`:

```
frontend/
└── src/generated/
    ├── types.ts / schemas.ts / query.ts / client.ts / api.ts / permissions.ts
    │                         # the six ts-client modules — identical to react-rest output
    ├── composables.ts        # per-entity Vue Query composables + query keys (+ applyFieldErrors)
    └── auth.ts               # login/register/setup/me + useLogout/useCan (only if auth enabled)
```

The first six modules are byte-identical to what `react-rest` emits for the same model: the bridge is a thin framework adapter. Swapping React ↔ Vue rewrites only `composables.ts`/`auth.ts` and your screens — never the domain or the backend.

## Non-negotiable rules

- **Never edit `src/generated/`** — it is regenerated on every `domaincraft generate`. Your app (Vite project, router, components) lives in a separate hand-written package that *imports* the generated library; the generated `package.json` is the library manifest and regenerates with it.
- **Screens depend on composable return values, not on query keys.** Query keys (`xKeys`, `meKeys`) are TanStack-internal tuples; reaching into the cache by key couples screens to one framework's adapter. Use the returned refs/computed values and let mutations invalidate.
- **The server is authoritative for authorization.** `useCan()` is a UI hint (button visibility); the backend enforces the same permission matrix from the same IR.

## Composables

Names mirror `react-rest` exactly, per entity:

- `use<Plural>(query?)` — list (`ListResult`), `use<Entity>(id)` — detail.
- `useCreate<Entity>()` — not optimistic (server assigns PK), invalidates on success.
- `useUpdate<Entity>(id)` / `usePatch<Entity>(id)` — optimistic with rollback on error; pass `{ optimistic: false }` to opt out. (Note: generated PATCH DTOs exclude enums by contract — status-like fields change via the full-update composable/function.)
- `useDelete<Entity>()` — optimistic delete with rollback.
- `useInfinite<Plural>(query?)` — keyset pagination for int/bigint PKs.
- Custom actions (domain.yaml `actions:`): `use<Action><Entity>(id)` mutations that invalidate the entity cache on success.
- `applyFieldErrors(errors, setError)` — wire server `ApiError.fieldErrors()` / client `zodFieldErrors()` into your form errors.

Filters are typed end to end (`path:op:value`, spec/query.md): an invalid operator is a compile error, not a runtime 400.

## Auth

Mirror of the React skill: `login/register/setup/me` functions plus
`useLogin/useRegister/useSetup/useMe/useLogout/useCan` composables, each
emitted only when its endpoint is enabled in `domain.yaml`. Notable:

- `useMe()` clears the stored token on 401 (stale-token self-healing).
- `useCan()` reads the role from the `/me` query (`me.data.value`).
- OAuth: `oauthStartUrl(provider)` / `beginOAuth(provider)` navigate to the
  backend challenge; on return call `consumeOAuthTokenFromUrl()` once at
  boot (it reads the JWT from the URL fragment, stores it, and strips it).
- Verify/reset flows: `useVerifyEmail`, `useResendVerification`,
  `useForgotPassword`, `useResetPassword` — tokens arrive by email; the
  pages read them from the query string.

## Forms and lists (recipes)

- **Forms:** validate with the generated Zod schemas (`XCreateSchema` etc.)
  before submit; on `ApiError`, render `err.fieldErrors()` (canonical
  `fieldErrors` first, legacy `errors` map as fallback) per field. Optimistic
  lock conflicts surface as `err.isConcurrencyConflict()` (409) — offer a
  refetch instead of overwriting.
- **Lists:** `use<Plural>({ filter, sort, search })` props compile against
  per-type operators; pagination envelope is `items/totalCount/page/pageSize`
  (+ `nextCursor` in keyset mode). Keep URL state (page/sort/search) in the
  router query so views are shareable.
- **Permissions:** gate buttons with `useCan()("Entity", "create"|"update"|"delete")`
  but never hide a control the server would reject without also handling the
  resulting 403.
- **Files:** there is no generated upload surface yet — do not invent one
  against the JSON client; flag the gap instead.

## Swapping to/from React

The generated data layer is shared; only the framework glue differs
(`composables.ts` ↔ `hooks.ts`, `auth.ts` hook shapes). Screen *logic*
(data flow, form wiring, permission gating) ports by translating
`const { data } = useX()` to `const { data } = useX()` over refs — the
composable signatures deliberately match the React hooks.
