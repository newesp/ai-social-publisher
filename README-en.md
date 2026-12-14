# AI Social Publisher & LINE AI Customer Support

[繁體中文](README.md) | **English**

---

An all-in-one social media and customer service AI platform. Integrates **AI social post & image automatic generation and scheduled publishing**, as well as **LINE AI automated customer service with human takeover inbox**.

Currently, publishing supports Meta (Facebook Page) and LINE Official Account; customer service supports LINE 1-on-1 automated message replies, FAQ knowledge base retrieval, and human takeover mechanisms.

---

## Core Features

### 1. AI Social Publishing
- **Multi-AI Provider & Content/Image Generation**: Integrates Google Gemini and OpenAI APIs to automatically generate tailored post copy and image prompts/images for each platform.
- **Platform-Specific Preview & Editing**: Dedicated post preview components for Meta (Facebook Page) and LINE formats, supporting individual copy and hashtag editing.
- **Image Upload & Hosting**: Uses Vercel Blob to save and host auto-generated or user-uploaded images.
- **Multi-Platform Publishing & Scheduling**: Supports "Publish Now" and "Scheduled Publishing", with complete publishing status tracking and automatic retry logic.
- **Platform Connection Management**: Users can independently connect and manage their social accounts (OAuth 2.0 for Meta, Channel Access Token & Secret for LINE). All sensitive credentials are saved using AES encryption.

### 2. LINE AI Customer Support
- **1-on-1 Automated Message Reply**: Receives customer messages via LINE Webhook, using workflows and LLMs to generate contextual and fluent responses automatically.
- **FAQ Keyword & Priority Knowledge Base**: Customizable FAQ entries with category, keywords, priority, and internal notes, using keyword and category scoring retrieval so AI answers accurately from your knowledge base.
- **Handoff & State Machine**:
  - Granular conversation state maintenance (`ai_active`, `waiting_human`, `human_handled`, `resolved`).
  - Automatically transfers the conversation to human support (`waiting_human`) when AI cannot answer or when requested by the customer.
  - **Support Inbox**: Dedicated management interface for browsing online records, manual takeover, sending LINE Push replies, returning to AI, resolving tickets, and undoing state transitions.
- **Readiness Check Dashboard**: Comprehensive pre-deployment system checks, including LINE connection status, AI model settings, FAQ count, Webhook validation, Redelivery settings, and native auto-reply deactivation checks.
- **Privacy & Security Compliance**:
  - Customer identifiers, display names, LINE Reply Tokens, and message contents are stored with security encryption.
  - **Automated Data Retention Cleanup Schedule**: Daily batch cleanup of conversation text older than 30 days and expired Reply Tokens, complying with privacy security regulations and data minimization principles.

### 3. Auth & Access Control
- **Google OAuth Login**: Built on NextAuth.js for secure authentication.
- **Dual Access Modes**:
  - `demo` mode: Allows any Google account to sign in and experience the app.
  - `production` mode: Strictly restricts access to whitelisted emails (`ALLOWED_GOOGLE_EMAILS`) and administrators (`ADMIN_EMAILS`).

---

## System Architecture

```mermaid
flowchart TB

    %% =========================
    %% External Services
    %% =========================
    subgraph External["External Services"]
        direction LR
        GoogleAuth["Google OAuth"]
        OpenAI["OpenAI"]
        Gemini["Google Gemini"]
    end

    %% =========================
    %% Application Layer
    %% =========================
    subgraph Application["AI-enabled Cross-System Application"]
        direction TB

        App["Next.js Application"]
        AI["AI Services"]

        subgraph Workflows["Workflows"]
            direction LR
            Publish["Publishing Workflow"]
            Support["LINE Support Workflow"]
        end

        Scheduler["Scheduler / Cron"]
        Inbox["Support Inbox"]
    end

    %% =========================
    %% External Channels
    %% =========================
    subgraph Channels["External Channels"]
        direction LR
        Meta["Meta / Facebook Page"]
        LINE["LINE Official Account"]
    end

    %% =========================
    %% Data & Infrastructure
    %% =========================
    subgraph Data["Data / Infrastructure"]
        direction LR
        Blob[(Vercel Blob<br/>Image Storage)]
        DB[(Turso / libSQL<br/>State & Data)]
    end


    %% Authentication
    GoogleAuth -->|Authentication| App

    %% AI Providers
    OpenAI <--> AI
    Gemini <--> AI

    %% Application orchestration
    App --> Publish
    App --> Support

    %% Shared AI capability
    Publish -.->|Uses AI| AI
    Support -.->|Uses AI| AI

    %% Publishing workflow
    Scheduler -->|Scheduled Trigger| Publish
    Publish -->|Publish| Meta
    Publish -->|Publish| LINE

    %% LINE inbound support workflow
    LINE -->|Webhook| App

    %% AI / Human response paths
    Support -->|AI Reply| LINE
    Support -->|Human Handoff| Inbox
    Inbox -->|Human Reply| LINE

    %% Data & storage
    App <--> DB
    App <--> Blob
```

