# tadata123.github.io — Project Brief

## Purpose
Consulting services landing page and thought leadership blog for Erik Jan de Vries,
independent AI & MLOps consultant. Primary goals: client acquisition and professional
visibility.

## Tech stack
- Static site generator: Hugo (extended)
- Hosting: GitHub Pages
- Custom domain: configured (see repo settings)
- Languages: English primary, Dutch possible for blog posts
- Styles: SCSS via Hugo Pipes — no Bootstrap, no CSS frameworks
- Interactivity: Alpine.js only if needed for light UI (mobile menu, form validation)
- No React, no Node-based build pipeline beyond Hugo itself

## Site structure
- **Home** — hero, positioning statement, call to action
- **About** — Erik Jan de Vries, background, expertise
- **Services** — MLOps consulting offerings
- **Blog** — thought leadership, Markdown posts, auto-listed
- **Contact** — contact form (Formspree) + LinkedIn

## Brand system

### Full colour palette

Blue ramp — primary (data, structure, navigation):
| Description | Fill      | Stroke    | Font on fill |
|-------------|-----------|-----------|--------------|
| Dark navy   | `#0F3C66` | `#000000` | `#FFFFFF`    |
| Medium blue | `#2079CC` | `#0F3C66` | `#FFFFFF`    |
| Mid blue    | `#70AEE8` | `#2079CC` | `#FFFFFF`    |
| Ice blue    | `#CFE4F7` | `#70AEE8` | `#000000`    |

Yellow ramp — secondary (AI/ML concepts):
| Description   | Fill      | Stroke    | Font on fill |
|---------------|-----------|-----------|--------------|
| Dark yellow   | `#EDC810` | `#C4A000` | `#FFFFFF`    |
| Medium yellow | `#F4DE6E` | `#EDC810` | `#000000`    |
| Light yellow  | `#F9EBA0` | `#F4DE6E` | `#000000`    |
| Lightest      | `#FCF5D4` | `#F9EBA0` | `#000000`    |

Orange ramp — situational (emphasis, callout, diagrams only):
| Description      | Fill      | Stroke    | Font on fill |
|------------------|-----------|-----------|--------------|
| Orange           | `#FF8702` | `#C16500` | `#FFFFFF`    |
| Orange 40% light | `#FFB767` | `#FF8702` | `#000000`    |
| Orange 60% light | `#FFCF9A` | `#FFB767` | `#000000`    |
| Orange 80% light | `#FFE7CC` | `#FFCF9A` | `#000000`    |

Gray ramp — neutral (tooling, platform, structural):
| Description   | Fill      | Stroke    | Font on fill |
|---------------|-----------|-----------|--------------|
| Dark gray     | `#666666` | `#000000` | `#FFFFFF`    |
| Medium gray   | `#969696` | `#666666` | `#FFFFFF`    |
| Light gray    | `#C8C8C8` | `#969696` | `#000000`    |
| Lightest gray | `#E6E6E6` | `#C8C8C8` | `#000000`    |

Additional brand colours:
| Role            | Hex       | Usage                                        |
|-----------------|-----------|----------------------------------------------|
| Steel blue      | `#86A1BA` | decorative borders, right-edge accent on ice blue strips |
| Dark blue       | `#2C5C8C` | card fills, deep accents                     |
| Amber highlight | `#FBAE40` | brand CTA, highlights                        |
| Coral / alert   | `#F26B43` | warnings, danger states                      |
| White           | `#FFFFFF` | base background                              |

### Semantic colour rules
- **Blue** — primary ramp; data, infrastructure, navigation, default UI elements
- **Yellow** — secondary ramp; AI/ML concepts, model-related content
- **Orange** — emphasis and callout; used sparingly for the single most important element
- **Green** — cross-cutting or spanning concepts; things that don't belong to one layer
- **Gray** — tooling, platform, lowest abstraction level; background and structural
- **Purple** — fourth categorical dimension; blends with blue; used for governance or a fourth domain when blue/yellow/green are taken
- **Red/orange → yellow → green** — bad/medium/good for status, risk, and ratings

