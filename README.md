# Joshua Izzard: what I build

I am Joshua Izzard. I build developer tools for AI coding agents, and software products that each fix one hard problem. This page lists my work that is public today.

**Built with Grok (xAI) and Claude (Anthropic).** Both write code and research on every project below.

## Developer tools, open source

- **[TermDeck](https://github.com/jhizzard/termdeck)** is a browser terminal multiplexer that runs many AI coding agents side by side: Grok, Claude Code, Codex and Gemini in one deck. It is on npm as `@jhizzard/termdeck`.
- **[Mnestra](https://github.com/jhizzard/mnestra)** is a persistent memory server for AI coding agents. Every model in the deck reads and writes the same memory. It is on npm as `@jhizzard/mnestra`.
- **[Rumen](https://github.com/jhizzard/rumen)** is an async learning layer that runs on top of a vector memory store. It is on npm as `@jhizzard/rumen`.

## Platforms

- **[Forecede](https://forecede.com)** is the production pre-FNOL system that I built. It is the foundation for the technology of the Vector platform.
- **[VS Risk](https://vsrisk.co)** is the risk desk that runs on Forecede.

## Products

- **[Grade Your Mail](https://gradeyourmail.com)** is an email deliverability check. It finds why a company's mail lands in spam.
- **[Nonprofit Standing](https://nonprofitstanding.com)** is a standing check for nonprofits.
- **[Allotra](https://allotra.app)** is scheduling done for you.
- **[AI Answer Tracking](https://ai-answer-tracking.vercel.app)** tracks what AI answer engines say about a business.
- **[Hearth Court](https://hearthcourt.com)** is an online store for gas, electric and wood fireplaces.

## How I build, and where Grok works

I run several models at once, side by side in TermDeck.

- **Grok** carries the volume work through the Grok CLI and a team of Grok bots: research, drafts, search and visibility work, and product ideas. Grok also audits the code that other models write in my build sprints.
- **Claude** runs the build lanes and the orchestration through Claude Code.
- **Codex and Gemini** build and audit beside them.

All of them share one memory through Mnestra, and Rumen learns from their sessions.

My own site is [joshuaizzard.com](https://joshuaizzard.com).
