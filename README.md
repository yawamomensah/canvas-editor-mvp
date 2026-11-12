# Canva Clone

A full-stack graphic design app for creating and editing designs in the browser. The editor uses Fabric.js for canvas objects and interactions, while projects are saved as JSON through a typed Hono API to Neon Postgres.

## Architecture at a glance

```mermaid
flowchart LR
    User[User] --> Browser[Next.js App Router<br/>dashboard and editor]
    Browser --> Auth[Auth.js<br/>sessions and identity]
    Browser --> Query[TanStack Query<br/>queries and mutations]
    Browser --> Editor[Fabric.js editor<br/>canvas, tools, history]
    Editor -->|Serialized design JSON| Query

    Query -->|Typed Hono client| API[Hono API<br/>validation and authorization]
    API --> Auth
    API --> Data[Drizzle ORM]
    Data --> DB[(Neon Postgres)]

    API --> Unsplash[Unsplash<br/>stock images]
    API --> Uploadthing[Uploadthing<br/>asset uploads]
    API --> Stripe[Stripe<br/>subscriptions]
    API -. AI image route scaffold .-> Replicate[Replicate integration]
```

The app separates the interactive editor, API, and persistent data while keeping them in one Next.js project. The editor owns the live canvas state; feature hooks call the Hono API through a typed client; API handlers validate requests, check authentication, and access Postgres through Drizzle.

## How the editor and save flow work

```mermaid
sequenceDiagram
    actor User
    participant Page as Editor route
    participant Query as TanStack Query
    participant API as Hono API
    participant DB as Neon / Drizzle
    participant Canvas as Fabric.js editor

    User->>Page: Open /editor/{projectId}
    Page->>Query: Load project
    Query->>API: GET /api/projects/{id}
    API->>API: Verify session and project ownership
    API->>DB: Read project
    DB-->>API: Project JSON and dimensions
    API-->>Query: Project data
    Query-->>Canvas: Initialize editor with saved state

    User->>Canvas: Edit text, shapes, images, or layout
    Canvas->>Canvas: Update canvas and local undo/redo history
    Canvas->>Query: Save serialized JSON and dimensions
    Query->>API: PATCH /api/projects/{id}
    API->>API: Validate input and verify ownership
    API->>DB: Update project and updatedAt
    DB-->>API: Updated project
    API-->>Query: Success
```

The editor’s `useEditor` hook coordinates the Fabric.js canvas, selection, tools, keyboard shortcuts, clipboard, resizing, loading, and history. Canvas history is maintained in the browser for undo/redo. Project persistence stores the serialized Fabric.js document (`json`) along with its name and dimensions.

## Design and data model

