<!--
  ██▄  ▄██  █████▄
  ██ ▀▀ ██  ██▄▄█▀
  ██    ██  ██  ██

  Hello to the person who opened the source.

  The inside of the R is drawn from this line of the README.
  M39 31 L39 70 L65 70 C80 70 87 63 87 50 C87 37 80 31 65 31 Z

  The three 87s line up the right edge and its two handles.
  Moving them to 92 and rebuilding makes the opening wider.
  The lens and the lettering both use this path.
-->

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="./artwork/grass-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./artwork/grass-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./artwork/grass-dark.svg">
  <img src="./artwork/grass.svg" width="100%" alt="Matt Revell, software engineer in London. A lens moves over the lettering, revealing the curves underneath.">
</picture>

Hi, I’m Matt. I work on the Web Platform team at **Algolia**, where I look after [algolia.com](https://www.algolia.com/) (frontend, backend, infra, the lot).

<details>
<summary><strong>Take the R apart</strong></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./artwork/grass-dark-r.svg">
  <img src="./artwork/grass-r.svg" width="100%" alt="The R as a set of points, two closed paths and a finished letter.">
</picture>

The squares sit on the outline. The little circles tell the curves which way to bend. Both the finished letter and the drawing under the lens come from the same handful of numbers.

The inside of the R is hiding in the first few lines of this README’s source.

</details>

**Frontend** · `TypeScript` `React` `Next.js` `Tailwind CSS` `Storybook`<br>
**Platform** · `Node.js` `Hono` `Sanity` `Cloudflare Workers` `Vercel`<br>
**Tooling** · `pnpm` `Turborepo` `Vitest` `Playwright` `GitHub Actions`<br>
**Terminal** · `Git` `GitHub CLI` `tmux` `Rex`<br>
**Agents** · `Amp` `Antigravity` `Claude Code` `Codex` `Grok Build`

I think I have as much fun tinkering with AI agents as I do building things with them. I keep [my skills](https://github.com/MPRevell/skills) in one repo and connect tools over MCP so I can try a new harness without starting from scratch. I’m loving [Rex](https://www.superlogical.com/rex) for running a few agents side by side.

<details>
<summary><strong>Why I make agents count blank lines</strong></summary>

I use [a tiny Python script](https://github.com/MPRevell/skills/tree/main/evals/cli-lines) to compare versions of a skill. Give it a file with two blank lines and it counts zero. Its only test passes.

I keep the prompt, tools and time limit the same. Does the agent spot that `.strip()` removes both lines before the counter sees them, or does it rewrite a perfectly good function?

</details>

I’m very easily talked into a game of tennis (subtle colours, I know). If you’re in London, [give me a shout](mailto:mprevell97@gmail.com).
