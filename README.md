# Canvas Editor MVP

**Graphic Design Pro** is a full-stack, browser-based design editor built as a Canva-style MVP. It combines a Fabric.js canvas with Next.js App Router pages, a typed Hono API, Neon/Postgres persistence, Auth.js authentication, Stripe subscriptions, Unsplash assets, and Uploadthing uploads.

The application is contained in the `image-ai/` directory.

## Feature overview

| Area | Available features |
| --- | --- |
| Project management | Create untitled projects, list recent projects, open projects in the editor, duplicate projects, delete projects, and load projects through paginated queries. |
| Canvas editing | Add and select shapes, text boxes, headings, subheadings, paragraphs, and images; resize and move objects; change fill and stroke colors; adjust stroke width and dash patterns; set opacity; reorder objects; delete selections. |
| Text | Change font family and size, bold, italicize, underline, strike through, and align text. The typeface list includes common system and web fonts. |
| Shapes | Circle, rounded rectangle, rectangle, triangle, inverted triangle, and diamond. |
| Freehand drawing | Enter drawing mode, change brush color, and adjust brush width. |
| Images | Browse Unsplash collections, upload images through Uploadthing, and add uploaded or stock images to the canvas. Uploaded images are accepted up to 4 MB. |
| Image effects | Apply none, Polaroid, sepia, Kodachrome, contrast, brightness, grayscale, brownie, vintage, technicolor, pixelate, invert, blur, sharpen, emboss, remove-color, black-and-white, vibrance, blend-color, hue-rotate, resize, saturation, and gamma filters. |
| Templates | Browse template records, preview thumbnails, confirm replacement, and load template JSON into the canvas. Templates can be marked Pro and gated by subscription status. |
| Canvas workspace | Change workspace dimensions and background color, fit the design responsively into the editor viewport, zoom in or out, and keep the workspace centered. |
| History | Browser-side undo and redo stacks, with save behavior integrated into canvas mutations. |
| Clipboard | Copy and paste Fabric.js objects within the editor. |
| Keyboard controls | Ctrl/Cmd+Z undo, Ctrl/Cmd+Y redo, Ctrl/Cmd+C copy, Ctrl/Cmd+V paste, Ctrl/Cmd+S save, Ctrl/Cmd+A select canvas objects, and Backspace delete selected objects. |
| Import/export | Open a saved JSON document and export the active design workspace as PNG, JPEG, SVG, or JSON. |
| Authentication | Credentials login, account creation, GitHub OAuth, and Google OAuth through Auth.js with JWT sessions and a Drizzle adapter. |
| Billing | Stripe Checkout subscription creation, Stripe billing-portal access, subscription status lookup, and signed Stripe webhook processing. |
| Draft integrations | AI generation and Replicate clients are present, but the AI route and UI do not yet produce or insert a generated image. |

## Architecture

The system is a Next.js monolith: the App Router, React editor, Hono API, database adapter, and external integrations run in one application package.

```mermaid
flowchart TB
    User([User])

    subgraph Browser["Next.js browser app"]
        Router[App Router pages]
        Dashboard[Dashboard and project UI]
        Editor[Fabric.js editor]
        Hooks[Feature hooks]
        Query[TanStack Query cache]
        Zustand[Zustand modal state]
    end

    subgraph Server["Next.js server runtime"]
        Auth[Auth.js middleware and callbacks]
        Hono[Hono API under /api]
        Projects[Project routes]
        Images[Image routes]
        Billing[Subscription routes]
        Users[User routes]
        AI[AI route scaffold]
        Upload[Uploadthing route]
        Drizzle[Drizzle ORM]
    end

    DB[(Neon Postgres)]

    Unsplash[Unsplash]
    Stripe[Stripe]
    Uploadthing[Uploadthing]
    Replicate[Replicate]

    User --> Router
    Router --> Dashboard
    Router --> Editor
    Dashboard --> Hooks
    Editor --> Hooks
    Hooks --> Query
    Router --> Zustand

    Query -->|Typed Hono client| Hono
    Auth --> Hono
    Hono --> Projects
    Hono --> Images
    Hono --> Billing
    Hono --> Users
    Hono --> AI
    Hono --> Upload

    Projects --> Drizzle
    Users --> Drizzle
    Billing --> Drizzle
    Auth --> Drizzle
    Drizzle --> DB

    Images --> Unsplash
    Billing --> Stripe
    Upload --> Uploadthing
    AI -. not yet connected .-> Replicate
```

### Application layers

1. **Routing and layout**
   - `src/app/layout.tsx` supplies the session provider, TanStack providers, toasts, and subscription modals.
   - `(auth)` routes render sign-in and sign-up experiences.
   - `(dashboard)` routes render project and template discovery.
   - `src/app/editor/[projectId]/page.tsx` loads a project and mounts the Fabric.js editor.