**Scope of these rules:**
- In **diagrams**: Yellow = AI/ML concepts; Blue = Data. These are the primary semantic signals.
- On the **website**: Blue is used for navigation and primary branding/styling — not as a categorical "data" signal. Do not apply the diagram semantics to general UI components (service cards, section headings, etc.).
- The full semantic colour system needs a proper review to clarify which rules apply where. See `TODO.md`.

### Typography
- **Headings:** Plus Jakarta Sans (Google Fonts)
- **Body:** Inter (Google Fonts)
- Load both via a single Google Fonts CSS link — no local font files

### Design reference material
- Slide exports from the PowerPoint brand template are stored in `_reference/` at the repo root
- Read these images to understand the visual language before making design decisions
- `_reference/` is gitignored from Hugo output; the files are tracked in git for session continuity

### Design language
- **Navigation:** horizontal top navbar — collapses to hamburger on mobile; no sidebar
- Nav bar background: ice blue (`#CFE4F7`) with a steel blue (`#86A1BA`) bottom border — translates the PowerPoint slide sidebar into a horizontal top bar
- Active nav item: filled navy pill with white text; inactive items in navy (`#0F3C66`) — medium blue (#2079CC) was specified but navy is used instead for WCAG AA contrast on the ice-blue background
- The presentation sidebar (ice blue strip, navy line icons, active state = filled navy circle with white icon, steel blue right border) is a reference for active/inactive state styling, not a pattern to replicate on the web
- Navy (`#0F3C66`) for headings and primary text
- Mid blue (`#2079CC`) for links and interactive elements
- Amber (`#FBAE40`) for highlights and calls to action
- White (`#FFFFFF`) as the primary content background
- Clean, professional, data-forward aesthetic
- Responsive: must look good on desktop and mobile

### Diagrams
- Source files (`.drawio`) are kept privately, outside this repository — do not add them
- Only clean SVG or PNG exports go in `static/diagrams/` — no embedded draw.io XML
- Do not attempt to generate or recreate diagrams in HTML, CSS, or JavaScript
- Embed exported files directly in content via standard Markdown or Hugo shortcodes

## Hugo conventions
- Content in `content/` — one subdirectory per section (home, about, services, blog, contact)
- Layouts in `layouts/`
- Styles in `assets/css/` (SCSS, Hugo Pipes)
- Static assets (images, favicon) in `static/`
- Config in `hugo.toml`
- Blog posts in `content/blog/YYYY-MM-DD-slug.md` with front matter: `title`, `date`, `draft`, `description`, `tags`
- No third-party Hugo themes — custom theme only

## Git workflow
- `main` — protected, live site (GitHub Pages deploys from here)
- Feature branches per task — one branch per worktree
- Branch naming: `feat/short-description`, `fix/short-description`, etc. — always with a forward slash, never a plus sign, no `worktree-` prefix
- All work happens on feature branches; never commit directly to `main`
- Each feature branch becomes a PR; Erik reviews the diff and merges
- Commit messages: imperative mood, conventional commits prefix (feat:, fix:, docs:, style:, chore:)

## Agent behaviour
- **At the start of every session, create a feature branch in a new worktree before touching any files.** Use `git worktree add worktrees/<branch> -b <branch>` (inside the repo root — `worktrees/` is gitignored) and work exclusively from that directory. Never work directly on `main`.
- Do not commit to or push `main` under any circumstances
- Do not push feature branches without being asked
- Before starting any task touching more than 3 files, briefly state what you plan to do (2–3 sentences max) — then proceed without waiting unless it is a destructive operation
- Prefer small focused commits over large ones
- Run `hugo` to verify the site builds without errors before declaring a task done
- Leave no dead code, commented-out blocks, or placeholder content

## Local dev
- Hugo dev server: `hugo server -D` (includes drafts)
- Build: `hugo`
- Output dir: `public/` (gitignored)
