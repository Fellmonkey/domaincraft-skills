---
name: domaincraft-react
description: React screens — use when building React UI on a DomainCraft-generated react-rest client. Triggers: TanStack Query hooks and optimistic updates, auth flows (login/register/setup/me/logout), token refresh, OAuth sign-in and callback route, email verification, password reset, custom action mutations, file upload/download wiring, useCan permission gating, lists with filters/sort/include/pagination.
license: Apache-2.0
---

# DomainCraft — React (`react-rest` extends `ts-client`; delta only)

Always load `domaincraft-ts` alongside this skill — the whole data-layer contract (types, query DSL, `can()`, client, actions, files) lives there canonically. This file adds only the React delta: generated hooks, auth hooks and screen recipes. Core workflow and enforced rules: `domaincraft-core` (one-line pointer; nothing here restates them).

## Generated layout

Output root `frontend/` (the adapter owns `output_dir`). On the six `ts-client` modules from `domaincraft-ts`:

```
frontend/
├─ src/generated/
│  ├─ …six ts-client modules (types/schemas/query/client/api/permissions)
│  ├─ hooks.ts        # per-entity TanStack Query hooks + query keys (+ applyFieldErrors)
│  └─ auth.ts         # auth functions + hooks (auth + endpoint enabled only)
├─ src/index.ts       # barrel: everything importable from "./index"
├─ package.json       # dependencies + typecheck script — read versions here
├─ tsconfig.json
└─ README.md
```

App code lives next to the generated tree (`src/App.tsx`, `src/pages/…`) and imports from `../index`. The scaffold above regenerates with the client; keep your own dependencies and config in your app files.

## Setup (once)

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { configureApiBase } from "./index";
const queryClient = new QueryClient();
configureApiBase("http://localhost:9000"); // backend origin (dev/prod); empty = same-origin
<QueryClientProvider client={queryClient}><App /></QueryClientProvider>
```

## Hooks per entity (`hooks.ts`)

| Hook | Semantics |
|---|---|
| `useProducts(query?, options?)` | paginated list → `ListResult<ProductWith<I>>`; `include` narrows `[many]` fields to required |
| `useProduct(id, options?)` | detail row — every `[many]` relation loaded |
| `useCreateProduct(options?)` | NOT optimistic (server assigns the id); invalidates on success |
| `useUpdateProduct(id, options?)` / `usePatchProduct(id, options?)` | **optimistic** + rollback on error; pass `{ optimistic: false }` to opt out |
| `useDeleteProduct(options?)` | optimistic removal with rollback |
| `useInfiniteProducts(query?, options?)` | keyset infinite scroll — emitted only for int/bigint-PK entities |
| `use<Ship>Product(id, options?)` | custom-action mutation (`use<Action><Entity>`) |

CRUD mutations invalidate the entity cache **and parents embedding it via `include`** (mutate an OrderItem and cached `["orders"]` lists refresh). **Actions invalidate only their own entity key — never parents**; refetch or invalidate parents yourself when an action changes embedded rows.

Every entity exports `<entity>Keys = { all, list(query), detail(id) }` (plus `meKeys` for `/me`) for manual cache surgery. Screens prefer hook return values; the keys are there when you need the cache directly.

## Auth (`auth.ts`) — generated per enabled endpoint

| Surface | When | Notes |
|---|---|---|
| `login` / `useLogin` | `login` enabled | stores the JWT (and refresh token, below) on success |
| `register` / `useRegister` | `register` enabled | creates the account with the default role |
| `setup` / `useSetup` | `setup` enabled | one-shot first-admin bootstrap; 409 once any account exists |
| `me` / `useMe(options?)` | `me` enabled | current profile; a 401 clears the access token |
| `useLogout()` | auth enabled | drops the JWT and the whole query cache; with refresh enabled it drops the refresh token locally and revokes it server-side (fire-and-forget) |
| `refreshNow()` / `useRefresh(options?)` | `refresh` enabled | exchanges the stored refresh token for a rotated pair, stores both, invalidates `/me`; semantics in `domaincraft-ts` |
| `oauthStartUrl(provider)` / `beginOAuth(provider)` / `consumeOAuthTokenFromUrl()` | `auth.providers` declared | start sign-in at the backend challenge; on return, consume the token from the URL fragment **once** at boot (it stores the JWT and strips the fragment) — implement the `/auth/callback` route that calls it |
| `verifyEmail`/`useVerifyEmail`, `resendVerification`/`useResendVerification` | `verify` enabled | token pages read the token from the query string |
| `forgotPassword`/`useForgotPassword`, `resetPassword`/`useResetPassword` | `reset` enabled | request a reset mail / redeem a token (also marks email confirmed) |
| `useCan()` | auth enabled | `(entity, op) => boolean` from the `/me` role; semantics in `domaincraft-ts` |

`useCan` reads a role only when `me` is enabled **and** the auth entity declares a `role` field; otherwise it evaluates `can([])`, so role-gated ops stay false (public `*` and `@Owner` ops still light up). Disabled endpoints have no function — check the model instead of assuming.

Files: use `uploadFile`/`downloadFile` from `domaincraft-ts` (emitted when the model declares a `file` field); put the returned key into the field.

## Screen recipes

Bind any component library (shadcn/ui, MUI, plain JSX) to the hooks. Raw `fetch`, hand-written URLs and duplicated validation stay out of screens — the generated layer covers them (see `domaincraft-ts`).

**List**
```tsx
const [page, setPage] = useState(1);
const [sort, setSort] = useState<OrderSortKey>(["-totalAmount"]);
const orders = useOrders({ page, sort, search: q, filter: { status: { in: sel } }, include: ["items"] });
// header click → setSort(["totalAmount"]) (OrderSortKey — typos fail tsc); search hint: orderSearchableKeys; page size: PAGINATION when declared
```

**Detail** — `useProduct(id)`; `[many]` arrays are guaranteed present here.

**Create form**
```tsx
const parsed = ProductCreateSchema.safeParse(form);
if (!parsed.success) return applyFieldErrors(zodFieldErrors(parsed.error), setError);
const create = useCreateProduct();
await create.mutateAsync(parsed.data /* types match the schema by construction */);
```

**Edit form** — same, seeded from the detail row; echo `version` in the payload. On `err.isConcurrencyConflict()` show "record changed elsewhere — reload?" instead of retrying blindly.

**Server field errors** funnel through one shape: `onError: (err) => { if (err instanceof ApiError && err.isValidationError()) applyFieldErrors(err.fieldErrors(), setError); }` — same keys as `zodFieldErrors`.

**Enum select** — options from `Object.entries(ProductStatus)` (wire values), labels humanized; hard-coded `"draft"` strings stay out.

**Delete** — confirm dialog → `delete.mutateAsync(id)`; the row disappears optimistically and returns on failure.

**Permission-aware actions** — `const can = useCan(); {can("Product", "create") && <NewButton/>}`. `@Owner` ops light up optimistically; the server decides per record.

**Infinite feed** — `useInfiniteCounters()` + `nextCursor` from the last page (int/bigint-PK entities only).

## React-local rules

1. Import only from `../index` (the barrel) plus your own files; generated paths stay read-only.
2. Fix compile errors in your screens after a regenerate — that drift signal is the contract working.
3. Your dependencies live in your app; the generated `package.json` (versions, `typecheck` script) is the reference, and a regenerate resets it.

## Completion criteria

- The generated `typecheck` script (`tsc --noEmit`, see `package.json`) passes.
- No edits inside `src/generated/`; screens, forms and routes live in your own files.