The system utilizes the **Next.js Application** as the central integration layer connecting external AI providers (OpenAI, Google Gemini), social & messaging channels (Meta, LINE), and storage services:
- **AI-enabled Cross-System Workflows**: Integrates multi-model generation for social copy and images, executing immediate or scheduled multi-platform publishing via the **Publishing Workflow**.
- **LINE Customer Support & Human-in-the-loop**: Receives customer messages via Webhook, evaluates responses with AI through the **LINE Support Workflow**, and routes complex inquiries to the **Support Inbox** for human agent takeover.
- **State & Data Persistence**: Uses **Turso (libSQL)** to manage conversation state machines, encrypted credentials, and platform data, with media assets hosted on **Vercel Blob**.

---

## Tech Stack

- **Frontend & Framework**: Next.js (App Router), React, Mantine UI (@mantine/core, @mantine/dates, @mantine/hooks, @mantine/notifications), Tabler Icons
- **Authentication**: NextAuth.js (Google Provider)
- **Database & ORM**: Turso / libSQL (SQLite-compatible), Drizzle ORM
- **Media Storage**: Vercel Blob
- **AI APIs**: Google Gemini SDK (`@google/genai`), OpenAI SDK (`openai`)
- **Workflows & Tasks**: Vercel Workflow (`workflow`)

---

## Quick Start

### Prerequisites

- Node.js 20+ and npm
- Available Turso / libSQL database
- Vercel Blob storage

### 1. Installation & Environment Configuration

```bash
npm install
# Windows PowerShell
Copy-Item .env.example .env.local
# Linux / macOS
cp .env.example .env.local
```

Fill in required configurations in `.env.local`:

```dotenv
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<random_long_string>
GOOGLE_CLIENT_ID=<Google OAuth client ID>
GOOGLE_CLIENT_SECRET=<Google OAuth client secret>

# Set AUTH_MODE to demo (allows any Google email) or production (whitelist required)
AUTH_MODE=demo
ALLOWED_GOOGLE_EMAILS=
ADMIN_EMAILS=admin@example.com

TURSO_DATABASE_URL=libsql://<database>.turso.io
TURSO_AUTH_TOKEN=<Turso auth token>
SETTINGS_ENCRYPTION_KEY=<32-byte base64 encryption key>

# Image storage settings (Choose one; local dev usually uses BLOB_READ_WRITE_TOKEN)
BLOB_READ_WRITE_TOKEN=<Vercel Blob token>
# VERCEL_OIDC_TOKEN=<Vercel OIDC token>
# BLOB_STORE_ID=<Vercel Blob store ID>
```

Configure AI providers, social platform credentials, and cron secrets as needed:

```dotenv
# Fill in at least one AI Provider Key
GOOGLE_AI_API_KEY=
OPENAI_API_KEY=

# Meta OAuth App settings (for post publishing)
META_APP_ID=
META_APP_SECRET=
META_OAUTH_REDIRECT_URI=http://localhost:3000/api/platform-connections/meta/callback

# Cron endpoint protection secret
CRON_SECRET=<random_long_string>

# For LINE Customer Support smoke testing (optional)
SUPPORT_WORKFLOW_SMOKE_ENABLED=false
```

### 2. Database Migration & Start Service

Before applying migrations, please complete and verify a database backup; both migration scripts require explicit backup confirmation. Set the corresponding confirmation environment variable based on the feature being updated, then execute:

