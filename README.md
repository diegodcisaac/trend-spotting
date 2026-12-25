![trend-spotting](assets/banner.png)

# Trend Spotting

**Leitura cultural e varredura de tendências que terminam em algo que a marca pode dizer, com fonte e data.**

Uma skill para agentes de IA (Claude Code, Claude e outros compatíveis com o formato [Agent Skills](https://agentskills.io)), feita para quem trabalha com estratégia e planejamento de comunicação. Em português.

Uma skill é uma pasta de instruções que o agente lê quando o assunto pede, e que ensina a ele um método de trabalho.

[English version](README.en.md)

## O que esta skill faz

Relatório de tendências descreve o ambiente e raramente dá à marca algo a dizer. Esta skill separa as duas coisas, cada uma em um modo de uso:

- **Tensão cultural:** escreve o que a categoria inteira repete, levanta o que mudou na vida do público, dá nome à contradição que ele vive e entrega tensões no formato "X, mas Y". Cada tensão passa por cinco critérios e três testes de armadilha (rasa, apropriativa, saturada).
- **Varredura:** rastreia sinais emergentes com os roteiros de análise de ambiente STEEP, PESTEL ou TAPESTRY, e classifica cada tendência por maturidade, força do sinal, impacto e horizonte.

Tudo o que a skill afirma sobre o mundo leva fonte e data. Sem ferramenta de busca, ela trabalha com o material que você der e marca o resto como hipótese.

Leia a skill inteira em [`skills/trend-spotting/SKILL.md`](skills/trend-spotting/SKILL.md).

## Veja funcionando

A leitura cultural da **Quintal**, uma assinatura fictícia de refeições congeladas: o que a categoria repete em uma frase, três mudanças na vida do público, três tensões testadas e uma aprovada.

[Abrir o exemplo](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md)

A Quintal não existe. Todos os números, falas e concorrentes do caso foram inventados.

## Instalação

### Claude Code

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

### Qualquer agente compatível, com `npx skills`

```bash
npx skills add diegodcisaac/trend-spotting
```

### Manual

```bash
git clone https://github.com/diegodcisaac/trend-spotting.git
cp -R trend-spotting/skills/trend-spotting ~/.claude/skills/
```

No aplicativo Claude, compacte a pasta `skills/trend-spotting` em um arquivo `.zip` (a pasta inteira, e não só os arquivos de dentro) e envie como skill personalizada. O caminho do menu muda conforme a versão: veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Como usar

Fale normalmente. A skill entra quando o assunto pede:

- "Faça a leitura cultural desta categoria e me traga as tensões."
- "O que os líderes desta categoria estão repetindo?"
- "Mapeie as tendências que afetam este setor nos próximos três anos."

## O que esta skill não faz

- **Não inventa evidência.** Sem busca, marca como hipótese o que vier só de conhecimento geral.
- **Não entrega lista de tendências quando o pedido era tensão.** Documento que só lista tendências não é aceito como entrega pela própria skill.
- **Não escreve insight nem campanha.** Para na tensão aprovada.

## Faz parte de um pacote

Esta skill é uma das quatro do pacote [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills), que vai do briefing ao insight: `problem-framing`, `trend-spotting`, `tension-mining` e `four-points`. Ela funciona sozinha. Com o pacote, cada skill lê o documento da anterior.

Se você instalar o pacote, não precisa deste repositório: a skill já vem nele, igual.

Este repositório é uma cópia gerada a partir do pacote. Correções e sugestões entram por lá: [abra uma issue no pacote](https://github.com/diegodcisaac/estrategia-skills/issues).

## Créditos

A lista do que é de cada autor e do que é formulação própria está em [CREDITOS.md](CREDITOS.md).

## Autor

Feito por [Diego Isaac](https://github.com/diegodcisaac), estrategista de comunicação.

## Licença

[MIT](LICENSE). Use, adapte e distribua, mantendo o aviso de autoria.
