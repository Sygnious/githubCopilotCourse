# Authentication — Clerk

## Rules

- **Clerk is the only auth provider.** Do not implement any other auth method (NextAuth, custom sessions, etc.).
- Use `@clerk/nextjs` for all auth imports.
- **Never trust URL params for ownership.** Always resolve the authenticated user server-side and scope DB queries to them.

## Protected Routes

- `/dashboard` is a protected route. Users who are not signed in must be redirected to sign in.
- All routes under `/dashboard/*` should inherit this protection.
- Enforce this in `proxy.ts` (the middleware equivalent) using Clerk's route protection helpers.
- Also call `auth()` at the top of every Server Component, Server Action, and Route Handler that touches user data — the proxy is not a substitute.

## Redirects

- If a signed-in user visits `/` (homepage), redirect them to `/dashboard`.
- If a signed-out user visits `/dashboard`, redirect them to sign in.

## Sign In / Sign Up

- Always use Clerk's **modal** mode for sign-in and sign-up flows.
- Do **not** use dedicated `/sign-in` or `/sign-up` route pages.
- Trigger modals via `<SignInButton mode="modal">` and `<SignUpButton mode="modal">` from `@clerk/nextjs`.

## Accessing the Current User

```ts
// Server Component / Server Action / Route Handler
import { auth, currentUser } from "@clerk/nextjs/server";

const { userId } = await auth(); // throws if not signed in when using auth().protect()
```

```ts
// Client Component
import { useAuth, useUser } from "@clerk/nextjs";
```
