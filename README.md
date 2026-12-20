# Tabloid Headline Writer

Turn a link, game recap, story, or event into a classic tabloid-style newspaper clipping. The agent asks for your newspaper's name, chooses one headline, verifies the facts, and generates a square graphic with a short article and sidebar.

## Preview gallery

These generated examples are based on December 2026 AI announcements. The mastheads are fictional.

| Light newsprint | Dark newsprint |
| --- | --- |
| [![GPT-6.3 Astra example](assets/layout_light.jpg)](assets/layout_light.jpg) | [![Gemini Titanium example](assets/layout_dark.jpg)](assets/layout_dark.jpg) |

[![Cryptography example](examples/cryptography.jpg)](examples/cryptography.jpg)

## Use the skill

Copy the entire `tabloid-headline-writer` folder (including `assets`) into your agent's skills directory, or import it as a custom skill if your host supports that workflow. For Codex, the user-level skills directory is usually `~/.codex/skills` (or `$CODEX_HOME/skills`). An image-generation capability is needed for the final clipping. Web access is needed for current stories or article URLs.

For Codex, you can install directly with Git:

```bash
git clone https://github.com/alt-Link/tabloid-headline-writer.git "${CODEX_HOME:-$HOME/.codex}/skills/tabloid-headline-writer"
```

Example conversation:

> Turn this story into a New York tabloid clipping: https://openai.com/index/introducing-gpt-6-3-astra/
>
> **Agent:** What should the newspaper be called?
>
> The AI Ledger

Request dark mode for a black-and-cream version. Follow up with another article to reuse the same newspaper name.

## Sources for the gallery

- [OpenAI — Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- [Google — Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [Anthropic — Joint statement on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)

The clippings are illustrative outputs with original headline copy. They are not official newspaper front pages or endorsements.
