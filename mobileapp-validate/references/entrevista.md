# Entrevista de contexto — o que o código não conta

> A skill lê o código primeiro e pergunta depois. O código mostra **o que existe**; a entrevista descobre **o que já foi tentado, o que dói e o que é filmável de verdade**. Sem essas respostas, o diagnóstico vira palpite bem escrito.

## Regra de ouro

**Nunca pergunte o que o código já respondeu.** Se `app/(tabs)/scan.tsx` existe, você não pergunta "o produto tem scanner?" — você pergunta "o scan devolve o resultado na mesma tela ou navega para outra?". Cada pergunta feita à toa gasta a paciência do usuário e faz a skill parecer que não leu nada.

## Protocolo

1. **Leia primeiro.** Código, README, screenshots, `package.json`, rotas/telas, textos de UI. Monte uma lista de features com a fonte de cada uma.
2. **Devolva o que você entendeu** em 3–6 linhas ("li o repo: vejo X, Y, Z; entendo que o gesto central é A") — isso deixa o usuário corrigir você antes de você errar o diagnóstico inteiro.
3. **Pergunte no máximo 4 por rodada**, numeradas, com opções sugeridas quando fizer sentido. Priorize os blocos abaixo pela ordem: Bloqueio > Momento-mágico > Histórico > Público > Restrições.
4. **Ofereça o atalho**: "se preferir, responde só a 1 e a 3 que eu sigo com suposições explícitas". Nunca trave o diagnóstico esperando resposta completa — se o usuário não responder, siga marcando cada suposição com ⚠️ *suposição não confirmada*.
5. **Registre as respostas** no corpo do diagnóstico como fonte ("segundo você, o export existe mas não tem logo").

## Bloco 1 — Bloqueio (sempre pergunte pelo menos uma daqui)

- Qual é a coisa que você quer decidir hoje: se a ideia presta, o que construir primeiro, ou o que gravar essa semana?
- O que já travou antes? (nunca postei / postei e não performou / performou e não converteu)
- Existe deadline, lançamento ou dinheiro queimando que muda a prioridade?

## Bloco 2 — Momento-mágico (o que vira vídeo)

- Se você só pudesse mostrar **uma tela** do produto para um estranho, qual seria?
- Descreva o caminho até ela em cliques: quantos toques do zero até o resultado aparecer? Tem login/cadastro no meio?
- O resultado aparece **na mesma tela** do input ou em outra?
- O estado "antes" continua visível/recuperável depois do uso, ou some? (decide se o mecanismo 1 e o 11 são possíveis)
- O que o usuário faria com o resultado — dá para exportar/printar em um toque?

## Bloco 3 — Histórico e números (calibra o realismo)

- Já postou alguma coisa? Quantos vídeos, em quantas contas, em quanto tempo?
- Qual o melhor vídeo até hoje (views) e o que ele mostrava?
- Views → instalações/signups: você tem esse número? (é o que separa ThemePack de Manifest)
- Tem alguém dentro do produto hoje? Retenção D7/D30, ainda que grosseira?
- Já rodou anúncio pago ou influencer? Com que resultado?

## Bloco 4 — Público e emoção (P5)

- Quem é a pessoa específica que sofre com isso? (idade, contexto, momento da vida — "todo mundo" é resposta inválida)
- Que sentimento o produto resolve numa frase? (não a feature — o sentimento)
- Qual dos 4 arquétipos soa verdadeiro para o seu público: vantagem secreta, pertencimento, raiva justa, rebeldia?
- Existe um **cenário de maior consequência** onde o produto é usado (entrevista, apresentação, prova, consulta, negociação)? — decide se o mecanismo 10 se aplica.

## Bloco 5 — Restrições (evita recomendar o impossível)

- Você aparece na câmera ou faceless obrigatório?
- Quanto tempo por semana você tem para gravar/postar? Tem alguém te ajudando?
- Tem orçamento para influencer/edição, ou é zero?
- Existe restrição de categoria (saúde, finanças, dados sensíveis, política de loja) que limite o que dá para mostrar na tela?
- Plataforma-alvo: TikTok, Reels, Shorts, LinkedIn, X? Já tem contas criadas?

## Perguntas por modo (a mais valiosa de cada)

| Modo | Pergunta que mais muda o diagnóstico |
|---|---|
| `idea` | "Me descreve o vídeo que você imagina fazendo — cena a cena." (se ele descreve algo que qualquer app faria, I1 = 0 na hora) |
| `product` | "Qual tela você mostraria para um estranho, e o antes ainda existe depois do uso?" |
| `growth` | "Quantos vídeos você postou no último mês e quantos formatos diferentes eram?" (P2 + P7 numa pergunta só) |
| `funnel` | "Quem vem do vídeo consegue reproduzir o que viu antes de qualquer cadastro?" |
| `case` | "O que exatamente você quer roubar desse case: o formato, o hook ou a feature?" |
| `full` | Uma de cada bloco 1, 2 e 3 — nunca mais de 4 na primeira rodada. |

## Quando NÃO entrevistar

- O usuário colou um briefing completo e a pergunta seria redundante → siga e marque suposições.
- O usuário pediu explicitamente "sem perguntas, me dá o diagnóstico" → entregue com uma seção curta "o que assumi" no lugar das perguntas.
- Modo `case` sobre um produto de terceiros → o objeto da análise não é o usuário; pergunte apenas o que ele quer transferir.
