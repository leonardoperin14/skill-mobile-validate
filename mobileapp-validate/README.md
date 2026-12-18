# mobileapp-validate

Skill do Claude Code que valida **apps mobile e webapps/SaaS** para uma pergunta específica:
*este produto consegue crescer organicamente com vídeo curto?*

Ela não é um consultor genérico de growth. Ela é um estrategista ancorado num playbook fechado
(60 apps, 10B+ views) que só recomenda coisas que já funcionaram em algum case nomeado — e que
sempre entrega **material pronto** (roteiro, hooks ou spec de feature), não só um parecer.

---

## Instalação

A skill vive neste repositório e precisa ser copiada para a pasta de skills do Claude Code.

```powershell
# Windows (PowerShell)
Copy-Item -Recurse -Force `
  "$HOME\skill-mobileapp-validate\mobileapp-validate" `
  "$HOME\.claude\skills\mobileapp-validate"
```

```bash
# macOS / Linux
cp -r ~/skill-mobileapp-validate/mobileapp-validate ~/.claude/skills/mobileapp-validate
```

O sync é **manual**: editar aqui não altera a skill instalada até você copiar de novo.
Depois de copiar, `/mobileapp-validate` fica disponível em qualquer sessão.

Para uso só em um projeto, copie para `<projeto>/.claude/skills/mobileapp-validate`.

---

## Como usar

### Invocação direta

```
/mobileapp-validate
/mobileapp-validate product
/mobileapp-validate case Cluely
```

### Invocação natural

A skill também dispara sozinha quando você pergunta coisas como:

- "essa ideia de app tem chance de viralizar?"
- "olha meu produto e me diz o que dá pra gravar"
- "por que o Cal AI explodiu e o que eu copio dele?"
- "meu onboarding está matando a conversão do TikTok?"

### O melhor jeito de usar

Rode a skill **dentro do repositório do seu produto**. Ela lê o código antes de falar qualquer
coisa — e um diagnóstico feito em cima das telas reais é outro nível comparado a um feito em cima
da sua descrição.

Se não tiver código, jogue screenshots, o link da landing ou um parágrafo descrevendo o produto.
Funciona, só exige mais respostas suas na entrevista.

---

## Como funciona (o fluxo em 3 fases)

```
Fase 1 — LER            Fase 2 — PERGUNTAR         Fase 3 — DIAGNOSTICAR
código, README,   →     até 4 perguntas do    →    veredito → mecanismos →
telas, screenshots      que o código não conta     material pronto → scorecard
```

### Fase 1 — Ler

Varre telas/rotas, textos de UI, `package.json`, README, screenshots. Monta a lista de features
**com a fonte de cada uma**. Feature sem fonte nunca entra num roteiro — no máximo vira sugestão
de construção. (Essa é a regra que impede a skill de inventar gestos de UI que seu app não tem.)

### Fase 2 — Perguntar

A skill devolve em poucas linhas o que entendeu do seu produto — para você corrigir antes que
ela erre o diagnóstico inteiro — e faz **no máximo 4 perguntas numeradas**, tiradas de
`references/entrevista.md`. Ela nunca pergunta o que o código já respondeu; pergunta o que o
código não pode contar:

| Bloco | Exemplos |
|---|---|
| Bloqueio | o que você quer decidir hoje? o que já travou antes? |
| Momento-mágico | qual tela você mostraria a um estranho? o "antes" some depois do uso? |
| Histórico | quantos vídeos já postou? views → instalações? |
| Público e emoção | que sentimento o produto resolve? qual o cenário de maior consequência? |
| Restrições | faceless obrigatório? quanto tempo por semana? orçamento zero? |

Você pode responder só uma ou duas. Ou dizer "pula as perguntas" — nesse caso ela segue e marca
cada lacuna com ⚠️ *suposição não confirmada*. A entrevista nunca trava o diagnóstico.

### Fase 3 — Diagnosticar

