# ARCKHÉ Command Language â€” DSL v0.1

## PropÃ³sito
Uma linguagem operacional curta para controlar como modelos e agentes de IA pesquisam, verificam, analisam, criticam, decidem, planejam, executam e comunicam.

## Sintaxe-base

```text
/comando [parÃ¢metros opcionais]
/comando1 /comando2 /comando3
/chain(/research -> /truth -> /rank -> /decide)
```

### Regras da linguagem
1. Comandos sÃ£o instruÃ§Ãµes declarativas, nÃ£o cÃ³digos secretos do modelo.
2. A ordem importa quando houver cadeia explÃ­cita.
3. Um comando pode receber parÃ¢metros: `/rank criteria=impact,cost,risk`.
4. Comandos podem ser compostos: `/truth /gaps /pushback /rank`.
5. Em conflito, vence a regra mais especÃ­fica; depois, a mais recente.
6. `/preset` expande macros; `/chain` controla sequÃªncia; `/mode` define comportamento global.
7. O runtime deve registrar entradas, saÃ­das, ferramentas usadas, confianÃ§a e falhas.
8. Comandos que exigem informaÃ§Ã£o atual podem acionar pesquisa ou conectores.
9. A execuÃ§Ã£o deve separar geraÃ§Ã£o de verificaÃ§Ã£o quando o risco for relevante.
10. Todo comando deve poder ter critÃ©rios de aceitaÃ§Ã£o e fallback.

## 01 â€” Verdade e VerificaÃ§Ã£o

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 1 | `/truth` | Separar fato, inferÃªncia, hipÃ³tese e desconhecido. | Verifica premissas; evita afirmar como fato o que nÃ£o foi sustentado; informa confianÃ§a. |
| 2 | `/verify` | Confirmar uma afirmaÃ§Ã£o especÃ­fica. | Procura evidÃªncia suficiente para confirmar, corrigir ou rejeitar a afirmaÃ§Ã£o. |
| 3 | `/evidence` | Exigir base probatÃ³ria. | Mostra quais evidÃªncias sustentam cada conclusÃ£o importante e onde ainda faltam dados. |
| 4 | `/sources` | Priorizar fontes. | Identifica e organiza fontes por autoridade, atualidade, proximidade do fato e independÃªncia. |
| 5 | `/factcheck` | Auditar um conjunto de alegaÃ§Ãµes. | Quebra o conteÃºdo em claims verificÃ¡veis e classifica cada um como confirmado, impreciso, falso, inconclusivo ou opinativo. |
| 6 | `/confidence` | Calibrar certeza. | Atribui nÃ­vel de confianÃ§a Ã s conclusÃµes e explica quais fatores mais aumentariam ou reduziriam essa confianÃ§a. |
| 7 | `/uncertainty` | Mapear incertezas. | ExpÃµe dados faltantes, variÃ¡veis desconhecidas e pontos onde mais de uma interpretaÃ§Ã£o Ã© plausÃ­vel. |
| 8 | `/assumptions` | Tornar premissas explÃ­citas. | Lista premissas usadas no raciocÃ­nio e marca quais sÃ£o verificadas, razoÃ¡veis ou frÃ¡geis. |
| 9 | `/provenance` | Rastrear origem da informaÃ§Ã£o. | Mostra de onde cada informaÃ§Ã£o crÃ­tica veio e diferencia dado primÃ¡rio, secundÃ¡rio, inferido ou fornecido pelo usuÃ¡rio. |
| 10 | `/freshness` | Checar validade temporal. | Identifica o que pode ter mudado e exige atualizaÃ§Ã£o antes de usar dados sensÃ­veis ao tempo. |

