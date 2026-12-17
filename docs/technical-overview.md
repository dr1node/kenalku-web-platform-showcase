# Technical Overview

This document describes the system at a high level. It is not an installation
guide and does not include deployment configuration details.

## Components

```text
Browser
  |-- Public pages and profiles
  `-- Authenticated dashboard
           |
           v
       Web application
       |-- Authentication and authorization
       |-- Validation and server actions
       |-- Templates and editors
       `-- Isolated preview for custom content
           |
           |-- PostgreSQL: accounts, websites, settings, and metadata
           `-- Object storage: website files and images
```

## Core technology

- **Web:** Next.js App Router, React, TypeScript, Tailwind CSS.
- **Authentication:** Better Auth.
- **Data:** Prisma ORM and PostgreSQL.
- **Files:** Supabase Storage.
- **Code editor:** Monaco Editor.
- **Application hosting:** Vercel.

## Security boundaries

- Data-changing actions require authentication and ownership checks.
- Files and inputs are validated on the server.
- User-authored code is rendered in a restricted preview context, separate from
  the dashboard.
- Service credentials and runtime configuration are not stored in the
  showcase repository.

Implementation details, deployment instructions, and internal configuration
are intentionally excluded from this public repository.
