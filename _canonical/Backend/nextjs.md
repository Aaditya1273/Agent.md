---
name: nextjs
category: Backend
description: Next.js as a backend — server/client boundaries, route handlers, caching semantics, Server Actions, and keeping secrets out of the bundle.
license: MIT
author: Agent.md maintainers
last-verified: 2026-11-30
reviewed-by: dkprajapat1
version: 2.0.0
---

# Purpose

Rules for the server side of a Next.js App Router application: route handlers,
server components as data loaders, Server Actions, caching, and the boundary that
decides what ends up in the browser bundle.

Rendering and component concerns are `Frontend/nextjs` and
`Frontend/server-components`.

---

# The server/client boundary is a security boundary

```ts
// lib/db.ts — poisoned so an accidental client import fails at build time
import "server-only";
export const db = new PrismaClient();
```

- `server-only` turns "this secret leaked into the browser bundle" from a
  production incident into a build error. Put it in every module that touches
  secrets, the database, or internal services.
- Anything referenced by a `"use client"` module — including transitively — ends
  up in the bundle. **Never** import a module holding secrets from a client
  component.
- Environment variables are server-only by default. Direct references to
  `NEXT_PUBLIC_*` variables are inlined into the client bundle at build time.
  Never prefix a secret or expose it through `next.config.js`'s `env` option.
- Data passed from a Server Component to a Client Component is **serialised into
  the RSC payload** and exposed to the browser. Passing a full user row can
  expose sensitive fields such as password hashes.
  Project explicit fields. → `Security/secret-management`

Validate environment variables at startup and fail the boot on a missing one,
rather than discovering it on one code path at 3am. → `Backend/error-handling`

---

# Route handlers

```ts
// app/api/orders/route.ts
export async function POST(req: Request) {
  const session = await auth();                        // never trust a header
  if (!session) return Response.json({ code: "unauthenticated" }, { status: 401 });

  const parsed = CreateOrder.safeParse(await req.json());
  if (!parsed.success) return Response.json(toFieldErrors(parsed.error), { status: 422 });

  const order = await createOrder(session.user, parsed.data);
  return Response.json(order, { status: 201, headers: { "Cache-Control": "no-store" } });
}
```

- Authenticate and authorize **inside every handler**. Proxy (`proxy.ts`) is a
  preliminary request filter — it is not the authorization layer.
- Validate every body, query and route parameter against a schema.
  → `Backend/validation`
- Await `cookies()`, `headers()`, `draftMode()` and route `params` before
  accessing their values. Page `searchParams` is also asynchronous.
  Synchronous access is no longer supported in Next.js 16.
- Set `Cache-Control: no-store` on any authenticated response. A cached
  authenticated response served to another user is a real and recurring bug class.
- Return proper status codes and one consistent error shape. → `API/rest`
- Use the Node.js runtime for database-backed routes. Only select the Edge
  runtime when all dependencies support it. Cache Components require the
  Node.js runtime.

---

# Caching: know which cache you are in
Next.js caches at several layers. Do not assume that `fetch` responses are
cached by default. Declare caching behaviour explicitly.

The following cache model applies when Cache Components are disabled.
When `cacheComponents: true` is enabled, use `"use cache"`, `cacheLife`
and `cacheTag` to explicitly cache eligible data and components.
Never place personalised data in a shared cache.

| Layer | Controls |
| --- | --- |
| `fetch` memoisation | Deduplication of identical GET requests within a React render pass |
| Data cache | `fetch(url, { cache, next: { revalidate, tags } })` |
| Full route cache | Static rendering of a route at build time |
| Router cache | Client-side, per navigation |

```ts
// Read path: cache public data with a tag
const res = await fetch(url, { next: { revalidate: 60, tags: ["orders"] } });

// Anything user-specific must never be cached
const userRes = await fetch(url, { cache: "no-store" });
```

Invalidate cached data after a successful mutation in a Server Action or
Route Handler, never during Server Component rendering.

```ts
revalidateTag("orders", "max"); // stale-while-revalidate
```


- **Any request whose response depends on the user must be `no-store`.** Caching a
  personalised response and serving it to another visitor is the highest-impact
  Next.js caching bug.
- Reading `cookies()` or `headers()` makes a route dynamic. That is correct — do
  not work around it to force static rendering of authenticated content.
- Use `revalidateTag(tag, "max")` for stale-while-revalidate behaviour.
  Use `updateTag(tag)` inside Server Actions when the user must immediately
  see their own writes. Use `revalidatePath` for path-specific invalidation.
  Do not use the deprecated single-argument `revalidateTag(tag)`.
- Verify with `next build` output which routes are static (`○`) and which are
  dynamic (`ƒ`). A route you expected to be dynamic rendering statically is a
  correctness bug, not a performance note.

