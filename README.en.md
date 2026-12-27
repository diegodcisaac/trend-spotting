<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Trend Spotting and the line: Your AI separates a passing fad from a real change in people’s lives. On the right, Chocolat the bear at work">
</picture>

# Trend Spotting

**Is that trend worth joining? Find out with your AI what is changing in people's lives and what your brand can use.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese.

## What it does

![Chocolat waters a young tree while colorful balloons float away](assets/chocolat-cena.jpg)

The AI researches, separates a passing fad from a real change and suggests what to do. You decide. It answers three kinds of question:

- **Should I join this trend?** Join, adapt or skip, with the reason.
- **What can I say that others don't?** What the market repeats and a contradiction people live, with the proof.
- **What is changing in my field?** Three to five changes in order of priority.

Every answer shows the source, the date and what is still an assumption. See [a short invented case](skills/trend-spotting/exemplos/petshop-trend.md) (in Portuguese) or read [the skill](skills/trend-spotting/SKILL.md).

## Installation

In Claude Code:

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/trend-spotting -g
```

In the Claude app, compress the `skills/trend-spotting` folder and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Part of a package

This skill also comes with [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills). Please open issues and suggestions there, since this repository is a copy.

## Credits and license

The cultural reading builds on ideas by Douglas Holt and Douglas Cameron. Details in [CREDITOS.md](CREDITOS.md) (in Portuguese). Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
