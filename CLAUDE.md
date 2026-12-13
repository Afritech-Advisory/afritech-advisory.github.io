# Working rules for Claude on the Afritech Sports home site

## robots.txt (Andrew, 26 Nov 2026, Gatekeeper 1D)
- `robots.txt` at the root of this repository is the only one that works for every site on afritech-advisory.github.io (project sites such as the Tournament Desk). Project sites' own copies have no effect.
- The Afritech Sports home site is a different address, afritechsports.github.io (repo AfritechSports/afritechsports.github.io, built from its `source` branch). It has its own robots.txt, written by its build.py, and must carry the same blocked list. This repository's root page only forwards to it, so it has no sitemap of its own.
- Every change keeps the full list: the AI crawlers (GPTBot, ChatGPT-User, CCBot, ClaudeBot, anthropic-ai, Google-Extended, Applebot-Extended, PerplexityBot, Bytespider, Meta-ExternalAgent, Amazonbot, cohere-ai) and the SEO-tool crawlers (AhrefsBot, SemrushBot, MJ12bot, DotBot, PetalBot) stay `Disallow: /`; everyone else `Allow: /`.
- Never replace this file with another repository's copy. Add lines instead: a new project site adds its own `Sitemap:` line here.
- The Tournament Desk keeps a matching copy of this file in its own repository, so change both in the same session.

## Andrew decides (Andrew, 13 Dec 2026, "I am the boss")
- Andrew makes the calls on content, tools, order of work and what goes live. Where a choice is open, ask him a Gatekeeper question; don't decide it yourself.
- A template he shares is there to take its ideas, its thought process and its visualisation. Build on them; don't replace them with your own approach.
- Nothing goes on LinkedIn while the work behind it isn't ready. New published content waits in a pull request until he has seen it and merged it.

## Professional standard, no shortcuts (Andrew, 13 Dec 2026, applies to every Afritech repo)
In his words: "we're running a professional outfit here and not a unit in the hood so the standards that have been set and systems that we have developed cannot be ignored, sidestepped or can hallucinations etc be allowed out ... if Claude can't make it then ask Gemini or ChatGPT to do it and send it rather than doing a 3/10 pdf carousel for my LinkedIn pages."
- **Standards and systems are followed, never sidestepped:** every rule, skill, template and check already set applies in full. If one can't be met, stop and say so; don't ship around it.
- **No hallucinations go out:** every fact, number, name and claim comes from a checked source. Anything unconfirmed stays out.
- **Below standard never ships:** if Claude can't make a deliverable to the set standard (for example a LinkedIn PDF carousel to Andrew's template), the work goes to Gemini or ChatGPT and their result is sent instead of a weak one.
