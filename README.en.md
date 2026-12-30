<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Trend Spotting and the line: The AI tells fads from cultural shifts and recommends what to do. On the right, Chocolat the bear at work">
</picture>

# Trend Spotting

**Tell a passing fad from a cultural shift and decide whether your brand should join, adapt or let it pass.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese.

A trend brings together two layers. The fad is the form: an audio clip, a joke, a color. The shift is what that form reveals about people's lives. The form passes quickly, and the shift can guide the brand for a long time.

This skill, a package of instructions for AI agents, researches the subject, separates the two layers and recommends an action. The decision is yours.

## Example

The owner of a neighborhood pet shop asks whether to record the video of the dog "giving an interview". The case is fictional.

> **AI:** What do your customers ask for or mention most when they leave their dog there?
>
> **Owner:** Photos. Every day someone messages me, "so, how is he doing?".

The recommendation was to drop the joke and send a "bulletin of the day" about each dog after the bath. Read the [full answer](skills/trend-spotting/exemplos/petshop-trend.md) (in Portuguese).

## Deliverables

![Chocolat waters a young tree while colorful balloons float away](assets/chocolat-cena.jpg)

| Question | Answer |
| --- | --- |
| Should I join this trend? | Join, adapt or let it pass, with the reason and an idea to test |
| How can I differentiate my message? | What the market repeats and a contradiction your audience lives with, with the evidence. See a [full example](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md) (in Portuguese), about a fictional brand |
| What will change in the sector? | Three to five changes in order of priority and what to do now |

In all of them, the AI states the source, the date and what is still an assumption.

## How to use it

Describe the subject to the AI or adapt one of these requests:

- "Is it worth it for my brand to join this trend?"
- "Everyone in my market says the same thing. What can I say that is different?"
- "What is changing in my sector, and what do I do about it?"

## Limits

- **The research depends on access to search.** Without it, the skill uses the material you sent and marks the rest as "to be verified".
- **Predictions are treated as assumptions.**
- **The analysis ends with the recommendation of what to say.** The campaign is a later stage.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/trend-spotting), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `trend-spotting` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and ask your question.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/trend-spotting -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## The Estratégia Skills package

This skill is also part of [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills), with three others that lead from the problem to the strategy. If you install the package, you do not need this repository.

This repository is a copy. Send corrections and suggestions [through the package](https://github.com/diegodcisaac/estrategia-skills/issues).

## Credits

The cultural reading starts from ideas by Douglas Holt and Douglas Cameron. [CREDITOS.md](CREDITOS.md) (in Portuguese) indicates each author's contribution.

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
