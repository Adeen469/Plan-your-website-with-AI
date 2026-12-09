# Plan Your Website With AI

A planning skill for building websites with AI coding tools (Cursor, Windsurf, Lovable, v0, Bolt, Claude Code, OpenCode, Antigravity). Skipping planning leads to prompt loops, broken auth, spaghetti files and blown token budgets — this skill makes you plan first, then build in small verifiable milestones.

## What's inside

```
.
├── README.md
├── LICENSE
└── skills/
    ├── vibe-site-planner/
    │   ├── SKILL.md      # The full skill: 6 planning phases + 6 vibe-coder steps
    │   └── skill.yaml    # Skill metadata (name, description, category)
    └── mobile-app-build/
        ├── SKILL.md      # React Native/Flutter: offline, push, store release
        └── skill.yaml    # Skill metadata (name, description, category)
```

## What the skill covers

**General planning (6 phases)**

1. **Goals, audience & scope** — one primary goal, personas, competitor research (3–5 sites), MVP vs v2
2. **Information architecture & content** — sitemap, user flows, content inventory, SEO keyword baseline
3. **UX wireframes & design system** — low-fi wireframes, colors (WCAG), typography, spacing, Figma mockups
4. **Technical architecture & stack** — frontend/backend, data modeling, integrations (auth, payments, CMS, email, analytics), hosting & costs
5. **Security, legal & compliance** — GDPR / DPDPA / CCPA, Privacy & Terms, role & permission matrix, WCAG 2.1 AA
6. **Project management** — milestones, budget, Definition of Done (Lighthouse, cross-browser, forms & payments)

**Vibe-coder planning (6 steps)**

1. **Lock the core idea** — one-sentence pitch, 3-feature MVP rule, NOT Building Yet list, happy path
2. **Context pack** — `PRD.md`, `STACK.md`, `SCHEMA.md`, `.cursorrules` / `CLAUDE.md`
3. **Visual & UI blueprint** — reference screenshots, design tokens, exact route map
4. **Accounts & keys** — GitHub init, Supabase/Firebase project, test API keys, `.env.local` template
5. **Security guardrails** — RLS, server-side validation (Zod), rate limiting, no hardcoded secrets
6. **Milestone execution** — skeleton, auth & DB, core feature, payments, polish — commit after each

### Mobile app build

The `mobile-app-build` skill plans and builds the mobile version of the website for Android and iOS from one codebase — React Native + Expo/EAS or Flutter, feature structure, offline support with local DB and sync, push notifications, secure token storage, MobSF scan on the release build, real-device testing, and store submission. Works for any platform, language, or framework, so a user planning a project in any stack gets the work done the best way.

## Install

### Claude Code / OpenCode / Antigravity

Copy the skill folder into your skills directory:

```bash
# Example: OpenCode / Claude Code skills folder
cp -r skills/vibe-site-planner skills/mobile-app-build ~/.config/opencode/skills/
```

Or clone the whole repo and point your tool at it:

```bash
git clone https://github.com/Adeen469/Plan-your-website-with-AI.git
```

### Use it

Ask your AI assistant to plan your website, for example:

> Use the vibe-site-planner skill and plan my website: a tool for students to upload PDFs and generate flashcards in one click.

The skill produces the full plan plus the context pack files (`PRD.md`, `STACK.md`, `SCHEMA.md`), then guides the build milestone by milestone. Never ask the AI to build the whole app in one prompt.

Or plan the mobile app:

> Use the mobile-app-build skill and plan my Android and iOS app from my website.

## Companion skill

Pair it with [Build Secured Vibe Code Websites](https://github.com/Adeen469/Build-Secured-Vibe-Code-Websites) (`vibe-site-security`) for the pre-launch security audit once the build reaches production polish.

## License

MIT — see [LICENSE](LICENSE).

## Author

Ansari Mohammed Adeen Sufyan ([@Adeen469](https://github.com/Adeen469))
