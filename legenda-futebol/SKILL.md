---
name: legenda-futebol
description: Escreve a legenda do post, o comentário para fixar e as hashtags de vídeos e posts de futebol do Danilo (DanilosOficial). Use depois que um roteiro da skill roteiro-futebol for aprovado, ou sozinha quando pedirem legenda, descrição, caption, comentário fixado ou hashtags para Reels, Shorts, TikTok, cortes, memes ou fotos de futebol. O objetivo é gerar comentário e compartilhamento, que é onde os vídeos dele estão mais fracos.
---

# Legenda de post de futebol

O roteiro segura a atenção. A legenda tem outro trabalho: **fazer a pessoa comentar e mandar o vídeo pra alguém.** No primeiro vídeo medido (Palmeiras, dez/2026), o começo foi melhor que a média do perfil, mas comentários (0,5%) e compartilhamentos (0,1%) ficaram abaixo. É isso que esta skill tenta corrigir.

## Antes de escrever

1. **Pegue a tese.** Se veio da skill `roteiro-futebol`, use a tese e o roteiro aprovados que já estão na conversa. Se não, pergunte qual é a opinião do criador sobre o post. Não invente opinião.
2. **Identifique quem vai se mexer.** Que torcida vai querer discordar? Quem receberia esse vídeo de um amigo? A resposta define a pergunta e o gatilho de compartilhamento.
3. **Leia `../roteiro-futebol/referencias/voz.md`** se ainda não estiver na conversa. A legenda tem a mesma voz do vídeo.

## Regras

1. **A primeira linha é tudo.** Só ela aparece antes do "mais". Até cerca de 60 caracteres, para não ser cortada na tela do Reels. Ela precisa funcionar sozinha: pergunta que divide ou afirmação que provoca.
2. **Não repita o roteiro.** Quem leu a legenda já viu o vídeo. Traga a tese em outras palavras ou um ângulo que ficou de fora.
3. **Corpo curto.** De 2 a 4 linhas depois da primeira, com linha em branco entre elas. Pode ter um dado do roteiro (o mesmo, já checado) e a posição do criador ("pra mim...").
4. **Termine com uma pergunta fácil de responder.** Sim ou não, um nome, um placar, "acertou ou errou". Pergunta que exige parágrafo não recebe resposta.
5. **Gatilho de compartilhamento só quando fizer sentido.** Em tema de rivalidade ou de torcida: "manda pro teu amigo palmeirense que...". Em perfil ou notícia: "manda pra quem ainda não sabe quem é...". Uma linha, no máximo.
6. **Comentário para fixar:** uma segunda pergunta ou uma opinião curta do criador, diferente da pergunta da legenda. Serve para puxar as primeiras respostas e dar assunto para discussão.
7. **De 3 a 5 hashtags do assunto:** clube, jogador ou técnico, competição. Nada de #futebol #viral #fyp em lista longa.
8. **Emoji com moderação:** de 1 a 3 no total, só onde reforça o tom (😂 zoeira, 👀 polêmica, 🤔 dúvida).
9. **Uma legenda só para todas as plataformas** (Instagram, TikTok e YouTube Shorts). Não mande versão separada para o Instagram. Se o criador pedir "pro Instagram", diga que é a mesma já aprovada, sem reenviar. O `#shorts` vai só no título do Shorts, nunca na legenda.

## O que não fazer

- Não prometer no texto algo que o vídeo não entrega.
- Não pedir "comenta X que eu te mando Y" nem usar isca de engajamento falsa. O Instagram rebaixa esse tipo de post.
- Não ofender torcida nem pessoa. Provocar, sim. Humilhar, não.
- Não colocar fato novo sem checar. Se precisar de um dado que não está no roteiro, marque `[CHECAR]`.
- Não copiar legendas de outros criadores.

## Formato de saída

Mostre primeiro em texto normal para revisão, com 3 opções de primeira linha (abordagens diferentes: pergunta, provocação, número). Depois que o criador aprovar, entregue em **dois blocos de código**, para copiar com um toque: o primeiro com a legenda e as hashtags no fim (é o que vai no campo de legenda do post), o segundo só com o comentário para fixar.

Na revisão, use esta estrutura:

```
PRIMEIRA LINHA (3 opções)
1. (<abordagem>) ...
2. (<abordagem>) ...
3. (<abordagem>) ...

LEGENDA
<primeira linha escolhida>

<corpo>

<pergunta final>

<gatilho de compartilhamento, se houver>

COMENTÁRIO PARA FIXAR
...

HASHTAGS
#... #... #...
```

Se o roteiro estiver salvo em `roteiros/`, acrescente a legenda aprovada numa seção `## Legenda` do mesmo arquivo.

Se a legenda faz parte da sequência da skill `roteiro-futebol`, depois que ela for aprovada use a skill `titulo-futebol` para os títulos.