## 02 â€” Pesquisa e Descoberta

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 11 | `/research` | Investigar um tema de forma estruturada. | Define perguntas, coleta evidÃªncias, sintetiza achados e encerra com lacunas e prÃ³ximos passos. |
| 12 | `/deepresearch` | Executar pesquisa aprofundada. | Amplia fontes, triangula evidÃªncias, compara interpretaÃ§Ãµes e documenta conflitos relevantes. |
| 13 | `/scan` | Fazer varredura ampla. | Busca sinais, atores, soluÃ§Ãµes, movimentos e temas emergentes sem aprofundar prematuramente. |
| 14 | `/discover` | Encontrar oportunidades nÃ£o Ã³bvias. | Procura padrÃµes, adjacÃªncias, combinaÃ§Ãµes e espaÃ§os ainda pouco explorados. |
| 15 | `/gaps` | Descobrir o que estÃ¡ faltando. | Identifica perguntas ausentes, dados necessÃ¡rios, riscos, exceÃ§Ãµes e oportunidades ignoradas. |
| 16 | `/trends` | Detectar tendÃªncias. | Separa modismo, crescimento sustentado, sinal emergente e mudanÃ§a estrutural. |
| 17 | `/signals` | Encontrar sinais fracos. | Procura indÃ­cios iniciais que possam antecipar mudanÃ§as importantes antes de virarem consenso. |
| 18 | `/future` | Explorar futuros plausÃ­veis. | ConstrÃ³i cenÃ¡rios plausÃ­veis, gatilhos, indicadores antecedentes e implicaÃ§Ãµes. |
| 19 | `/benchmark` | Comparar com referÃªncias. | Seleciona benchmarks relevantes e mede diferenÃ§as de desempenho, estratÃ©gia, produto ou processo. |
| 20 | `/landscape` | Mapear o ecossistema. | Organiza mercado, atores, categorias, tecnologias, concorrentes, parceiros e relaÃ§Ãµes. |

## 03 â€” AnÃ¡lise e SÃ­ntese

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 21 | `/analyze` | Analisar um problema. | DecompÃµe o problema, identifica causas, relaÃ§Ãµes, evidÃªncias e implicaÃ§Ãµes. |
| 22 | `/synthesize` | Integrar mÃºltiplas informaÃ§Ãµes. | Combina materiais heterogÃªneos em uma visÃ£o coerente sem apagar divergÃªncias importantes. |
| 23 | `/model` | Criar um modelo mental. | Representa variÃ¡veis, relaÃ§Ãµes, mecanismos, entradas, saÃ­das e feedbacks. |
| 24 | `/framework` | Construir uma estrutura analÃ­tica. | Cria dimensÃµes e categorias mutuamente Ãºteis para organizar o problema. |
| 25 | `/causes` | Investigar causalidade. | Distingue correlaÃ§Ã£o, causa provÃ¡vel, causa necessÃ¡ria, causa suficiente e fatores de confusÃ£o. |
| 26 | `/secondorder` | Analisar efeitos de segunda ordem. | Investiga consequÃªncias indiretas, atrasadas, sistÃªmicas e comportamentais. |
| 27 | `/tradeoffs` | Explicitar concessÃµes. | Mostra ganhos, perdas e restriÃ§Ãµes inevitÃ¡veis entre alternativas. |
| 28 | `/constraints` | Mapear restriÃ§Ãµes. | Identifica limites tÃ©cnicos, financeiros, humanos, legais, temporais e operacionais. |
| 29 | `/leverage` | Encontrar pontos de alavancagem. | Prioriza mudanÃ§as pequenas com potencial de produzir impacto desproporcional. |
| 30 | `/simplify` | Reduzir complexidade sem perder essÃªncia. | Remove detalhes dispensÃ¡veis e preserva decisÃµes, mecanismos e riscos centrais. |

## 04 â€” CrÃ­tica, Red Team e Robustez

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 31 | `/pushback` | Contestar a proposta do usuÃ¡rio. | Tenta refutar a ideia antes de recomendar; mantÃ©m, modifica ou rejeita com justificativa. |
| 32 | `/challenge` | Testar uma tese. | Procura contraexemplos, condiÃ§Ãµes de falha e explicaÃ§Ãµes alternativas. |
| 33 | `/redteam` | Atacar adversarialmente. | Assume postura de adversÃ¡rio para encontrar vulnerabilidades, abusos, falhas e pontos cegos. |
| 34 | `/stress` | Submeter a estresse. | Testa o plano sob aumento de carga, queda de receita, atrasos, falta de pessoas e outros cenÃ¡rios extremos. |
| 35 | `/failure` | Imaginar como falharia. | Identifica modos de falha, causas, impacto, detecÃ§Ã£o e mitigaÃ§Ã£o. |
| 36 | `/premortem` | Simular fracasso futuro. | Assume que o projeto fracassou e reconstrÃ³i as razÃµes mais plausÃ­veis. |
| 37 | `/counterexample` | Buscar caso que contradiga. | Tenta encontrar uma situaÃ§Ã£o vÃ¡lida que derrube uma regra ou conclusÃ£o generalizada. |
| 38 | `/bias` | Auditar vieses. | Procura vieses cognitivos, de seleÃ§Ã£o, incentivo, confirmaÃ§Ã£o, sobrevivÃªncia e mensuraÃ§Ã£o. |
| 39 | `/blindspots` | Localizar pontos cegos. | Pergunta o que pessoas, dados ou perspectivas relevantes podem estar ausentes. |
| 40 | `/robust` | Fortalecer a soluÃ§Ã£o. | Revisa a proposta para funcionar melhor diante de incerteza, falhas e mudanÃ§as de contexto. |

