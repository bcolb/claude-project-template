# Claude Project Starter Templates

A minimal set of markdown files for setting up a Claude.ai Project with rich, persistent context. Upload these to your project's knowledge base to give Claude consistent, high-quality context across every conversation.

---

## Files

### `CONTEXT.md`
Describes the project itself — what it is, why it exists, current status, tech stack, and key constraints. This is the first file Claude needs to understand the scope and background of your work.

### `PERSONA.md`
Describes you — your role, experience level, goals, and what good output looks like to you. Helps Claude calibrate the depth, tone, and assumptions in its responses.

### `INSTRUCTIONS.md`
Defines how Claude should behave in this project — what tasks it will handle, how to format responses, when to ask clarifying questions, and hard rules for what to always or never do.

### `STYLE.md`
Sets tone, voice, and formatting preferences for both writing and code. Include examples of outputs you like to help Claude match your standard.

---

## Usage

0. (Optional) Clone or fork this repo to create and track your own new project/template in git
1. Copy all four files into your project folder
2. Fill in the sections relevant to your project (you don't need to complete every field)
3. Upload the files to your Claude.ai Project knowledge base
4. Add or update a `Project Instructions` note in your Claude project settings with a brief summary pointing Claude to these files

> **Tip:** Start with `CONTEXT.md` and `PERSONA.md` — those two alone will meaningfully improve Claude's responses. Fill in the others incrementally as you learn what works.

---

## Best Practices

- **Keep files concise.** Aim for under 200 lines each. Claude responds better to specific, scannable instructions than long prose.
- **Be specific over general.** "Use 2-space indentation" is more useful than "format code properly."
- **Treat them as living documents.** When Claude produces something you love or hate, add the lesson to the relevant file.
- **Don't over-fill.** An honest half-filled file beats a comprehensive one written just to fill space.

---

## Further Reading

- [Anthropic Claude Documentation](https://docs.claude.com)
- [Claude 101 Course](https://anthropic.skilljar.com/claude-101)
- [4D Framework for AI Fluency](https://www.anthropic.com) — Delegation, Description, Discernment, Diligence

## License

MIT

## Author

Brice Colbert