2. **Feature modules**
   - `src/features/editor/` owns the canvas implementation, editor tools, and canvas hooks.
   - `src/features/projects/` owns project queries and mutations.
   - `src/features/auth/` owns authentication cards and user controls.
   - `src/features/images/` owns Unsplash image queries.
   - `src/features/subscriptions/` owns subscription state, paywall behavior, and billing modals.

3. **API boundary**
   - `src/app/api/[[...route]]/route.ts` mounts Hono route modules on `/api`.
   - Hono verifies sessions, validates request bodies and parameters, applies ownership checks, and delegates persistence to Drizzle.
   - `src/lib/hono.ts` creates a typed client whose routes are inferred from the Hono route chain.

4. **Persistence**
   - Drizzle models users, OAuth and credential auth records, sessions, authenticators, projects, and subscriptions.
   - A project stores Fabric.js JSON as text, plus name, dimensions, thumbnail URL, template status, and Pro status.

5. **External services**
   - Neon/Postgres stores application data.
   - Unsplash supplies stock images.
   - Uploadthing accepts authenticated image uploads.
   - Stripe manages checkout, customer billing, and subscription webhooks.
   - Replicate is configured but is not currently used by the AI request flow.

## Editor architecture

```mermaid
flowchart LR
    EditorComponent[Editor component]
    FabricCanvas[Fabric.Canvas]
    UseEditor[useEditor]
    Load[useLoadState]
    Events[useCanvasEvents]
    History[useHistory]
    Resize[useAutoResize]
    Clipboard[useClipboard]
    Hotkeys[useHotkeys]
    APIState[Debounced TanStack mutation]

    EditorComponent -->|Creates canvas| FabricCanvas
    EditorComponent -->|Initial project data| UseEditor
    UseEditor --> Load
    UseEditor --> Events
    UseEditor --> History
    UseEditor --> Resize
    UseEditor --> Clipboard
    UseEditor --> Hotkeys
    Events -->|object and selection changes| History
    History -->|serialized JSON, width, height| APIState
    APIState -->|PATCH project| EditorComponent
```

The `Editor` component creates a `fabric.Canvas`, initializes the workspace as a named clip rectangle, and registers sidebars and toolbars against the editor API produced by `useEditor`.

Important editor behaviors:

- `useLoadState` restores saved Fabric.js JSON and initializes a single history entry.
- `useHistory` stores JSON snapshots for undo and redo and triggers debounced server saves.
- `useCanvasEvents` observes object additions, modifications, removals, and selections.
- `useAutoResize` uses a `ResizeObserver` to fit and center the workspace while preserving its document dimensions.
- `useClipboard` provides Fabric.js object copy/paste behavior.
- `useHotkeys` handles editor shortcuts while ignoring typing in inputs and textareas.
- The active tool state controls the left tool rail and the relevant 360-pixel side panel.

### Save flow

```mermaid
sequenceDiagram
    actor User
    participant Canvas as Fabric.js Canvas
    participant Event as Canvas Event Hooks
    participant History as useHistory
    participant Query as TanStack Mutation
    participant Hono as Hono API
    participant DB as Drizzle / Neon

    User->>Canvas: Add, move, edit, or style an object
    Canvas->>Event: object or selection event
    Event->>History: save()
    History->>History: Serialize JSON and push undo snapshot
    History->>Query: debounced { json, width, height }
    Query->>Hono: PATCH /api/projects/:id
    Hono->>Hono: Verify session and project ownership
    Hono->>DB: Update project JSON and updatedAt
    DB-->>Hono: Updated project
    Hono-->>Query: Success or error
    Query-->>User: Saved / failed status
```

Canvas mutations are persisted with a 500 ms debounce. Undo and redo are local Fabric.js history operations; server state is updated through the same save callback.

## Data model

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
        text email UK
        text password
        text image
        timestamp emailVerified
    }
    PROJECT {
        text id PK
        text name
        text description
        text userId FK
        text json
        integer height
        integer width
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
        timestamp createdAt
        timestamp updatedAt
    }
