You are taking over a validated micro-SaaS from DarwinSaaS (an autonomous
startup copilot). This repo contains the deployed smoke-test landing site that already
won its public launch bet (Lighthouse SEO 92+).

THE PRODUCT
"AgentAudit" — Logs, replays, and explains every action taken by AI agents running on your PC or in your cloud environment so you can debug, trust, and compliance-report agentic workflows.
Pain: As agentic PCs and local AI agents proliferate, there's no lightweight observability layer for what actions agents actually took, why, and whether they can be rolled back.
Form: Developer-focused SaaS app with local agent SDK + web dashboard | Revenue: Usage-based $0.001 per logged agent action; $49/mo flat for up to 500k actions; enterprise tier with SOC2 reports

YOUR MISSION — make it USABLE
Definition of usable (the bar to hit): A stranger completes the core flow end-to-end, unaided, in under 5 minutes.
Build ONLY the core: The single workflow that removes the pain; Sign-in + save state; Pay wall on the 3rd use
Explicitly CUT from v1: Teams/sharing; Integrations marketplace; Mobile apps

RECOMMENDED STACK
Next.js + raphael-starterkit (Supabase auth/db) + Vercel
Suggested foundation: rebuild on https://github.com/NextCTeam/raphael-starterkit-v1
(Next.js + Supabase auth/db + Tailwind/Radix) and port this repo's landing pages +
SEO structure (meta, JSON-LD, sitemap) into it — they already pass Lighthouse 90+.

HOW TO START
1. Scaffold the app from the starter kit; keep this landing page as the marketing root.
2. Ship Week 1 of the build plan: the smallest end-to-end version of the core flow.
3. Charge from day one (Usage-based $0.001 per logged agent action; $49/mo flat for up to 500k actions; enterprise tier with SOC2 reports) — a free v1 invalidates the pricing bet.

The 30-day build×growth backlog and the full Founder Brief live in the DarwinSaaS
Control Room. Every task carries a falsifiable hypothesis — keep it that way.