---

# Server Actions are public endpoints

```ts
"use server";
export async function deleteOrder(orderId: string) {
  const session = await auth();                          // required
  if (!session) throw new Error("unauthenticated");

  const parsed = z.string().uuid().parse(orderId);       // required
  const deleted = await db.order.deleteMany({
    where: { id: parsed, tenantId: session.user.tenantId },   // scoped
  });
  if (deleted.count === 0) throw new Error("not found");
  revalidatePath("/orders");
}
```

A Server Action compiles to an HTTP endpoint that anyone can call with any
arguments. The fact that your UI only calls it from an admin page is not a
control.

**Every** action authenticates, authorizes, and validates its arguments — exactly
like a route handler. Scope the query by tenant rather than checking after the
fetch. → `Backend/authorization`

Actions are for mutations. Fetch data in server components.

---

# Deployment and runtime

- Serverless means **no shared process state**. In-memory caches, rate limiters
  and counters are per-instance and reset constantly. Use Redis.
  → `Database/redis`
- Database connections: one module-scope client, a pooled connection string, and
  a transaction-mode pooler. A client per invocation exhausts `max_connections`.
  → `Database/prisma`
- Long work does not belong in a request — serverless functions have hard
  execution limits. Enqueue it. → `Backend/background-jobs`
- Prefer `proxy.ts` over the deprecated `middleware.ts` convention.
  Proxy uses the Node.js runtime. Retain `middleware.ts` if the Edge
  runtime is required. Scope its `matcher` tightly to avoid
  unnecessary execution on static assets and keep it free of blocking I/O.
- Set security headers in `next.config.js` headers or Proxy, and use a
  nonce-based CSP rather than `unsafe-inline`. → `Security/headers`
- Turbopack is the default bundler for `next dev` and `next build` in
  Next.js 16. Use `--webpack` when Webpack-specific configuration is required.

---

# Anti-patterns

| Anti-pattern | Why it fails | Fix |
| --- | --- | --- |
| Secret module imported by a client component | Secret ships in the browser bundle | `server-only` |
| Secret in a `NEXT_PUBLIC_` variable | Inlined into client JavaScript | Server-side variable |
| Returning a full database row to a client component | Sensitive fields exposed through the RSC payload | Project explicit fields |
| Authorization only in `proxy.ts` | Preliminary request filtering is not authorization | Check in every handler and action |
| Server Action without auth or validation | It is a public endpoint | Authenticate, authorize, validate |
| Fetch-then-check ownership | One missed branch leaks data | Scope inside the query |
| Caching a personalised response | Served to another user | `no-store` for authenticated data |
| No revalidation after mutation | Users see stale data | `updateTag`, `revalidateTag(tag, "max")` or `revalidatePath` |
| Relying on default cache behaviour | Changes between versions | Explicit `cache` and `revalidate` |
| In-memory rate limiter | Per-instance, resets constantly | Shared store |
| New database client per request | Connection exhaustion | Module-scope client + pooler |
| Long-running work in a handler | Hits the execution limit | Background job |
| Broad Proxy `matcher` | Unnecessary execution on static assets | Scope tightly |
| `unsafe-inline` CSP | Defeats the point of a CSP | Nonce-based |
| Incompatible runtime | Database drivers or Cache Components may not work | Use the Node.js runtime when required |

---

# Checklist

- [ ] Server-only modules are marked with `server-only`
- [ ] No secret is exposed through `NEXT_PUBLIC_*` variables or the `next.config.js` `env` option
- [ ] Environment variables are validated at startup
- [ ] Data crossing to client components is explicitly projected
- [ ] Every route handler authenticates and authorizes independently of Proxy
- [ ] Asynchronous request APIs are awaited before accessing their values
- [ ] Every route handler validates its input against a schema
- [ ] Authenticated responses set `Cache-Control: no-store`
- [ ] Runtime selection is compatible with dependencies and Cache Components
- [ ] Cache behaviour is explicit; personalised data is never cached
- [ ] Mutations use the appropriate `updateTag`, `revalidateTag` or `revalidatePath` API
- [ ] No deprecated single-argument `revalidateTag` calls remain
- [ ] `next build` output has been checked for unexpectedly static routes
- [ ] Every Server Action authenticates, authorizes and validates its arguments
- [ ] Queries are scoped by tenant inside the `where` clause
- [ ] No in-memory state is relied on across invocations
- [ ] One module-scope database client behind a connection pooler
- [ ] Long-running work is queued, not run in a request
- [ ] Proxy or Edge middleware has a tight matcher and no blocking I/O
- [ ] Security headers and a nonce-based CSP are configured