Todo output segue a mesma pirâmide, nesta ordem:

1. **Veredito** — um parágrafo em português simples: tem chance neste canal? existe precedente?
   qual é o problema nº 1?
2. **Mecanismos recomendados** — 2 ou 3 (nunca mais), cada um com o case que prova e como fica
   aplicado às *suas* features.
3. **Material pronto** — pelo menos um artefato concreto sem você pedir: o roteiro cena a cena,
   3 hooks escritos por extenso, ou a spec da feature que falta construir.
4. **Apêndice: scorecard** — a pontuação da rubrica em lista compacta, para quem quiser o detalhe.

---

## Modos

| Modo | Pergunta que responde | Entrega típica |
|---|---|---|
| `idea` | "essa ideia é boa?" | checagem de precedente + o vídeo típico descrito cena a cena |
| `product` | "meu produto está pronto pra viralizar?" | auditoria feature a feature: filmável vs. invisível + a feature de propaganda que falta |
| `growth` | "meu sistema de conteúdo funciona?" | 1 formato, hooks, plano de rede de contas, cadência |
| `funnel` | "meu onboarding/pricing preserva a promessa do vídeo?" | onde o funil quebra o que o conteúdo prometeu |
| `case` | "por que o app X viralizou?" | engenharia reversa P1–P7 + o que transfere pro seu produto |
| `full` | diagnóstico completo | pirâmide única + scorecards + Steps 1–7 + posição na régua |

Se você não escolher, a skill pergunta uma vez.

---

## O que está por trás (as fontes)

A skill não improvisa: toda recomendação tem que citar um mecanismo do catálogo **e** um case
nomeado. As fontes ficam em `references/`, em ordem de autoridade:

### `playbook.md` — a fonte da verdade
O texto integral do estudo de 60 apps / 10B+ views. Sete padrões (`P1`–`P7`) e sete Steps
sequenciais. Nada pode ser recomendado que contradiga esse texto.

- **P1** — o conteúdo não pode existir sem o produto *(o teste que reprova mais gente)*
- **P2** — um formato só, repetido até a exaustão
- **P3** — faceless vence marca pessoal (exceto categorias de confiança)
- **P4** — a rede de contas é o moat: 1 é aposta, 10 é estratégia, 50 é máquina
- **P5** — empacotamento emocional vence marketing de feature (4 arquétipos de hook)
- **P6** — a conversão acontece fora do CTA (logo + comentários + busca direta)
- **P7** — velocidade é o único moat

A régua mental do playbook: **ThemePack** (2.1B views → 400K downloads/mês) num extremo,
**Manifest** (24.2M views → 6K downloads/mês) no outro. Todo diagnóstico posiciona você entre os dois.

### `mecanismos.md` — o catálogo de 11 (é daqui que saem as recomendações)

| # | Mecanismo | Case que prova |
|---|---|---|
| 1 | Before/after | WayShot, Umax |
| 2 | Score/nota na tela | Umax, Cal AI |
| 3 | Reveal (esconde → mostra) | padrão Advantage Glitch |
| 4 | Demo input→output em <30s | Gamma, ThemePack, Cal AI |
| 5 | Output com marca embutida | Tone AI, CapCut |
| 6 | Artefato social espontâneo | Rizz, Notion |
| 7 | Loop multiplayer | Drawly |
| 8 | Conteúdo-receita | Mob Kitchen |
| 9 | Progresso exibível (streak) | Duolingo |
| 10 | **Choque → resultado** | Interview Coder, Cluely |
| 11 | **Prova de resultado (loop fechado)** | CV por vaga, Cal AI (UGC) |

E o **anti-padrão** que a skill sempre checa: conteúdo que sobreviveria sem o produto.

### `cases.md` — a biblioteca de precedentes