```

Project ownership is enforced in project API operations. The templates endpoint is authenticated and public to authenticated users, with Pro status stored on each template rather than computed in the database.

## API surface

| Route group | Implemented operations |
| --- | --- |
| `/api/projects` | Create, read, update, delete, duplicate, paginate recent projects, and list templates. |
| `/api/images` | Fetch 50 random Unsplash photos from collection `317099`. |
| `/api/subscriptions` | Create a Checkout session, open a billing portal, read current subscription status, and process Stripe webhooks. |
| `/api/users` | Register a credentials account with bcrypt password hashing and duplicate-email protection. |
| `/api/ai` | Validate `POST /generate-image` with a prompt. The route currently has no image-generation implementation. |
| `/api/uploadthing` | Serve the authenticated Uploadthing image-upload router. |

All project and subscription routes that require a user require a verified Auth.js session. The API uses Zod validation and Drizzle for persistence.

## Repository structure

```text
.
├── README.md
└── image-ai/
    ├── package.json                 npm scripts and dependencies
    ├── drizzle.config.ts            Drizzle Kit database configuration
    ├── drizzle/                     SQL migrations and migration metadata
    ├── public/                      Static and demo template assets
    └── src/
        ├── app/
        │   ├── (auth)/              Sign-in and sign-up routes
        │   ├── (dashboard)/         Dashboard, project list, and templates
        │   ├── editor/[projectId]/  Project editor route
        │   ├── api/[[...route]]/    Hono API and Uploadthing endpoints
        │   ├── layout.tsx           Global providers and modals
        │   └── globals.css          Global styles
        ├── auth.ts                  Auth.js initialization
        ├── auth.config.ts           Providers, adapter, JWT, and callbacks
        ├── middleware.ts            Auth middleware export
        ├── db/                      Drizzle client and schema
        ├── features/
        │   ├── auth/                Authentication UI and hooks
        │   ├── editor/              Fabric.js editor and tool panels
        │   ├── images/              Unsplash image client hooks
        │   ├── projects/            Project data hooks
        │   └── subscriptions/       Checkout, billing, paywall, and modals
        ├── components/              Shared UI and provider components
        ├── hooks/                   Shared confirmations and utilities
        └── lib/                     Hono, service, and integration clients
```

## Technology stack

- **Framework:** Next.js 14 App Router, React 18, TypeScript
- **Canvas:** Fabric.js 5
- **API:** Hono 4 with Zod validation
- **Client state:** TanStack React Query 5 and Zustand
- **Database:** Neon serverless Postgres and Drizzle ORM
- **Authentication:** Auth.js / NextAuth v5 beta, Drizzle adapter
- **Payments:** Stripe
- **Media:** Unsplash and Uploadthing
- **AI integration:** Replicate SDK (configured, not implemented in the route flow)
- **Styling:** Tailwind CSS, Radix UI, and shadcn/ui patterns
- **Forms and UI:** React Hook patterns, Sonner toasts, Lucide/React Icons

## Local setup

Run all application commands from `image-ai/`.

```bash
cd image-ai
npm install
npm run dev
```

Open `http://localhost:3000`.

### Required environment variables

Create `image-ai/.env.local`:

```dotenv
# Application and database
NEXT_PUBLIC_APP_URL=http://localhost:3000
DATABASE_URL=
AUTH_SECRET=

# Auth providers
AUTH_GITHUB_ID=
AUTH_GITHUB_SECRET=
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=

# Unsplash
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=

# Stripe
STRIPE_SECRET_KEY=
STRIPE_PRICE_ID=
STRIPE_WEBHOOK_SECRET=

# Uploadthing
UPLOADTHING_TOKEN=

# Optional until AI generation is implemented
REPLICATE_API_TOKEN=
```

Provider-specific names may vary by Auth.js provider configuration; if using the provider conventions supported by the installed Auth.js version, GitHub and Google also commonly use `GITHUB_ID` / `GITHUB_SECRET` and `GOOGLE_ID` / `GOOGLE_SECRET`. Uploadthing can additionally require credentials configured through the provider dashboard or project environment.

### Database setup

```bash
npm run db:generate
npm run db:migrate
npm run db:studio
```

The SQL migrations are under `image-ai/drizzle/`. `DATABASE_URL` must point to the Neon or Postgres database used by Drizzle.

### Stripe webhook setup

Expose the local server and forward signed Stripe events to:

```text
POST /api/subscriptions/webhook
```

The webhook handler expects a valid `Stripe-Signature` header and processes `checkout.session.completed` and `invoice.payment_succeeded`.

## Development commands

```bash
npm run dev           # Next.js development server
npm run build         # Production build
npm run start         # Production server
npm run lint          # Next.js lint
npm run db:generate   # Generate Drizzle migrations
npm run db:migrate    # Apply Drizzle migrations
npm run db:studio     # Open Drizzle Studio
```

## Current implementation notes

- The AI sidebar and `/api/ai/generate-image` route are UI/API scaffolds; they do not currently call Replicate or add an image to the canvas.
- Template replacement reloads saved JSON and requires confirmation. Templates marked `isPro` open the subscription modal when the current subscription is not active.
- Workspace dimensions and background are managed through the settings panel; the source should be checked for string/number initialization issues if resizing does not reflect the current workspace immediately.
- The Unsplash endpoint uses a fixed collection and fixed result count rather than user search.
- The project API uses ownership checks for project reads and mutations.
- The app has no automated test suite or dedicated test script in the inspected package configuration.
