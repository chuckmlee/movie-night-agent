# CLAUDE.md

@AGENTS.md

## Reference repos (read, don't vendor)

When a task fits one of these, look there before inventing a setup:

- [anthropics/claude-code-playground](https://github.com/anthropics/claude-code-playground): real hooks, CLAUDE.md files and settings from Anthropic DevRel. Copy a pattern, not the whole thing.
- [anthropics/skills](https://github.com/anthropics/skills): official Agent Skills (pdf, docx, xlsx, pptx, frontend design). Registered below as `anthropic-agent-skills`.
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official): the curated plugin directory. Built into Claude Code as `claude-plugins-official`.
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins): plugins for sales, marketing, finance, legal, product. Registered below.
- [anthropics/launch-your-agent](https://github.com/anthropics/launch-your-agent): skill that takes an idea to a live Claude Managed Agent. Clone it separately and run `/launch-your-agent` there.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts): starter apps to clone when beginning something new.
- [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial): the prompting course; use it as the reference for prompt structure.

Plugins and marketplaces are set in `.claude/settings.json`. Claude Code asks you to trust the folder the first time, then offers to install the enabled plugins.