Apps de consumo (Cal AI, Umax, Rizz, Quittr, Remini), SaaS e webapps (Notion, Gamma, PhotoAI,
Lovable/Bolt, Duolingo) e a família de "vantagem injusta" (Cluely, Interview Coder, copilotos de
entrevista em tempo real, ferramentas de CV por vaga).

Cada case traz o mecanismo que ele prova e a lição transferível. Duas regras duras:
um case **nunca muda a nota** da rubrica, e um case **nunca empresta sua mecânica** ao seu produto
— o case prova que o *padrão* funciona, não que o seu app tem o gesto do app dele.

Tem uma tabela no fim mapeando "situação do usuário → case âncora". É o atalho mais útil do arquivo.

### `entrevista.md` — o banco de perguntas da fase 2

Cinco blocos, mais uma tabela de "a pergunta que mais muda o diagnóstico" por modo.

### `rubricas.md` — a pontuação

Quatro módulos (IDEA 14 pts, PRODUCT 12, GROWTH 16, FUNNEL 10), cada critério ancorado num `P`.
Alimenta o **apêndice**, não o corpo do output — a nota existe para sustentar a recomendação,
não para ser o produto final.

Inclui a **tabela de equivalência mobile → web/SaaS** (download → signup, ThemePack → Gamma), que
é o que permite avaliar produto web sem rebaixar nota por ele não ser app de loja.

---

## As regras que definem o comportamento

Estão em `SKILL.md` e valem mais que qualquer instinto de "ser útil":

1. **Grounding vence tudo.** Nunca descrever um fluxo, gesto ou feature que não foi visto no
   código, em screenshot ou dito por você. Se o mecanismo recomendado exige um gesto que o produto
   não tem, a skill diz "isso exige construir X" e entrega a spec — nunca escreve o roteiro como se
   X existisse.
2. **Toda recomendação cita mecanismo + case nomeado.** Sem conselho genérico de growth.
3. **1 feature = 1 vídeo.** O Cal AI tem dezenas de features; o vídeo que explodiu era só
   "foto da comida → calorias". Roteiro que costura features é trailer, e trailer não viraliza.
4. **Duro na nota, propositivo na recomendação.** Reprovar sem apontar o conserto é meio trabalho.
5. **Máximo 2–3 mecanismos e UMA prioridade de execução.**
6. **Mobile e web/SaaS igualmente.** Nunca recusar um produto por ser web.
7. **Choque com limite.** O que viraliza no mecanismo 10 é *stakes altas + prova visível*, não
   fraude. A skill não escreve roteiro que induza fraude, quebra de termos ou dano a terceiros.

E uma regra de saída: **sem seção de "próximos passos"**. Se houver um desdobramento óbvio de alto
valor, ela fecha com uma pergunta única — não com um menu.

---

## Estendendo

- **Novo case**: adicione uma entrada em `cases.md` no formato *mecanismo → lição transferível* e
  registre na tabela-resumo do fim. A skill se oferece para fazer isso sozinha quando você roda o
  modo `case` sobre um produto que ainda não está lá.
- **Novo mecanismo**: só adicione se tiver um case público que o prove. O formato é
  *o que é → case → para que produto serve → como implementar*.
- **Nova pergunta de entrevista**: adicione ao bloco correspondente em `entrevista.md`. Se ela
  puder ser respondida lendo código, ela não pertence a esse arquivo.
- Depois de qualquer edição, **refaça o sync** para `~/.claude/skills/`.

---

## Limites honestos

- Os números dos cases vêm de reportagem pública (até início de 2026), são aproximados e
  possivelmente desatualizados. Servem como ordem de grandeza, não como dado auditado.
- O playbook foi escrito sobre apps mobile de consumo. Para SaaS a skill usa uma tabela de
  equivalência; para enterprise puro com ciclo de vendas longo, ela sinaliza que a analogia é fraca.
- O módulo `funnel` é extrapolação ancorada — o playbook não prescreve onboarding e pricing
  diretamente, e a skill avisa isso uma vez.
