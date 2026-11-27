# Adapters and installation principles

This is a portable Markdown skill, not a universal installation package. AI products change their import workflows and supported instruction formats. Use the product's current documentation and place `SKILL.md` or the generic prompt in the appropriate project instructions, workspace knowledge, custom assistant, or prompt configuration when supported.

- **Claude Code:** add the skill/instructions where the current Claude Code documentation says project or personal skills are discovered.
- **Cursor:** add relevant instructions through the current project rules or supported instruction mechanism.
- **Custom GPTs:** include the guidance in the GPT's instructions or knowledge, subject to current product limits.
- **Gemini Gems:** include it in the Gem instructions where supported.
- **GitHub Copilot:** add it to repository or editor instructions using the currently supported mechanism.
- **Other assistants:** use `generic-prompt.md` or adapt `SKILL.md` to their documented instruction interface.

Keep the skill content intact when possible, review platform limits, and test behavior with representative content. Installing instructions can guide a model but cannot force it to follow them or guarantee identical behavior across tools.
