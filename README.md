# design-pro

A Claude Code skill for professional frontend UI/UX development.

## Install

```bash
claude plugin marketplace add keiththornton/design-pro
claude plugin install design-pro
```

## Usage

Start a Claude Code session in your project and just say what you want to build — the skill activates automatically:

```
build me a dashboard for tracking sales metrics
```

Or invoke it explicitly with the namespaced slash command:

```
/design-pro:design-pro
```

> Plugin skills are always namespaced as `/<plugin>:<skill>`, so the command is
> `/design-pro:design-pro`, not `/design-pro`.

## What it does

- **Phase 0** — Scans your project to detect existing framework and stack
- **Phase 1** — 3 foundation questions + 5 style packages to choose from (Clean SaaS, Editorial, Dashboard Pro, Soft Consumer, Brutalist)
- **Phase 2** — Scopes pages and architecture
- **Phase 3** — Generates a full `STYLE_GUIDE.md` with color palette options (no purple defaults), typography, spacing, and motion tokens
- **Phase 4** — Ordered build plan from design tokens → atoms → organisms → pages
- **Phase 5** — Playwright tests at mobile (390px), tablet (768px), and desktop (1440px) with a mandatory fix loop