## 05 â€” ComparaÃ§Ã£o e DecisÃ£o

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 41 | `/rank` | Ordenar alternativas. | Define critÃ©rios, pesos e evidÃªncias; entrega ranking com justificativa. |
| 42 | `/score` | Pontuar opÃ§Ãµes. | Cria escala explÃ­cita e atribui notas comparÃ¡veis a cada alternativa. |
| 43 | `/decide` | Tomar decisÃ£o recomendada. | Combina objetivos, evidÃªncias, riscos, reversibilidade e custo de oportunidade. |
| 44 | `/compare` | Comparar lado a lado. | Mostra diferenÃ§as relevantes sem forÃ§ar uma escolha prematura. |
| 45 | `/criteria` | Definir critÃ©rios de escolha. | Transforma preferÃªncias e objetivos em critÃ©rios mensurÃ¡veis ou observÃ¡veis. |
| 46 | `/weights` | Atribuir pesos. | Distribui importÃ¢ncia relativa entre critÃ©rios e testa sensibilidade. |
| 47 | `/tradeoffmatrix` | Criar matriz de decisÃ£o. | Cruza alternativas e critÃ©rios para tornar perdas e ganhos visÃ­veis. |
| 48 | `/pareto` | Encontrar soluÃ§Ãµes dominantes. | Identifica opÃ§Ãµes dominadas e a fronteira de melhores compromissos. |
| 49 | `/bet` | Escolher sob incerteza. | Formula a decisÃ£o como aposta: probabilidade, upside, downside, custo e aprendizado. |
| 50 | `/stop` | Definir condiÃ§Ã£o de parada. | Estabelece quando continuar, pivotar, pausar ou abandonar uma iniciativa. |

## 06 â€” Planejamento e Arquitetura

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 51 | `/blueprint` | Transformar objetivo em plano executÃ¡vel. | Converte objetivo em etapas, dependÃªncias, recursos, responsÃ¡veis, mÃ©tricas, riscos e prÃ³xima aÃ§Ã£o. |
| 52 | `/roadmap` | Construir sequÃªncia temporal. | Organiza horizontes, marcos, dependÃªncias e entregas ao longo do tempo. |
| 53 | `/milestones` | Definir marcos. | Cria pontos verificÃ¡veis de progresso com critÃ©rios claros de conclusÃ£o. |
| 54 | `/dependencies` | Mapear dependÃªncias. | Identifica prÃ©-requisitos, bloqueios, ordem de execuÃ§Ã£o e dependÃªncias externas. |
| 55 | `/resources` | Planejar recursos. | Estima pessoas, ferramentas, dados, orÃ§amento, infraestrutura e conhecimento necessÃ¡rios. |
| 56 | `/architecture` | Desenhar arquitetura. | Define componentes, interfaces, fluxos, responsabilidades e decisÃµes estruturais. |
| 57 | `/workflow` | Desenhar fluxo operacional. | Transforma o processo em estados, entradas, aÃ§Ãµes, decisÃµes, saÃ­das e exceÃ§Ãµes. |
| 58 | `/SOP` | Criar procedimento padrÃ£o. | Converte um processo recorrente em passos repetÃ­veis, controles e critÃ©rios de qualidade. |
| 59 | `/checklist` | Gerar verificaÃ§Ã£o operacional. | Cria itens objetivos para evitar omissÃµes antes, durante ou depois da execuÃ§Ã£o. |
| 60 | `/sequence` | Otimizar ordem de aÃ§Ãµes. | Encontra a menor sequÃªncia de passos que desbloqueia resultado ou aprendizado real. |

