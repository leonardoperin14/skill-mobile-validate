# Rubricas de avaliação

Cada critério cita o padrão do playbook (`P1`–`P7`) que o sustenta. Pontuação por critério: **0** (falha), **1** (parcial), **2** (atende). Nunca invente critérios sem âncora no playbook ou em um case nomeado de `cases.md` — se uma análise for extrapolação, marque com ⚠️ *extrapolação ancorada* e diga em qual padrão/case ela se apoia.

**No output, escreva os critérios em lista (não em tabela) e explique a âncora na primeira menção** — ex.: "P1 (o vídeo não pode existir sem o produto)".

## Tabela de equivalência — aplicando a rubrica a webapp/SaaS

O playbook foi escrito sobre apps mobile; os padrões transferem para web/SaaS (cases Notion, Gamma, PhotoAI). Ao avaliar um produto web, traduza os termos e avalie normalmente — **não recuse nem rebaixe notas só por ser web**:

| Termo mobile | Equivalente web/SaaS |
|---|---|
| Download | Signup / visita à landing |
| Busca na App Store pelo nome | Busca no Google pelo nome (mesmo mecanismo de P6: 90% procuram por conta própria) |
| Screen recording do app | Screen recording do browser/produto (Gamma faz exatamente isso) |
| App de consumo | Produto com usuário final identificável (prosumer conta; enterprise puro não) |
| Feature showy | Momento input→output filmável em <30s |
| Benchmark ThemePack (topo da régua) | Benchmark Gamma (topo da régua SaaS) |

Onde a analogia for genuinamente fraca (ex.: SaaS enterprise com ciclo de vendas longo), sinalize em UMA frase no critério afetado e siga avaliando os demais.

## Módulo IDEA — validar uma ideia de app (antes de construir)

| # | Critério | Âncora | Como avaliar |
|---|---|---|---|
| I1 | **Teste do flywheel**: é possível imaginar um vídeo que NÃO faz sentido sem o produto? | P1 | Peça ao usuário para descrever o vídeo típico. Se qualquer app poderia estar no lugar (caso Manifest: quotes motivacionais), nota 0. Se o vídeo é fisicamente impossível sem o app (caso ThemePack: customizando a tela ao vivo), nota 2. |
| I2 | **Demonstrável em screen recording**: o valor do produto aparece na tela? | P3 | Se sim → faceless viável → escala barata e infinita. Se o valor é invisível (ex.: "você se sente melhor"), nota 0-1. |
| I3 | **Categoria de confiança**: saúde, finanças ou relacionamentos? | P3 (exceção) | Não é desqualificação — mas exige creator-led/founder-led (caso Cerca), o que encarece e limita escala. Sinalize o custo. |
| I4 | **Empacotamento emocional**: qual sentimento o app resolve? | P5 | O usuário consegue nomear o sentimento em uma frase? Teste os 4 hooks (ver seção Hooks) — se nenhum encaixa naturalmente, nota 0. "People don't download apps. They download solutions to feelings." |
| I5 | **Velocidade de execução**: dá para lançar um MVP e testar 50 vídeos em semanas, não meses? | P7 | Ideias que exigem meses de build antes do primeiro vídeo perdem para o copycat que testa 100 vídeos/mês. |
| I6 | **Nome e logo memorizáveis**: alguém lembra o nome depois de UM vídeo? | P6 | 90% dos downloads vêm de busca direta — nome difícil de soletrar/lembrar mata a conversão fora do CTA. |
| I7 | **Diferenciação NÃO é o moat**: a ideia depende de ser "única"? | P7 | Se a defesa da ideia é "ninguém fez isso", alerte: "The playbooks are public. Nothing is proprietary." O moat é velocidade de aprendizado, não a ideia. |

**Veredito IDEA** (máx. 14): 12-14 = construa agora; 8-11 = redesenhe os pontos fracos antes de codar (especialmente I1 — "redesign the content until the answer is no"); 0-7 = a ideia tem problema de distribuição estrutural, não de produto.

## Módulo PRODUCT — auditar estrutura/features de um app existente

| # | Critério | Âncora | Como avaliar |
|---|---|---|---|
| E1 | **Features "showy"**: existe pelo menos uma feature desenhada para aparecer bem em vídeo? | P1 | "From day zero make your app for virality... making the features showy for social media it's even more [important]." Liste as features e classifique: filmável vs. invisível. |
| E2 | **Output compartilhável**: o app produz um artefato visual que demonstra valor em cada frame? | P1 | Benchmark: WayShot (before/after), Mob Kitchen (receita). Se o resultado de usar o app não é mostrável, o flywheel não gira. |
| E3 | **Momento de demo em <15s**: dá para mostrar o valor central do app em um clipe curto sem narração? | P1+P3 | Se precisa de explicação longa, não funciona em screen recording faceless. |
| E4 | **Logo distintiva e consistente**: o app tem identidade visual que pode aparecer igual em todos os vídeos/contas? | P6 | Benchmark: Tone AI, mesma logo em 16 contas, 381M views. |
| E5 | **Gatilho de "what app is this?"**: o uso do app em vídeo gera curiosidade sem CTA? | P6 | O comentário perguntando qual é o app vale mais que qualquer CTA. Se o app é genérico visualmente, ninguém pergunta. |
| E6 | **Loop social interno**: o app tem mecânica multiplayer/colaborativa que gera conteúdo naturalmente? | P1 (⚠️ extrapolação ancorada) | Caso Drawly (multiplayer drawing): o próprio uso gera o material do vídeo. Não é obrigatório, mas fecha o flywheel. |

