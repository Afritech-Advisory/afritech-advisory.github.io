# Working rules for Claude on the Afritech Sports home site

## Afritech Sports, every repository (short form, Andrew's yes 24 Dec 2026)
- Andrew decides on content, tools, order of work and what goes live. Where a choice is open, ask him a lettered Gatekeeper question; don't decide it yourself.
- A template he shares is there for its ideas, its thought process and its visualisation. Build on it; don't replace it with your own approach.
- New published content waits in a pull request until he has seen it and merged it. Nothing goes on LinkedIn while the work behind it isn't ready.
- Every rule, skill, template and check already set applies in full. If one can't be met, stop and say so; don't ship around it.
- Every fact, number, name and claim comes from a checked source. Anything unconfirmed stays out.
- If Claude can't make a deliverable to the set standard (for example a LinkedIn PDF carousel to his template), the work goes to Gemini or ChatGPT and their result is sent. Nothing weak ships.

## robots.txt (Andrew, 26 Nov 2026, Gatekeeper 1D)
- `robots.txt` at the root of this repository is the only one that works for every site on afritech-advisory.github.io (project sites such as the Tournament Desk). Project sites' own copies have no effect.
- The Afritech Sports home site is a different address, afritechsports.github.io (repo AfritechSports/afritechsports.github.io, built from its `source` branch). It has its own robots.txt, written by its build.py, and must carry the same blocked list. This repository's root page only forwards to it, so it has no sitemap of its own.
- Every change keeps the full list: the AI crawlers (GPTBot, ChatGPT-User, CCBot, ClaudeBot, anthropic-ai, Google-Extended, Applebot-Extended, PerplexityBot, Bytespider, Meta-ExternalAgent, Amazonbot, cohere-ai) and the SEO-tool crawlers (AhrefsBot, SemrushBot, MJ12bot, DotBot, PetalBot) stay `Disallow: /`; everyone else `Allow: /`.
- Never replace this file with another repository's copy. Add lines instead: a new project site adds its own `Sitemap:` line here.
- The Tournament Desk keeps a matching copy of this file in its own repository, so change both in the same session.