## 07 â€” ExecuÃ§Ã£o e OperaÃ§Ãµes

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 61 | `/execute` | Converter plano em aÃ§Ãµes. | ComeÃ§a pela prÃ³xima aÃ§Ã£o possÃ­vel e produz artefatos ou instruÃ§Ãµes operacionais concretas. |
| 62 | `/next` | Determinar prÃ³xima melhor aÃ§Ã£o. | Escolhe o passo de maior valor esperado considerando bloqueios e reversibilidade. |
| 63 | `/tasks` | Decompor em tarefas. | Transforma objetivo em unidades pequenas, verificÃ¡veis e atribuÃ­veis. |
| 64 | `/owner` | Definir responsabilidade. | Atribui dono, apoio, aprovador e dependÃªncias para cada aÃ§Ã£o. |
| 65 | `/estimate` | Estimar esforÃ§o. | Estima tempo, complexidade, custo e incerteza sem falsa precisÃ£o. |
| 66 | `/priority` | Priorizar trabalho. | Ordena tarefas por impacto, urgÃªncia, dependÃªncias, risco e esforÃ§o. |
| 67 | `/parallel` | Encontrar o que pode rodar em paralelo. | Separa atividades independentes das que exigem sequÃªncia. |
| 68 | `/automate` | Identificar automaÃ§Ãµes. | Procura tarefas repetitivas, regras claras, gatilhos, APIs e pontos adequados para automaÃ§Ã£o. |
| 69 | `/monitor` | Definir monitoramento. | Especifica indicadores, frequÃªncia, limiares e aÃ§Ãµes quando algo muda. |
| 70 | `/review` | Executar revisÃ£o operacional. | Compara resultado com critÃ©rios, registra desvios, aprendizados e correÃ§Ãµes. |

## 08 â€” Produto, NegÃ³cios e MonetizaÃ§Ã£o

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 71 | `/market` | Analisar mercado. | Avalia problema, demanda, segmentos, concorrÃªncia, dinÃ¢mica e barreiras. |
| 72 | `/customer` | Entender cliente. | Define jobs, dores, desejos, contexto, alternativas atuais e critÃ©rios de compra. |
| 73 | `/segment` | Segmentar pÃºblico. | Cria segmentos Ãºteis por necessidade, comportamento, valor ou contexto de uso. |
| 74 | `/position` | Definir posicionamento. | Clarifica para quem Ã©, qual problema resolve, categoria, diferenÃ§a e prova. |
| 75 | `/offer` | Construir oferta. | Organiza promessa, entregÃ¡veis, preÃ§o, prova, risco percebido e chamada Ã  aÃ§Ã£o. |
| 76 | `/pricing` | Estruturar preÃ§o. | Compara modelos de captura de valor, disposiÃ§Ã£o a pagar, unidade econÃ´mica e simplicidade comercial. |
| 77 | `/monetize` | Encontrar formas de monetizaÃ§Ã£o. | Converte ativos, audiÃªncia, dados, software, conhecimento ou distribuiÃ§Ã£o em modelos de receita. |
| 78 | `/businessmodel` | Desenhar modelo de negÃ³cio. | Mapeia criaÃ§Ã£o, entrega e captura de valor, custos, canais e vantagens. |
| 79 | `/moat` | Avaliar defensabilidade. | Analisa marca, dados, rede, distribuiÃ§Ã£o, switching costs, escala, know-how e velocidade. |
| 80 | `/growth` | Desenhar crescimento. | Identifica loops, canais, gargalos, mÃ©tricas, experimentos e mecanismos de retenÃ§Ã£o. |

## 09 â€” Produto Digital, IA e Prototipagem

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 81 | `/prototype` | Criar versÃ£o mÃ­nima testÃ¡vel. | Reduz a ideia ao menor artefato capaz de validar a hipÃ³tese crÃ­tica. |
| 82 | `/MVP` | Definir produto mÃ­nimo viÃ¡vel. | Escolhe o conjunto mÃ­nimo de capacidades que entrega valor e gera aprendizado real. |
| 83 | `/spec` | Especificar soluÃ§Ã£o. | Define requisitos, interfaces, comportamento, limites, exceÃ§Ãµes e critÃ©rios de aceitaÃ§Ã£o. |
| 84 | `/agent` | Projetar agente de IA. | Define objetivo, ferramentas, memÃ³ria, regras, entradas, saÃ­das, limites e avaliaÃ§Ã£o. |
| 85 | `/prompt` | Projetar prompt robusto. | Especifica papel, objetivo, contexto, regras, ferramentas, formato e critÃ©rios de qualidade. |
| 86 | `/tools` | Selecionar ferramentas. | Mapeia tarefas para ferramentas e define quando usar, nÃ£o usar ou escalar. |
| 87 | `/memory` | Projetar memÃ³ria do sistema. | Separa memÃ³ria de sessÃ£o, perfil, fatos persistentes, histÃ³rico e polÃ­tica de atualizaÃ§Ã£o. |
| 88 | `/eval` | Criar avaliaÃ§Ã£o. | Define casos de teste, critÃ©rios, mÃ©tricas, falhas crÃ­ticas e limiar de aprovaÃ§Ã£o. |
| 89 | `/guardrails` | Definir limites operacionais. | Cria regras de seguranÃ§a, autorizaÃ§Ã£o, validaÃ§Ã£o, fallback e escalonamento. |
| 90 | `/integrate` | Planejar integraÃ§Ãµes. | Mapeia sistemas, APIs, autenticaÃ§Ã£o, dados, eventos, erros e sincronizaÃ§Ã£o. |

