# Trend Spotting

**Cultural reading and trend scanning that end in something the brand can say, with source and date.**

A skill for AI agents (Claude Code, Claude, and others that support the [Agent Skills](https://agentskills.io) format), made for communication strategists and planners.

A skill is a folder of instructions that the agent reads when the subject calls for it, and that teaches it a working method.

[Versão em português](README.md)

> **Language note.** The skill is written in Brazilian Portuguese, and so are its outputs by default. The agent will follow it in any language, but the instructions and the example are in Portuguese.

## What it does

Trend reports describe the environment and rarely give a brand something to say. This skill separates the two, each in its own mode. In cultural tension mode, it writes down what the whole category repeats, maps what changed in people's lives, names the contradiction they live, and delivers tensions in the form "X, but Y", each tested against five criteria and three traps. In scanning mode, it tracks emerging signals with the STEEP, PESTEL or TAPESTRY environment analysis frameworks and classifies each trend by maturity, signal strength, impact and horizon.

Read the full skill in [`skills/trend-spotting/SKILL.md`](skills/trend-spotting/SKILL.md), and a complete output for a fictional brand in [the example](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md).

## Installation

Claude Code:

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

Any compatible agent:

```bash
npx skills add diegodcisaac/trend-spotting
```

## Part of a package

This skill is one of the four in [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills), which goes from brief to insight. It works on its own. If you install the package, you do not need this repository. This repository is a copy generated from the package, and fixes come in through [the package's issues](https://github.com/diegodcisaac/estrategia-skills/issues).

## Credits and license

Credits are in [CREDITOS.md](CREDITOS.md) (in Portuguese). Made by [Diego Isaac](https://github.com/diegodcisaac). [MIT](LICENSE).
