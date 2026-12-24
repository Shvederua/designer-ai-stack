# designer-ai-stack

A working senior designer's AI skill stack — the agent skills, connectors, and
reference sources I actually use to run web design, branding, print, UX, CRO,
and SEO work for clients.

Organized by domain. Each skill is marked **✅ installed** (in my local library)
or **➕ recommended** (worth adding). Scores are [Alyn](https://alyn.dev)
rankings; license matters for commercial/redistribution use, so it's called out.

> Install any skill: `npx -y alyn-cli add <slug>`
> Install a curated bundle: `npx -y alyn-cli add bundle:design` · `bundle:seo-geo`

---

## 🎨 Design systems & tokens

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `figma-generate-library` | OpenAI (official) | — | 74 | ➕ build a DS in Figma from code |
| `better-colors` | boraoztunc | — | 66 | ➕ palette + contrast validation |
| `migrate-design-system` | plugin87 | — | 67 | ➕ map tokens to/from Material/Apple/shadcn |
| Refactoring UI | — | — | — | ✅ installed |
| apple-design / material-design | — | — | — | ✅ installed |
| **web-design-conventions** | DevOcean Design | MIT | — | ✅ my own ([repo](https://github.com/Shvederua/web-design-conventions)) |

## 🧩 Figma → code

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `frontend-ui-engineering` | Addy Osmani | — | 91 | ➕ production UI, a11y, responsive |
| `figma-integration` | plugin87 | — | 67 | ➕ two-way Figma Variables ↔ DTCG sync |
| `figma-implement-design-by-tech-leads-club` | tech-leads-club | — | 71 | ➕ Figma nodes → code, 1:1 fidelity |
| figma-use / figma-mastery | — | — | — | ✅ installed |
| interface-design | Dammyjay93 | — | — | ✅ installed |

## 🪪 Branding & logo

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `brand-identity-by-fatihaydost` | fatihaydost | **MIT** | 66 | ➕ logo+type+palette, measured (contrast, glyph coverage, font licenses) |
| `brand-style-guide` | rampstackco | — | 68 | ➕ full brand guide: story→logo→applications→dos/don'ts |
| Hallmark | — | — | — | ✅ installed |

## 🖨️ Print (books, brochures, magazines)

> ⚠️ Catalog is thin here — final CMYK / PDF-X export is done in CorelDRAW.

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `basic` | bergside | **MIT** | 57 | ➕ editorial grids for books/magazines |
| `pdf` | Anthropic (official) | LICENSE.txt | 91 | ➕ PDF operations |

## 🔍 UX research & usability

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `journey-map` | Owl-Listener | — | 70 | ➕ persona end-to-end journey maps |
| `qual-quant-triangulation` | Owl-Listener | — | 73 | ➕ reconcile behavioral data vs user findings |
| `design-review-by-plugin87` | plugin87 | — | 67 | ➕ audit vs Nielsen's 10 heuristics |
| `prototype-by-plugin87` | plugin87 | — | 67 | ➕ fidelity ladder + usability scripts |
| UX Heuristics | — | — | — | ✅ installed |

## 📈 CRO (ecommerce conversion)

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `page-cro` | borghei | MIT + Commons Clause | 71 | ➕ value prop, CTA hierarchy, social proof |
| cro-review / cro-figma-redesign | Anthropic skills | — | — | ✅ installed |
| `postclick-*` | PPC.io | free | — | ✅ installed — ads landing CRO: message-match (ad↔page), fix-first, buyer objections, copy-rewrite, experiment brief. Works on pasted copy; paid builder optional |

## ♿ Accessibility (WCAG 2.2 AA)

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `a11y-check` | Anthropic skills | — | — | ✅ installed — WCAG 2.2 AA audit of a Figma selection or coded page |
| Accessibility Quick Audit | Tim E. Neunzig | — | — | ✅ installed — live WCAG 2.1 AA browser audit (axe-core) + BFSG scope + PDF report (client deliverable) |
| `accessibility` | affaan-m | — | 91 | ➕ design + audit, web/iOS/Android |
| `accessibility-engineering` | Addy Osmani | — | 91 | ➕ axe-core / pa11y remediation |

## ✨ Motion & micro-interactions

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `motion-design` | LottieFiles | **MIT** | 75 | ✅ installed — timing, easing, choreography |
| `gsap-skills` | GreenSock | — | — | ✅ installed |
| `make-interfaces-feel-better` | jakubkrehel | — | — | ✅ installed |
| `animate` | emilkowalski | **MIT** | — | ✅ installed — web animation (easing, timing) |
| `animation-vocabulary` | emilkowalski | **MIT** | — | ➕ term glossary for precise motion briefs |
| `find-animation-opportunities` | emilkowalski | **MIT** | — | ➕ scan UI for where motion belongs |
| `improve-animations` | emilkowalski | **MIT** | — | ➕ audit motion across the whole app |
| `review-animations` | emilkowalski | **MIT** | — | ➕ critique animation in a single diff |

> emilkowalski/skills is a bundle (~12). `animate-expo` (React Native), `pick-ui-library` (React) and a duplicate `apple-design` are skipped as out-of-stack. Install all: `npx skills add emilkowalski/skills`

## 🔎 SEO & AI-visibility (GEO)

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `ai-seo` | Corey Haines | — | 91 | ✅ installed — get cited in AI answers, llms.txt |
| `seo-audit` / `seo-schema` | Anthropic skills | — | — | ✅ installed — technical SEO + structured data (account/chat-level) |
| `schema` | — | — | — | ✅ installed — local Claude Code copy for Google FAQ rich-results |
| `programmatic-seo` | — | — | — | ⚠️ installed — pSEO/template pages. Snyk-flagged (not malware): self-promotes **Ploy**, a partner tool. Disclose + prefer own stack for client work |

> `schema` and `seo-schema` are kept together, not deduped — `seo-schema` is account/chat-level (not in the local skill folders), `schema` is a local copy that works inside Claude Code. Different contexts.

## 📣 Marketing & copy

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `copywriting` | Corey Haines | — | 91 | ✅ installed — page copy, headline diagnosis |
| `copy-editing` | — | — | — | ✅ installed — line-edit & polish existing copy |
| `marketing-psychology` | Corey Haines | — | 91 | ✅ installed — biases, mental models, persuasion |
| `pricing` | — | — | — | ✅ installed — pricing strategy & price presentation |
| `reverse-engineer-marketing` | — | — | — | ✅ installed — teardown of a competitor's marketing. Basic cmds need no key; competitor ads need `SCRAPECREATORS_API_KEY`, GitHub star history `GITHUB_TOKEN` (env vars, never in chat); $5 default cap |

## 🖼️ Image generation & banners

| Skill | Author | License | Alyn | Status |
|---|---|---|---|---|
| `image` | Corey Haines | — | 91 | ➕ routing: generate / design / photograph |
| `banner-design` | nextlevelbuilder | **MIT** | 86 | ➕ banners for social/ads/hero/print |
| impeccable | Anthropic skills | — | — | ✅ installed |
| design-taste-frontend | Leonxlnx | — | 87 | ✅ installed |
| high-end-visual-design | — | — | — | ✅ installed |
| redesign-existing-projects | — | — | — | ✅ installed |

---

## 🔌 Connectors (MCP)

| Tool | Use |
|---|---|
| **Figma MCP** | design ↔ code, variables, Code Connect |
| **Magnific** | default image processing, generation, stock search |
| **Gemini / Nano Banana** (Anythingmcp) | image gen/edit via own Gemini key |
| **Context7** | up-to-date library/API docs (any stack) |
| **Metricool** | client Instagram/SMM analytics |
| **Microsoft Clarity** | session-replay / CRO behavior (Claude Code only) |
| **Alyn** | skill discovery — 6,000+ ranked skills |

## 📚 Reference sources

Hero/landing swipe: [Supahero](https://supahero.io) · [godly.website](https://godly.website) ·
[landdding](https://landdding.com) · [wonderlist](https://wonderlist.design)
· Mobile motion: [60fps.design](https://60fps.design) · Footers:
[footer.design](https://footer.design) · Fonts in logos:
[fontinlogo](https://fontinlogo.com)

**Icons:** [Rune Icons](https://runeicons.com/icons) (Apache 2.0, 900+, 5 styles) ·
[MingCute](https://www.mingcute.com) (Apache 2.0, 3,300+, outline/filled + Figma plugin + Lottie)

**Animated components & tools:** [ReactBits](https://reactbits.dev) (MIT + Commons Clause) —
165+ free animated React components, plus Background Studio / Shape Magic / Texture Lab
(export backgrounds, SVG clip-paths and image effects as video/image/code)

---

## About

Curated by **DevOcean Design** — [Behance](https://www.behance.net/ShvederUA).
A living list; skills are third-party and belong to their authors — check each
skill's license before redistribution.