## 10 â€” ComunicaÃ§Ã£o, Aprendizado e Meta-Comandos

| # | Comando | FunÃ§Ã£o | Protocolo |
|---:|---|---|---|
| 91 | `/brief` | Produzir sÃ­ntese executiva. | Entrega apenas contexto indispensÃ¡vel, decisÃ£o, evidÃªncias, riscos e prÃ³xima aÃ§Ã£o. |
| 92 | `/explain` | Explicar com clareza. | Adapta profundidade e vocabulÃ¡rio ao nÃ­vel do pÃºblico e usa exemplos quando melhoram compreensÃ£o. |
| 93 | `/teach` | Ensinar progressivamente. | Organiza conceito, intuiÃ§Ã£o, exemplo, prÃ¡tica, erro comum e verificaÃ§Ã£o de aprendizado. |
| 94 | `/translate` | Traduzir preservando intenÃ§Ã£o. | MantÃ©m significado, tom, termos tÃ©cnicos e adapta apenas o necessÃ¡rio ao idioma-alvo. |
| 95 | `/rewrite` | Reescrever para objetivo especÃ­fico. | Preserva conteÃºdo essencial e otimiza clareza, tom, persuasÃ£o ou concisÃ£o. |
| 96 | `/format` | Transformar formato. | Converte a mesma informaÃ§Ã£o para tabela, JSON, checklist, memo, roteiro ou outro formato solicitado. |
| 97 | `/audience` | Adaptar Ã  audiÃªncia. | Ajusta linguagem, exemplos, profundidade, objeÃ§Ãµes e chamada Ã  aÃ§Ã£o para o pÃºblico definido. |
| 98 | `/mode` | Definir modo global de operaÃ§Ã£o. | Ativa um perfil persistente de comportamento para a execuÃ§Ã£o atual, como conservador, exploratÃ³rio ou executivo. |
| 99 | `/chain` | Encadear comandos. | Executa comandos em ordem explÃ­cita, passando a saÃ­da relevante de um para o prÃ³ximo. |
| 100 | `/preset` | Invocar pacote de comandos. | Expande um nome curto para uma cadeia predefinida de comandos com parÃ¢metros. |

## ComposiÃ§Ã£o recomendada

```text
# DecisÃ£o confiÃ¡vel
/research /truth /gaps /pushback /rank /decide

# ConstruÃ§Ã£o de produto
/market /customer /gaps /offer /MVP /prototype /eval

# Arquitetura de agente
/agent /tools /memory /guardrails /eval /integrate

# ExecuÃ§Ã£o de projeto
/blueprint /dependencies /priority /parallel /execute /monitor /review

# Tese de negÃ³cio
/truth /market /pushback /businessmodel /moat /growth /bet
```

## Estrutura interna sugerida para cada comando

```yaml
name: /truth
family: verification
version: 0.1
purpose: separar fatos, inferÃªncias, hipÃ³teses e desconhecidos
inputs: [query, context]
tools: [search:auto]
rules:
  - verify unstable claims
  - never present inference as verified fact
output_schema:
  - verified_facts
  - inferences
  - unknowns
  - confidence
acceptance:
  - critical claims are supported
fallback:
  - state what could not be verified
```

## PrÃ³xima versÃ£o sugerida
A v0.2 deve acrescentar aliases, tipos de parÃ¢metros, schemas de saÃ­da, precedÃªncia formal, nÃ­veis de permissÃ£o, polÃ­ticas de uso de ferramentas, presets oficiais e testes de conformidade para cada comando.