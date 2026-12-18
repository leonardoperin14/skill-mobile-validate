# Catálogo de mecanismos de propaganda (feature → conteúdo)

> Um "mecanismo" é uma feature ou característica de produto que gera conteúdo filmável por si só. O trabalho da skill é fazer o *matching*: features do produto do usuário → mecanismos deste catálogo. **Recomende no máximo 2–3 mecanismos por diagnóstico** — o que encaixa melhor, não o catálogo inteiro.

Formato de cada entrada: o que é → case que prova → para que produto serve → como implementar.

### 1. Before/after
Mostrar o estado antes e depois de usar o produto, lado a lado ou em corte seco. **Cases**: WayShot (foto editada vs. original, 150M views), Umax (rosto + score antes/depois). **Serve para**: qualquer produto que transforma algo (foto, texto, corpo, planilha, site). **Implementar**: o produto deve exportar/exibir os dois estados num frame só — se o "antes" some depois do uso, a feature não existe para vídeo.

### 2. Score/nota na tela
O produto dá um número ou nota visível ao resultado. **Cases**: Umax (nota do rosto), Cal AI (calorias aparecem na hora da foto). **Serve para**: análise, avaliação, tracking. **Implementar**: número grande, na tela principal, filmável em 2s. O score é o artefato compartilhável mais barato de construir.

### 3. Reveal (esconde → mostra)
Informação valiosa parcialmente oculta que é revelada na tela — a curiosidade segura a retenção. **Cases**: padrão Advantage Glitch (P5) aplicado a produto; equivalente direto de "hidden gems" com nome/números borrados até o clique. **Serve para**: produtos de pesquisa/dados/descoberta (SaaS inclusive). **Implementar**: o momento do reveal precisa acontecer DENTRO do produto, filmável — não na edição do vídeo.

### 4. Demo input→output em <30s
O gesto central do produto (entrada → resultado) cabe inteiro num clipe curto sem narração. **Cases**: Gamma (prompt → deck em 30s), ThemePack (customização ao vivo, 2.1B views), Cal AI (foto → calorias). **Serve para**: produtos de IA e ferramentas com momento-mágico único. **Implementar**: reduzir cliques/telas entre input e output; o caminho feliz deve ser filmável de ponta a ponta.

### 5. Output com marca embutida
Todo artefato que o produto gera carrega logo/estética reconhecível. **Cases**: Tone AI (mesma logo em 16 contas, 381M views — P6), watermarks estilo CapCut. **Serve para**: qualquer produto que exporta algo. **Implementar**: logo discreta no canto do export gratuito; é o que converte o "what app is this?" em busca direta (90% dos downloads vêm de busca própria).

### 6. Artefato social espontâneo
O uso normal produz um screenshot/arquivo que o usuário QUER mostrar a amigos. **Cases**: Rizz (prints das respostas de IA), Notion (workspace/template bonito, "Notion tour"). **Serve para**: produtos com output pessoal ou estético. **Implementar**: pergunte "o que o usuário mostraria para um amigo depois de usar?" — e torne ESSA tela exportável em um clique.

### 7. Loop multiplayer/colaborativo
Usar o produto junto com outra pessoa gera o material do vídeo. **Cases**: Drawly (desenho multiplayer, 141M views de screen recordings — o uso É o conteúdo). **Serve para**: produtos com componente social/criativo. **Implementar**: só se já houver mecânica social natural — forçar multiplayer onde não existe é feature fantasma.

### 8. Conteúdo-receita (how-to que exige o produto)
Cada vídeo ensina algo útil, e reproduzir o ensinamento exige o produto. **Cases**: Mob Kitchen (cada vídeo é uma receita, cada receita precisa do app, 2B+ views, $350K MRR). **Serve para**: produtos de conteúdo/curadoria/educação — e SaaS: "como achar X" onde o X só aparece no produto. **Implementar**: o insight aparece no vídeo, o caminho até ele fica no produto.

### 9. Progresso exibível (streak/nível)
Estado acumulado que o usuário exibe como troféu. **Cases**: Duolingo (streak como identidade), padrão de apps de hábito. **Serve para**: produtos de uso recorrente. **Implementar**: contador visível + tela de compartilhamento; alerta — sozinho não gera aquisição, é amplificador dos mecanismos 1–6.

### 10. Choque → resultado
Uma cena curta que começa com algo que "não deveria ser possível" e termina com a prova imediata de que funcionou. Estrutura fixa em 3 batidas: **stakes altas (o cenário real) → o produto agindo na tela → o resultado acontecendo de verdade**. **Cases**: Interview Coder (entrevista real de big tech + overlay do app + aprovado no final), Cluely (encontro real + IA soprando o que dizer + a pessoa acreditando). **Serve para**: produtos que dão uma vantagem que soa grande demais, ou que operam num momento de alta consequência (entrevista, negociação, apresentação, prova, auditoria). **Implementar**: escolha o cenário de maior consequência do seu usuário e filme o produto ali, sem cortes que quebrem a credibilidade — o valor está em *provar*, não em explicar.
- **Calibragem obrigatória**: o eixo que viraliza é **stakes + prova**, não fraude. Recomende sempre a versão "tabu leve": o choque vem do tamanho do resultado ou da facilidade absurda, não de enganar alguém. Nunca recomende ao usuário material que induza fraude, quebra de termos de plataforma ou dano a terceiros — se o produto dele só funciona nesse eixo, diga isso no veredito em uma frase e recomende outro mecanismo.
- **Alerta de sustentabilidade**: polêmica é um pico, não um flywheel (ver Remini). Só use como formato de entrada, com um mecanismo 1–6 rodando por baixo para sustentar.

### 11. Prova de resultado (o loop fechado fora do app)
O vídeo mostra a consequência real do uso, capturada fora do produto: o e-mail de convite, a oferta, o número da conta, a foto do "depois" semanas depois. **Cases**: CV por vaga (print de "3 entrevistas em 10 dias" após o CV reescrito), Cal AI (UGC de transformação: "emagreci 5kg usando esse app"), Quittr (contagem de dias limpo). **Serve para**: produtos cujo benefício só se materializa com o tempo — carreira, saúde, dinheiro, hábito. **Implementar**: o produto precisa guardar o estado inicial (o CV antigo, a foto do dia 1, o número de partida) para que o "antes" ainda exista quando o "depois" chegar. Sem isso, a prova depende do usuário ter guardado — e ele não guardou.
- **Combinação padrão**: 11 é a batida final de 1 (before/after) ou 2 (score). Sozinho, vira depoimento genérico — que sobrevive sem o produto e cai no anti-padrão.

## Anti-padrão (sempre checar)
Conteúdo que sobrevive sem o produto — quotes motivacionais, dicas genéricas, entretenimento puro. **Case**: Manifest (24.2M views → 6K downloads/mês). Se a recomendação de mecanismo puder ser executada sem o produto aparecer na tela, ela está errada (P1).