A project belongs to a user. Its canvas document is stored as serialized JSON, with width, height, and an optional thumbnail URL alongside it. Templates are projects marked with `isTemplate`; project records can also carry an `isPro` flag.

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    USER ||--o{ ACCOUNT : links
    USER ||--o{ SESSION : has
    USER ||--o{ AUTHENTICATOR : registers
    USER ||--o{ SUBSCRIPTION : has

    USER {
        text id PK
        text name
        text email
        text password
    }
    PROJECT {
        text id PK
        text userId FK
        text name
        text json
        integer width
        integer height
        text thumbnailUrl
        boolean isTemplate
        boolean isPro
        timestamp createdAt
        timestamp updatedAt
    }
    SUBSCRIPTION {
        text id PK
        text userId FK
        text subscriptionId
        text customerId
        text priceId
        text status
        timestamp currentPeriodEnd
    }
```

Auth.js account, session, verification-token, and authenticator tables support authentication. Drizzle schema definitions are in `image-ai/src/db/schema.ts`; the Neon connection is configured in `image-ai/src/db/drizzle.ts`.

## Project API and access boundaries

The Hono app is mounted under `/api` and exposes route modules for projects, images, AI, subscriptions, and users. Auth configuration is applied at the API boundary. Project handlers use Zod validation and, for user-specific project operations, filter by both project ID and the authenticated user ID.

The browser uses Hono’s typed client (`src/lib/hono.ts`). Project feature hooks wrap requests with TanStack Query and invalidate relevant project queries after mutations.

| Area | Route group | Purpose |
| --- | --- | --- |
| Projects | `/api/projects` | Create, retrieve, update, delete, duplicate, list projects, and list templates |
| Images | `/api/images` | Retrieve stock images from Unsplash |
| Subscriptions | `/api/subscriptions` | Start checkout, retrieve subscription status, open the billing portal, and process Stripe webhooks |
| AI | `/api/ai` | Image generation endpoint scaffold |

> AI integration status: the AI route currently defines a prompt-validated `POST /generate-image` handler, but the inspected handler does not yet invoke the Replicate client or return a generated image.

## Main capabilities

- Create and manage design projects and templates.
- Edit a Fabric.js canvas with text, shapes, images, drawing, and object styling.
- Resize and zoom the workspace; arrange objects and adjust colors, strokes, opacity, and filters.
- Undo and redo editor changes, and use keyboard shortcuts and clipboard operations.
- Export canvas designs and JSON from the editor.
- Search or browse stock images through Unsplash.
- Upload assets through Uploadthing.
- Manage subscriptions and billing through Stripe.
- Sign in with credentials, GitHub, or Google through Auth.js.

## Repository map

```text
.
├── README.md
└── image-ai/                         Next.js application and package root
    ├── package.json                  Scripts and dependencies
    ├── drizzle.config.ts             Drizzle Kit configuration
    └── src/
        ├── app/                      App Router pages and API entry points
        │   ├── (auth)/               Authentication pages
        │   ├── (dashboard)/          Project dashboard and templates
        │   ├── api/[[...route]]/      Hono API entry point and route modules
        │   └── editor/[projectId]/    Project editor route
        ├── auth.config.ts            Auth.js providers, adapter, and callbacks
        ├── db/
        │   ├── drizzle.ts            Neon database client
        │   └── schema.ts             Auth, project, and subscription tables
        ├── features/
        │   ├── auth/                 Authentication UI and feature logic
        │   ├── editor/               Fabric.js editor, tools, and hooks
        │   ├── images/               Image queries and UI
        │   ├── projects/             Project queries, mutations, and UI
        │   └── subscriptions/        Subscription state and billing UI
        ├── components/               Shared components and UI primitives
        ├── hooks/                    Shared React hooks
        └── lib/                      API client and integration clients
```

## Technology

- Web framework: Next.js 14, React 18, TypeScript
- Canvas editor: Fabric.js
- API: Hono, with Zod request validation and a typed Hono client
- Client data and state: TanStack Query and Zustand
- Database: Neon Postgres, Drizzle ORM, Drizzle Kit
- Authentication: Auth.js / NextAuth with the Drizzle adapter
- Integrations: Stripe, Unsplash, Uploadthing, and Replicate
- UI: Tailwind CSS, Radix UI, shadcn/ui components

## Local development

The Next.js app and `package.json` are in `image-ai/`.

```bash
cd image-ai
npm install
npm run dev
```

Open http://localhost:3000.

### Environment configuration

Create `image-ai/.env.local` and configure the services used by the app. The source references these variables:

- `DATABASE_URL` — Neon Postgres connection string
- `AUTH_SECRET` — Auth.js secret
- `NEXT_PUBLIC_APP_URL` — application URL used by the typed API client and Stripe redirects
- `NEXT_PUBLIC_UNSPLASH_ACCESS_KEY` — Unsplash access key
- `STRIPE_SECRET_KEY`, `STRIPE_PRICE_ID`, and `STRIPE_WEBHOOK_SECRET` — Stripe billing configuration
- `REPLICATE_API_TOKEN` — Replicate client credential

Configure the Auth.js GitHub and Google provider credentials and Uploadthing credentials as required by those integrations. Keep secrets server-side; only variables intentionally prefixed with `NEXT_PUBLIC_` are exposed to the browser.

### Useful commands

Run these from `image-ai/`:

```bash
npm run dev           # Start the Next.js development server
npm run build         # Build the production app
npm run start         # Run the production server
npm run lint          # Run the configured Next.js lint command
npm run db:generate   # Generate Drizzle migrations
npm run db:migrate    # Apply Drizzle migrations
npm run db:studio     # Open Drizzle Studio
```

## Notes

- The application code is under `image-ai/`, not at the repository root.
- The API is a Hono app exposed through a catch-all Next.js route at `src/app/api/[[...route]]/route.ts`.
- The README setup instructions should be checked against the deployment environment before publishing, especially for Auth.js provider and Uploadthing variable names.
