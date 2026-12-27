<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Trend Spotting e a frase: A IA separa a moda passageira do que mudou de verdade na vida das pessoas. À direita, a ursa Chocolat em cena">
</picture>

# Trend Spotting

**Vale entrar nessa trend? Descubra com a IA o que está mudando na vida das pessoas e o que disso serve para a sua marca.**

[English version](README.en.md)

Tendência não falta. O difícil é saber qual delas tem a ver com você. Com esta skill, a IA pesquisa, separa o que é moda passageira do que mudou de verdade e sugere o que fazer. Você decide.

## Veja funcionando

O dono de um pet shop de bairro pergunta se deve fazer o vídeo do cachorro "dando entrevista". O caso é inventado.

> **IA:** O que os seus clientes mais pedem ou comentam quando deixam o cachorro aí?
>
> **Ele:** Foto. Todo dia alguém me manda mensagem, "e aí, como ele está?".

A sugestão foi deixar a piada de lado e mandar um "boletim do dia" de cada cachorro depois do banho. [Leia a resposta inteira](skills/trend-spotting/exemplos/petshop-trend.md).

## Experimente

Copie um destes e complete com o seu assunto:

- "Vale a pena a minha marca entrar nessa trend?"
- "Todo mundo do meu mercado fala igual. O que eu posso dizer de diferente?"
- "O que está mudando no meu setor e o que eu faço com isso?"

## O que você recebe

![Chocolat rega uma árvore pequena enquanto balões coloridos vão embora](assets/chocolat-cena.jpg)

| Sua pergunta | Resposta |
| --- | --- |
| Entro nessa trend? | Entrar, adaptar ou deixar passar, com o motivo e uma ideia para testar |
| O que eu digo de diferente? | O que o mercado repete e uma contradição que o seu público vive, com a prova. Veja um [exemplo completo](skills/trend-spotting/exemplos/quintal-02-leitura-cultural.md), de uma marca inventada |
| O que vai mudar? | De três a cinco mudanças em ordem de prioridade, e o que fazer agora |

Em todas, a IA mostra a fonte, a data e o que ainda é suposição.

## O que ela não faz

- **Não inventa dado.** Sem acesso à busca, trabalha com o que você enviar e marca o resto como "a verificar".
- **Não adivinha o futuro.** Previsão vem marcada como suposição.
- **Não escreve a campanha.** Ela para na sugestão do que dizer.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `trend-spotting` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e faça a sua pergunta.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/trend-spotting
/plugin install trend-spotting@trend-spotting
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/trend-spotting -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Faz parte de um pacote

Esta skill também vem no [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills), com outras três que ajudam a ir do problema à estratégia. Se você instalar o pacote, não precisa deste repositório.

Correções e sugestões entram [pelo pacote](https://github.com/diegodcisaac/estrategia-skills/issues), porque esta é uma cópia.

## Créditos

A leitura cultural parte de ideias de Douglas Holt e Douglas Cameron. O que é de cada autor está em [CREDITOS.md](CREDITOS.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
