# Kenalku

**A digital home for everything that makes you, you.**

Kenalku is a platform for creating and sharing a personal website without
starting from a blank page. Choose a template, arrange content visually, or
bring your own files and code.

> **Showcase-only:** this repository contains presentation materials, not the
> application source code or a runnable package.

![Kenalku product overview](assets/product-overview.svg)

## Try Kenalku

- **Live preview:** [kenalku-mu.vercel.app](https://kenalku-mu.vercel.app)
- Create an account, choose a design, customize your profile, and share your public page.

## Key features

- Public personal pages with username-based URLs.
- Starter templates for profiles, link-in-bio pages, resumes, and portfolios.
- A visual editor for arranging sections, images, and links.
- Developer Mode for managing website files and building with custom code.
- A dashboard for website management and publishing.
- Light and dark themes across the platform.

## Product journey

1. Sign up or log in.
2. Create a personal website.
3. Choose a template or editor.
4. Add content, images, and links.
5. Preview, publish, and share your personal URL.

## Technology

The platform is built with Next.js App Router, React, TypeScript, and Tailwind
CSS. Authentication uses Better Auth; structured data is managed with Prisma
and PostgreSQL, while website files are stored in Supabase Storage. Vercel is
the application hosting target.

## Repository contents

```text
Showcase/
├── README.md
├── .gitignore
├── assets/
│   ├── kenalku-mark.svg
│   └── product-overview.svg
└── docs/
    ├── product-overview.md
    ├── technical-overview.md
    └── showcase-scope.md
```

Read the [product overview](docs/product-overview.md),
[technical overview](docs/technical-overview.md), and
[showcase scope](docs/showcase-scope.md).

## Showcase scope

This repository intentionally excludes application source code, build output,
databases, user uploads, and deployment configuration. It has no installation
or run instructions because it exists only to introduce the product.
