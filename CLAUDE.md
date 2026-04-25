# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start Next.js dev server on http://localhost:3000
- `npm run build` — production build (runs Next.js build; Prisma client is generated on `npm install` via `@prisma/client` postinstall)
- `npm run start` — serve the production build
- `npm run lint` — run `next lint` (ESLint with `next/core-web-vitals` + `import-helpers` ordering)
- `npx prisma generate` — regenerate Prisma client after editing `prisma/schema.prisma`
- `npx prisma db push` — sync schema to the MySQL database (no migrations folder is used; `relationMode = "prisma"`)

There is no test runner configured in this project.

## Required environment variables

- `DATABASE_URL` — MySQL connection string (Prisma)
- Clerk: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, plus `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL`
- UploadThing: `UPLOADTHING_SECRET`, `UPLOADTHING_APP_ID`
- LiveKit: `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `NEXT_PUBLIC_LIVEKIT_URL`
- `NEXT_PUBLIC_SITE_URL` — used by the Socket.IO client to connect back to the same Next.js host (must match the deploy URL; see `src/components/providers/socket-provider.tsx`)

## Architecture

This is a Discord clone built on **Next.js 14 App Router** with a small but important slice of **Pages Router** kept around specifically to host a long-lived Socket.IO server.

### The dual-router split (this is the most important thing to understand)

- **`src/app/`** — App Router. Hosts all UI routes and REST-style API routes (`src/app/api/.../route.ts`). Used for any request that benefits from RSC, Clerk's `auth()` helper, and standard CRUD against Prisma.
- **`src/pages/api/socket/`** — Pages Router, deliberately. Socket.IO is attached to the underlying Node HTTP server via `src/pages/api/socket/io.ts`, which monkey-patches the server with an `io` instance on first request (`res.socket.server.io = io`). Edge/RSC handlers cannot do this; only a Pages API route exposes the raw socket. The `messages` and `direct-messages` endpoints under `src/pages/api/socket/` write to the database via Prisma **and** broadcast `chat:<channelId>:messages` / `:update` / `:delete` events through that `io` instance.
- The client subscribes via `SocketProvider` (`src/components/providers/socket-provider.tsx`), which connects to `NEXT_PUBLIC_SITE_URL` at path `/api/socket/io`.
- **Implication**: when adding real-time features, the **mutation** (POST/PATCH/DELETE) must live under `src/pages/api/socket/...` so it has access to `res.socket.server.io.emit(...)`. App Router `route.ts` files cannot emit. `src/app/api/...` routes are reserved for non-realtime operations (server CRUD, channel management, member roles, LiveKit token issuance, UploadThing).

### Auth and profile bootstrapping

- Clerk wraps the app via `<ClerkProvider>` in `src/app/layout.tsx`, and `src/middleware.ts` runs `authMiddleware` on everything except `/api/uploadthing`.
- A Clerk user is **not** the same as a `Profile`. The first time an authenticated user hits `/` (`src/app/(setup)/page.tsx`), `src/lib/initial-profile.ts` creates the matching `Profile` row keyed by `userId`. All domain models (`Server`, `Member`, `Channel`, `Message`) reference `Profile`, never the Clerk user directly.
- Two helpers exist for fetching the current profile:
  - `currentProfile()` (`src/lib/current-profile.ts`) — for App Router (uses `auth()` from `@clerk/nextjs`)
  - `currentProfilePages(req)` (`src/lib/current-profile-pages.ts`) — for Pages Router socket handlers (uses `getAuth(req)`)
  Pick the right one based on which router the file lives in.

### Data model (`prisma/schema.prisma`)

`Profile 1—* Server`, `Server 1—* Member`, `Server 1—* Channel`. A `Member` joins a `Profile` to a `Server` with a `MemberRole` (`ADMIN | MODERATOR | GUEST`). Channels have a `ChannelType` (`TEXT | AUDIO | VIDEO`) — audio/video channels use LiveKit (`src/components/media-room.tsx`, `src/app/api/livekit/`). DMs use a `Conversation` between two `Member`s (note: `getOrCreateConversation` in `src/lib/conversation.ts` searches both `(a,b)` and `(b,a)` orderings before creating, since the unique constraint is directional).

Database is MySQL with `relationMode = "prisma"` — foreign keys are emulated by Prisma, so all relations have explicit `@@index` declarations and there is no migrations folder; use `prisma db push` to sync.

### Frontend conventions

- Path alias: `@/*` → `src/*`.
- UI is shadcn/ui (`components.json`, `baseColor: "stone"`, components in `src/components/ui/`). Use the shadcn CLI to add new primitives; `cn()` lives at `src/lib/utils.ts`.
- All modals are centrally controlled by Zustand (`src/hooks/use-modal-store.ts`) and rendered by `<ModalProvider />` (mounted once in `src/app/layout.tsx`). To add a new modal: create the component under `src/components/modals/`, register it in `modal-providers.tsx`, and add its key to the `ModalType` union in `use-modal-store.ts`. Open it from anywhere with `useModal().onOpen("yourKey", data)`.
- Chat data uses TanStack Query for paginated history (`use-chat-query.ts`) and Socket.IO for live updates (`use-chat-socket.ts`) — the socket hook mutates the React Query cache directly on `:messages` / `:update` / `:delete` events, so the two stay in sync without re-fetching.
- ESLint enforces import ordering via `eslint-plugin-import-helpers`: external modules → `@/`-aliased imports → relative, with a blank line between groups and alphabetized within. Lint will warn if violated.

### Route groups

`src/app/` uses Next.js route groups (parenthesized folders that don't appear in the URL): `(auth)` for Clerk sign-in/up, `(setup)` for first-run profile creation at `/`, `(main)/(routes)/servers/[serverId]/...` for the actual app, and `(invite)` for join-by-invite-code links.
