---
name: titulo-futebol
description: Escreve títulos para Shorts (YouTube) e vídeos curtos de futebol do Danilo, usando os dados reais do canal separados por tema (Brasileirão, Bola de Ouro, Real Madrid, Barça, Seleção, São Paulo). Use depois que um roteiro da skill roteiro-futebol for aprovado, ou sozinha quando pedirem título, nome do vídeo ou para reescrever um título. Entrega 5 opções com abordagens diferentes e recomenda uma com base no que já funcionou no tema.
---

# Título de Shorts de futebol

O título do Shorts não decide se a pessoa para no feed (quem decide é o começo do vídeo). Ele decide **se o vídeo parece ter uma opinião**, e no canal isso pesa em % assistido, comentário e inscrito. Os números estão em `referencias/youtube-dez2026.md`, separados por tema. Leia antes de escrever.

## Processo

1. **Pegue a tese.** Se veio da skill `roteiro-futebol`, use a tese e o roteiro aprovados que já estão na conversa. Se não, pergunte qual é a opinião do criador sobre o vídeo. Não invente opinião.
2. **Identifique o tema** na tabela de `referencias/youtube-dez2026.md`. Se o assunto não está lá (ex.: Flamengo), use o tema mais próximo (Brasileirão) e avise que é aproximação.
3. **Veja o que funcionou e o que falhou naquele tema** e escreva os 5 títulos puxando para o padrão que funcionou.
4. **Recomende um** e diga em uma linha por quê, citando o dado.

## Regras

1. **Lado no título.** Primeira pessoa ("Meu...", "Pra mim...", "Sou do Barça e...") ou uma tese afirmada. No canal, título em 1ª pessoa teve mediana de 2,15× as views do Short médio e 58% assistido. O público comenta para brigar com a opinião, então ela precisa estar ali.
2. **Nome concreto.** Jogador, técnico, clube, competição. Nada de "o garoto", "esse jogador", "o sinal", "ninguém tá vendo". Mistério sem nome foi dos piores do canal ("O sinal que a CBF não tá vendo": 1 inscrito em 2.496 views). Se o protagonista ainda é pouco conhecido (técnico novo, garoto da base, contratação de fora), cite também o clube: "o Papa" sozinho não diz nada para quem rola o feed.
3. **Pergunta só com aposta concreta.** "Era pra vermelho?" e "O Neymar vai salvar o Santos?" funcionaram porque têm um lance ou uma aposta. Pergunta genérica ("X virou dono do time?", "X é titular?") teve 41% assistido, o pior grupo.
4. **Padrão que mais aparece nas boas versões:** nome + fato ou lado + virada curta. Ex.: "Só um técnico ganhou do Flick 3 vezes. E não é o do Real".
5. **Curto.** Uma frase, cabe numa linha de celular (até cerca de 60 caracteres). Se precisar de duas frases, a segunda é a virada.
6. **Fiel ao vídeo.** O título não promete o que o roteiro não entrega e não traz fato novo sem checar. Pode ser diferente do texto na tela: a tela pode perguntar, o título toma lado.
7. **Caixa alta:** no máximo uma palavra. Não há dado de que ajude ("SALVAR" foi bem, "VAZAR" e "DONO" foram mal).
8. **Não copiar títulos de outros criadores.**

## Formato de saída

```
TEMA: <tema da tabela> (<o que o dado diz desse tema, em uma linha>)

TÍTULOS
1. (<abordagem>) ...
2. (<abordagem>) ...
3. (<abordagem>) ...
4. (<abordagem>) ...
5. (<abordagem>) ...

RECOMENDADO: <número>, porque <dado que sustenta>
```

Abordagens possíveis: 1ª pessoa, tese, veredito, contraste, número, aposta (pergunta com lado), reação ("olha o que fulano falou").

Depois que o criador escolher, mande o título num bloco de código para copiar. Se o roteiro estiver salvo em `roteiros/`, registre o título escolhido no arquivo, na seção de metadados.

## Manter os dados vivos

Os dados são de um Raio-X de dezembro de 2026, com poucos vídeos por grupo: são indícios, não leis. Quando o criador trouxer números de um vídeo novo, anote o título e o resultado em `roteiros/`. Quando vier um Raio-X novo, atualize `referencias/youtube-dez2026.md` (ou crie um arquivo do novo período) e revise as regras que mudarem.