**Veredito PRODUCT** (máx. 12): 10-12 = app pronto para o playbook; 6-9 = priorize construir 1 feature showy antes de investir em conteúdo; 0-5 = o app precisa de redesign orientado a viralidade — conteúdo agora seria queimar tempo (caso Manifest: 24.2M views → só 6K downloads/mês).

## Módulo GROWTH — sistema de viralização / plano de conteúdo

| # | Critério | Âncora | Como avaliar |
|---|---|---|---|
| G1 | **Um formato só**: existe UM formato definido, e ele já foi testado 50x antes de qualquer segundo formato? | P2 | "Find one format that works. Then do it 1,000 times." Se o plano tem 10 formatos, corte para 1. Máximo 3 formatos apenas se rodando múltiplos apps (caso Kaml, 9 apps / 3 formatos). |
| G2 | **Formato passa no teste do flywheel**: o formato escolhido não existe sem o produto? | P1 | Reaplique o teste de P1 ao formato, não só ao app. |
| G3 | **Decisão faceless vs. creator tomada corretamente** | P3 | Árvore: valor demonstrável em screen recording E não é saúde/finanças/relacionamento → faceless PRIMEIRO (Vent Now: faceless venceu 20x). Categoria de confiança → creator/founder-led (Cerca). |
| G4 | **Rede de contas**: quantas contas ativas? | P4 | 1 conta = aposta; 10 = estratégia; 50 = máquina. Cada conta é um bilhete na loteria do algoritmo. Só escale para 10+ DEPOIS do formato provado (Step 4). |
| G5 | **Ângulos diferentes por conta**: as contas atacam fatias diferentes do algoritmo? | P4 | "An account that posts study tips reaches a different slice than one posting productivity hacks." Contas clonadas idênticas desperdiçam bilhetes. |
| G6 | **Hooks emocionais, não features**: os roteiros vendem sentimento? | P5 | Classifique cada hook proposto em um dos 4 arquétipos (abaixo). Hook que lista features = nota 0. |
| G7 | **Zero CTA direto**: os vídeos NÃO pedem download? | P6 | "For organic content we NEVER put a straight CTA." Conversão via logo consistente + comentários + busca direta. |
| G8 | **Cadência de aprendizado**: quantos vídeos testados por mês? | P7 | "The founder who tests 100 videos this month while their competitor tests 10 will win every time." <30/mês em fase de teste = lento demais. |

**Veredito GROWTH** (máx. 16): 13-16 = máquina montada; 8-12 = corrija na ordem dos Steps 1-7 do playbook; 0-7 = o sistema atual é ruído — recomece pelo Step 1.

### Os 4 hooks emocionais (P5) — templates para gerar roteiros

| Arquétipo | Template | Emoção |
|---|---|---|
| Advantage Glitch | "They don't want you to know about this app." | Urgência + exclusividade |
| Community Callout | "If you're [identidade específica], you need this." | Pertencimento |
| Systemic Injustice | "They charge you $X for something this free app does better." | Raiva justa |
| Corporate Drama | "Big Tech doesn't want you using this." | Rebelião |

## Módulo FUNNEL — onboarding e pricing

⚠️ **Aviso no output (UMA frase, não mais)**: diga que o playbook não prescreve onboarding/pricing diretamente e que este módulo é extrapolação ancorada nos padrões. Depois avalie normalmente — não repita o aviso a cada critério.

| # | Critério | Âncora | Como avaliar |
|---|---|---|---|
| F1 | **Onboarding entrega o momento do vídeo primeiro**: quem baixou veio de um vídeo mostrando UMA coisa (o formato). A primeira sessão entrega essa coisa antes de qualquer cadastro/tour? | P1+P6 (⚠️) | 90% chegaram por busca direta após ver o vídeo — chegam querendo reproduzir o que viram. Onboarding que atrasa isso (login, questionário longo, tour de features) quebra a promessa emocional. |
| F2 | **Continuidade emocional**: o onboarding fala a língua do hook (sentimento) ou lista features? | P5 (⚠️) | Se o vídeo vendeu "pertencimento" e a primeira tela vende "10 ferramentas de edição", há quebra de empacotamento. |
| F3 | **Paywall depois do momento showy, não antes** | P1 (⚠️) | O usuário precisa produzir/ver o output compartilhável (E2) pelo menos uma vez — é isso que ele veio buscar e é isso que o transforma em novo criador de conteúdo do flywheel. |
| F4 | **Modelo de assinatura simples** | dataset (⚠️) | Todos os benchmarks de receita do playbook são MRR/ARR (WayShot $100K MRR, Mob Kitchen $350K MRR, WalterPicks $2.4M ARR) — o padrão do dataset é recorrência, não compra única. |
| F5 | **Pricing não é o gargalo a otimizar primeiro** | P7 (⚠️) | Payout: $7 → $20K MRR em 14 dias; Focus Friend: $300K MRR em 72h. A alavanca do dataset é distribuição + velocidade, não engenharia de preço. Se o usuário está ajustando preço antes de ter formato provado, redirecione para os Steps 1-2. |

**Veredito FUNNEL** (máx. 10): reporte a nota, mas o veredito principal é qualitativo: o funil preserva ou quebra a promessa do conteúdo?

## Módulos CASE e FULL

Não têm rubrica própria: a estrutura de output dos dois está no SKILL.md (pirâmide veredito → mecanismos → material pronto → apêndice). Este arquivo alimenta apenas o **apêndice/scorecard**: no FULL, pontue os módulos aplicáveis acima (IDEA ou PRODUCT + GROWTH + FUNNEL) e reporte em lista compacta, junto com os Steps 1–7 (✅/🔧/❌) e a posição na régua ThemePack↔Manifest (Gamma↔Manifest para SaaS: ThemePack 2.1B views → 400K downloads/mês; Manifest 24.2M views → 6K downloads/mês).
