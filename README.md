<div align="center">
  <h1>📚 STOA Docs</h1>
  <p><strong>Documentation for STOA Platform</strong></p>
  <p>
    <a href="https://docs.gostoa.dev">docs.gostoa.dev</a>
  </p>
</div>

<p align="center">
  <a href="https://github.com/stoa-platform/stoa-docs/actions/workflows/deploy.yml">
    <img src="https://github.com/stoa-platform/stoa-docs/actions/workflows/deploy.yml/badge.svg" alt="Deploy">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-Apache%202.0-green?style=flat-square" alt="License">
  </a>
  <a href="https://docs.gostoa.dev">
    <img src="https://img.shields.io/badge/docs-live-brightgreen?style=flat-square" alt="Docs">
  </a>
</p>

---

## 🚀 Overview

This repository contains the documentation website for STOA Platform, built with [Docusaurus](https://docusaurus.io) and deployed on [Vercel](https://vercel.com).

**Live site**: [https://docs.gostoa.dev](https://docs.gostoa.dev)

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| [Docusaurus 3](https://docusaurus.io) | Documentation framework |
| [React](https://react.dev) | UI components |
| [TypeScript](https://www.typescriptlang.org) | Type safety |
| [MDX](https://mdxjs.com) | Enhanced Markdown |
| [Vercel](https://vercel.com) | Hosting |

---

## 🏃 Quick Start

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Development

```bash
# Clone the repository
git clone https://github.com/stoa-platform/stoa-docs.git
cd stoa-docs

# Install dependencies
pnpm install

# Start development server
pnpm start

# Open http://localhost:3000
```

### Build

```bash
# Build for production
pnpm build

# Serve production build locally
pnpm serve
```

---

## 📁 Project Structure

```
stoa-docs/
├── docs/                  # Documentation content
│   ├── getting-started/   # Getting started guides
│   ├── concepts/          # Core concepts
│   ├── deployment/        # Deployment guides
│   ├── api/               # API reference
│   └── community/         # Community resources
├── src/
│   ├── components/        # Custom React components
│   ├── css/               # Custom styles
│   └── pages/             # Custom pages
├── static/                # Static assets
├── docusaurus.config.ts   # Docusaurus configuration
└── sidebars.ts            # Sidebar configuration
```

---

## ✍️ Contributing Documentation

We welcome documentation contributions! Here's how:

### Adding a New Page

1. Create a new `.md` or `.mdx` file in the appropriate `docs/` subdirectory
2. Add frontmatter with title and description
3. Update `sidebars.ts` if needed

```markdown
---
title: My New Page
description: A brief description
---

# My New Page

Content goes here...
```

### Style Guide

- Use clear, concise language
- Include code examples where helpful
- Add diagrams for complex concepts
- Test all code snippets

---

## 🚀 Deployment

Deployment is automatic via Vercel on push to `main`.

| Branch | Environment | URL |
|--------|-------------|-----|
| `main` | Production | [docs.gostoa.dev](https://docs.gostoa.dev) |
| `*` | Preview | Auto-generated |

### Audience measurement

The shared historical STOA GA4 stream is configured in `src/analytics/config.ts`.
Hostname and `site_section: docs` distinguish Docs traffic. Google Analytics
and optional Microsoft Clarity masked session replays load only after an explicit
audience choice, with no advertising consent. The
permanent **Cookies** button lets visitors
change that choice. Acceptance and refusal both expire after six calendar months.
The previous Vercel Analytics runtime integration is removed so this choice
controls the site's audience measurement. Historical dashboards are unchanged.

See [the audience measurement runbook](maintenance/analytics-consent.md) for
stream settings, event definitions, verification and rollback. An empty
measurement ID disables Google Analytics. No new stream or property is created.

---

## 🔗 Related Repositories

| Repository | Description |
|------------|-------------|
| [stoa](https://github.com/stoa-platform/stoa) | Main platform monorepo |
| [stoa-web](https://github.com/stoa-platform/stoa-web) | Marketing website (coming soon) |
| [stoa-helm](https://github.com/stoa-platform/stoa-helm) | Helm charts |

---

## 📄 License

Apache License 2.0 - see [LICENSE](LICENSE) for details.

Documentation content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

## Code of Conduct

This project follows the [Contributor Covenant 2.1](CODE_OF_CONDUCT.md).
By participating, you agree to uphold this code.

---

## Governance

See [GOVERNANCE.md](GOVERNANCE.md) for our decision-making process and how to become a maintainer.

---

<div align="center">
  <p>Part of the <a href="https://github.com/stoa-platform">STOA Platform</a> project</p>
</div>

## AI Usage & Commit Provenance

AI-assisted contributions are welcome when AI involvement is transparent and a
named person stays accountable for the change. A maintainer reads the final diff
before merge, except for limited changes delegated to AI agents under the
conditions of [Review Before Merge](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#review-before-merge).
Contributors remain responsible for every submitted change, including keeping
credentials and private data out of prompts.

Commits declare provenance in a single contiguous trailer block (with no blank
lines between trailers) at the end of the commit message:

- `AI-Generated-By: <tool>` — when an AI tool produced any submitted content
  (code, tests, or documentation).
- `Signed-off-by: <name> <email>` — required Developer Certificate of Origin
  (DCO) sign-off.
- `Human-Verified-By: <name>` — added only after the named human has verified
  the final change (omit it otherwise).

See the [AI and Human Verification Trailers](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#ai-and-human-verification-trailers)
section of the main STOA repository's `CONTRIBUTING.md` for the full policy and rules.