```bash
# Platform Connection & Post Schema
$env:PLATFORM_MIGRATION_BACKUP_CONFIRMED = "YES" # PowerShell
# export PLATFORM_MIGRATION_BACKUP_CONFIRMED=YES  # Linux / macOS
npm run migrate:platform-schema

# LINE Customer Support Conversations, FAQ & Inbox Schema
$env:SUPPORT_MIGRATION_BACKUP_CONFIRMED = "YES" # PowerShell
# export SUPPORT_MIGRATION_BACKUP_CONFIRMED=YES  # Linux / macOS
npm run migrate:support-schema

# Migrate platform connection credentials and cleanup legacy unencrypted credentials
# (Also requires PLATFORM_MIGRATION_BACKUP_CONFIRMED=YES)
npm run migrate:platform-connections

# Start local development server
npm run dev
```

Open your browser and navigate to [http://localhost:3000](http://localhost:3000) to log in and get started.

---

## Available Scripts

```bash
npm run dev                         # Start dev server (includes env validation)
npm run build                       # Production build (Next.js build)
npm start                           # Start production server
npm test                            # Run Node native unit tests
npm run check:runtime-config        # Validate required environment variables
npm run migrate:platform-schema     # Apply platform connection & post schema (DB backup required)
npm run migrate:support-schema      # Apply LINE support schema (DB backup required)
npm run migrate:platform-connections # Migrate credentials & cleanup legacy unencrypted ones (DB backup required)
npm run cleanup:legacy-platform-credentials # Clean legacy unencrypted credentials in DB
```

---

## Scheduled Jobs (Cron Jobs)

The system provides two automated cron endpoints protected by `Authorization: Bearer <CRON_SECRET>`. Please configure scheduled triggers on your deployment platform (e.g., Vercel Cron):

1. **Post Scheduled Publishing (`GET /api/cron`)**
   - **Function**: Automatically scans and publishes posts scheduled for the current time. Retryable provider errors remain in scheduled state, while non-retryable errors are marked as failed.

2. **Customer Support Data Retention Cleanup (`GET /api/cron/support-retention`)**
   - **Recommended Frequency**: Runs daily at 01:30 UTC.
   - **Function**: Complies with data privacy regulations by batch-cleaning historical message text older than 30 days, expired LINE Reply Token ciphertexts, and resolved push notification contents. Audit fields and security error codes are retained.

---

## Operation & Maintenance Manuals

- [LINE AI Support Runbook](docs/line-support-runbook.md): LINE Console setup, readiness checks, daily operation, incident response, and data retention.
- [Platform Connection Migration Runbook](docs/platform-connection-migration-runbook.md): Database backup, migration, verification, and recovery procedures.
- [LINE Workflow Runtime Guide](docs/line-workflow-runtime.md): Troubleshooting Workflow registration and execution for developers.
- [LINE Support Vector RAG Expansion Spec](docs/support-rag-implementation-spec.md): Optional roadmap specification for semantic vector retrieval (the current production version uses FAQ keyword & priority retrieval).

---

## Security & Important Notes

- **Protect Sensitive Information**: Never commit `.env.local`, API Keys, OAuth Secret, Turso Database Token, or `SETTINGS_ENCRYPTION_KEY` to version control.
- **Production Protection**: In production environments, always set `AUTH_MODE` to `production` and specify `ALLOWED_GOOGLE_EMAILS`.
- **Testing Isolation**: Use dedicated test Meta Pages and test LINE Official Accounts to verify workflows. Testing on real customer accounts is strictly prohibited.

---

## Project Structure

```text
src/app/             Next.js pages and API routes (/api/posts, /api/support, /api/webhooks/line, /api/cron, etc.)
src/components/      Frontend UI components (Post Wizard, Platform Previews, Support Inbox, FAQ Manager, Settings Panel)
src/lib/             Core business logic (AI Generation, Support Workflow, Auth, Encryption, Turso DB, Scheduling & Publishing)
drizzle/             Drizzle SQL migration files
scripts/             Environment variable checks and DB migration / cleanup scripts
```

---

## License

[MIT](LICENSE)
