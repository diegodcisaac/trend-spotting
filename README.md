<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Trend Spotting e a frase: A IA diferencia a moda passageira da mudança cultural e recomenda o que fazer. À direita, a ursa Chocolat em cena">
</picture>

# Trend Spotting

**Diferencie uma moda passageira de uma mudança cultural e decida se a sua marca deve participar, adaptar ou deixar passar.**

[English version](README.en.md)

Uma tendência reúne duas camadas. A moda é a forma: um áudio, uma brincadeira, uma cor. A mudança é o que essa forma revela sobre a vida das pessoas. A forma passa rápido, e a mudança pode orientar a marca por muito tempo.

Esta skill, um pacote de instruções para agentes de IA, pesquisa o assunto, separa as duas camadas e recomenda uma ação. A decisão é sua.

## Exemplo

O dono de um pet shop de bairro pergunta se deve gravar o vídeo do cachorro "dando entrevista". O caso é fictício.

> **IA:** O que os seus clientes mais pedem ou comentam quando deixam o cachorro aí?
>
> **Ele:** Foto. Todo dia alguém me manda mensagem, "e aí, como ele está?".

A recomendação foi descartar a piada e enviar um "boletim do dia" de cada cachorro depois do banho. Leia a [resposta completa](skills/trend-spotting/exemplos/petshop-trend.md).

## Entregas

![Chocolat rega uma árvore pequena enquanto balões coloridos vão embora](assets/chocolat-cena.jpg)

| Pergunta | Resposta |
| --- | --- |
| Devo participar desta trend? | Participar, adaptar ou deixar passar, com o motivo e uma ideia para testar |
| Como diferenciar o meu discurso? | O que o mercado repete e uma contradição que o seu público vive, com a evidência. Veja um [exemplo completo](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md), de uma marca fictícia |
| O que vai mudar no setor? | De três a cinco mudanças em ordem de prioridade e o que fazer agora |

Em todas, a IA informa a fonte, a data e o que ainda é suposição.

## Como usar

Descreva o assunto à IA ou adapte um destes pedidos:

- "Vale a pena a minha marca entrar nessa trend?"
- "Todo mundo do meu mercado fala igual. O que eu posso dizer de diferente?"
- "O que está mudando no meu setor e o que eu faço com isso?"

## Limites

- **A pesquisa depende do acesso à busca.** Sem ela, a skill usa o material enviado e marca o restante como "a verificar".
- **Previsões são tratadas como suposições.**
- **A análise termina na recomendação do que dizer.** A campanha é uma etapa posterior.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `trend-spotting`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e faça a pergunta.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/trend-spotting -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Pacote Estratégia Skills

Esta skill também integra o [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills), com outras três que conduzem do problema à estratégia. Quem instala o pacote não precisa deste repositório.

Este repositório é uma cópia. Envie correções e sugestões [pelo pacote](https://github.com/diegodcisaac/estrategia-skills/issues).

## Créditos

A leitura cultural parte de ideias de Douglas Holt e Douglas Cameron. O arquivo [CREDITOS.md](CREDITOS.md) indica a contribuição de cada autor.

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
