# I build the backend other software runs on.
**Gaurav G** · CSE, [NIT Puducherry](https://nitpy.ac.in) · Puducherry, India
Second-year. I work on the unglamorous half of the stack — APIs, job runners, schemas, deploy pipelines. Right now I'm building [**Hatch**](https://hatchmcp.vercel.app): paste a repo, an OpenAPI spec, or a Postman collection, and it ships a hosted MCP server.
<p>
  <a href="https://gaurav-six-beta.vercel.app"><img src="https://img.shields.io/badge/portfolio-live-e0392a?style=flat-square" alt="Portfolio" /></a>
  <a href="https://hatchmcp.vercel.app"><img src="https://img.shields.io/badge/hatch-mcp_host-146a4b?style=flat-square" alt="Hatch" /></a>
  <a href="https://linkedin.com/in/gaurav10g"><img src="https://img.shields.io/badge/linkedin-gaurav10g-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="mailto:gauravgjee2025@gmail.com"><img src="https://img.shields.io/badge/email-gauravgjee2025@gmail.com-12110f?style=flat-square" alt="Email" /></a>
</p>
```
ingest → extract → generate → test → deploy
```
---
## Now
### [Hatch](https://hatchmcp.vercel.app) — founder & engineer
Turn any API into a hosted MCP server.
Paste a GitHub repo, an OpenAPI spec, or a Postman collection. Hatch extracts every endpoint, generates typed MCP tools with Claude, dry-runs them against HTTP mocks, and deploys to `{slug}.mcp.hatch.dev` — connect from Claude Desktop or Cursor in one paste.
| | |
| --- | --- |
| **Stack** | Express · Fastify · Next.js 15 · Zod · Supabase · Anthropic · Railway |
| **Shape** | `apps/api` job runner + SSE · `apps/runtime` multi-tenant MCP host · `apps/web` dashboard |
| **Org** | [hatchmcp](https://github.com/hatchmcp) |
Y Combinator Startup School India alum. Open to internships.
---
## Selected work
| Project | What it actually did | Stack |
| --- | --- | --- |
| **[chemML](https://github.com/gaurav10gg/chemML)** | Physics-identified reactor surrogate for **A → B → C**. Inverse-modelled the ODEs instead of regressing 150 rows. **11th-lowest RMSE nationwide**, national finalist at **IIT Kharagpur**. CV RMSE **4.21** vs 18.44 for the best black-box model. | Python, SciPy, DE |
| **[solar-flare-detector](https://github.com/gaurav10gg/solar-flare-detector)** | Aditya-L1 SoLEXS + HEL1OS nowcast/forecast. Rebuilt features as trailing-only (no look-ahead). Mean warning lead **14.5 min**; false alarms **2,453/day → 129**. | Python, FastAPI, sklearn |
| **[DevShowcase](https://github.com/gaurav10gg/devshowcase-frontend)** | Project discovery with JWT, upvotes, comments. 15 REST endpoints, Prisma tuned after profiling. **150+** beta testers, zero critical post-launch bugs. [Live](https://devshowcase-frontend.vercel.app) | Node, Express, Postgres, React |
| **[AgentX](https://github.com/gaurav10gg/AgentX)** | Local-first ReAct agent. Gmail, Calendar, search, alarms, delayed tasks that survive a restart. 15+ task types. | Python, FastAPI, SQLite |
| **[LinkedIn Job Matcher](https://github.com/gaurav10gg/AI-Powered-LinkedIn-Job-Matcher)** | Resume → targeted queries → Playwright scrape → rank by actual skills, not keyword overlap. | FastAPI, Playwright, NLP, Ollama |
| **[DeScroll](https://github.com/gaurav10gg/descroll)** | Kills YouTube Shorts and Instagram Reels in the browser. One problem, fully. [Live](https://descroll.vercel.app) | JS, Chrome Extensions |
---
## Experience
**Founder & engineer** · [Hatch](https://hatchmcp.vercel.app) · Jun 2026 — Present  
Three services over shared Zod contracts. Extraction pipeline with concurrent Claude calls and a schema auto-fix loop. Deploys are one atomic transaction — new version in, old one rolled back, cache busted.
**Full Stack Developer Intern** · Tynari (formerly Printeast) · Apr 2026 — Jun 2026 · [certificate](https://drive.google.com/file/d/1QWL351Q6f83zpWJdrp7foUCt6Dcy7KJ2/view?usp=sharing)  
Niche Generator (50+ market opportunities) in the seller dashboard. AI Chrome extension (~40% less manual workflow). Catalogue schema for 1000+ SKUs. 15+ bugs closed.
**Development Intern** · Brand Labs Ventures LLP · Jan 2026 — Apr 2026  
10+ production FastAPI routes, sub-200ms. Unified file handling, pipelines, and 3 third-party integrations. Ingestion from 5+ sources (~60% less manual processing).
---
## Stack
```
languages    TypeScript  Python  JavaScript  Java  SQL  C
backend      FastAPI  Node  Express  Fastify  REST  JWT  SSE  Zod
frontend     React  Next.js  Tailwind  TanStack Query  Vite
data         PostgreSQL  Supabase  Prisma  MongoDB  SQLite  Neon
ai           Claude  MCP  ReAct  scikit-learn  NLP
ops          Docker  Railway  Vercel  Cloudflare  Git  CI/CD
```
---
## Elsewhere
- Portfolio → [gaurav-six-beta.vercel.app](https://gaurav-six-beta.vercel.app)
- Hatch → [hatchmcp.vercel.app](https://hatchmcp.vercel.app)
- LinkedIn → [gaurav10g](https://linkedin.com/in/gaurav10g)
- Mail → [gauravgjee2025@gmail.com](mailto:gauravgjee2025@gmail.com)
Speaks English, Tamil, Hindi. Watches football. Still figuring a lot of this out — that's the part I like.
