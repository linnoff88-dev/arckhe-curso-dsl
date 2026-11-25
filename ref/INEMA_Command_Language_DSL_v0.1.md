# ARCKHê Command Language ê¢â¬â DSL v0.1

## PropêÂ³sito
Uma linguagem operacional curta para controlar como modelos e agentes de IA pesquisam, verificam, analisam, criticam, decidem, planejam, executam e comunicam.

## Sintaxe-base

```text
/comando [parêÂ¢metros opcionais]
/comando1 /comando2 /comando3
/chain(/research -> /truth -> /rank -> /decide)
```

### Regras da linguagem
1. Comandos sêÂ£o instruêÂ§êÂµes declarativas, nêÂ£o cêÂ³digos secretos do modelo.
2. A ordem importa quando houver cadeia explêÂ­cita.
3. Um comando pode receber parêÂ¢metros: `/rank criteria=impact,cost,risk`.
4. Comandos podem ser compostos: `/truth /gaps /pushback /rank`.
5. Em conflito, vence a regra mais especêÂ­fica; depois, a mais recente.
6. `/preset` expande macros; `/chain` controla sequêÂªncia; `/mode` define comportamento global.
7. O runtime deve registrar entradas, saêÂ­das, ferramentas usadas, confianêÂ§a e falhas.
8. Comandos que exigem informaêÂ§êÂ£o atual podem acionar pesquisa ou conectores.
9. A execuêÂ§êÂ£o deve separar geraêÂ§êÂ£o de verificaêÂ§êÂ£o quando o risco for relevante.
10. Todo comando deve poder ter critêÂ©rios de aceitaêÂ§êÂ£o e fallback.

## 01 ê¢â¬â Verdade e VerificaêÂ§êÂ£o

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 1 | `/truth` | Separar fato, inferêÂªncia, hipêÂ³tese e desconhecido. | Verifica premissas; evita afirmar como fato o que nêÂ£o foi sustentado; informa confianêÂ§a. |
| 2 | `/verify` | Confirmar uma afirmaêÂ§êÂ£o especêÂ­fica. | Procura evidêÂªncia suficiente para confirmar, corrigir ou rejeitar a afirmaêÂ§êÂ£o. |
| 3 | `/evidence` | Exigir base probatêÂ³ria. | Mostra quais evidêÂªncias sustentam cada conclusêÂ£o importante e onde ainda faltam dados. |
| 4 | `/sources` | Priorizar fontes. | Identifica e organiza fontes por autoridade, atualidade, proximidade do fato e independêÂªncia. |
| 5 | `/factcheck` | Auditar um conjunto de alegaêÂ§êÂµes. | Quebra o conteêÂºdo em claims verificêÂ¡veis e classifica cada um como confirmado, impreciso, falso, inconclusivo ou opinativo. |
| 6 | `/confidence` | Calibrar certeza. | Atribui nêÂ­vel de confianêÂ§a êÂ s conclusêÂµes e explica quais fatores mais aumentariam ou reduziriam essa confianêÂ§a. |
| 7 | `/uncertainty` | Mapear incertezas. | ExpêÂµe dados faltantes, variêÂ¡veis desconhecidas e pontos onde mais de uma interpretaêÂ§êÂ£o êÂ© plausêÂ­vel. |
| 8 | `/assumptions` | Tornar premissas explêÂ­citas. | Lista premissas usadas no raciocêÂ­nio e marca quais sêÂ£o verificadas, razoêÂ¡veis ou frêÂ¡geis. |
| 9 | `/provenance` | Rastrear origem da informaêÂ§êÂ£o. | Mostra de onde cada informaêÂ§êÂ£o crêÂ­tica veio e diferencia dado primêÂ¡rio, secundêÂ¡rio, inferido ou fornecido pelo usuêÂ¡rio. |
| 10 | `/freshness` | Checar validade temporal. | Identifica o que pode ter mudado e exige atualizaêÂ§êÂ£o antes de usar dados sensêÂ­veis ao tempo. |

## 02 ê¢â¬â Pesquisa e Descoberta

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 11 | `/research` | Investigar um tema de forma estruturada. | Define perguntas, coleta evidêÂªncias, sintetiza achados e encerra com lacunas e prêÂ³ximos passos. |
| 12 | `/deepresearch` | Executar pesquisa aprofundada. | Amplia fontes, triangula evidêÂªncias, compara interpretaêÂ§êÂµes e documenta conflitos relevantes. |
| 13 | `/scan` | Fazer varredura ampla. | Busca sinais, atores, soluêÂ§êÂµes, movimentos e temas emergentes sem aprofundar prematuramente. |
| 14 | `/discover` | Encontrar oportunidades nêÂ£o êÂ³bvias. | Procura padrêÂµes, adjacêÂªncias, combinaêÂ§êÂµes e espaêÂ§os ainda pouco explorados. |
| 15 | `/gaps` | Descobrir o que estêÂ¡ faltando. | Identifica perguntas ausentes, dados necessêÂ¡rios, riscos, exceêÂ§êÂµes e oportunidades ignoradas. |
| 16 | `/trends` | Detectar tendêÂªncias. | Separa modismo, crescimento sustentado, sinal emergente e mudanêÂ§a estrutural. |
| 17 | `/signals` | Encontrar sinais fracos. | Procura indêÂ­cios iniciais que possam antecipar mudanêÂ§as importantes antes de virarem consenso. |
| 18 | `/future` | Explorar futuros plausêÂ­veis. | ConstrêÂ³i cenêÂ¡rios plausêÂ­veis, gatilhos, indicadores antecedentes e implicaêÂ§êÂµes. |
| 19 | `/benchmark` | Comparar com referêÂªncias. | Seleciona benchmarks relevantes e mede diferenêÂ§as de desempenho, estratêÂ©gia, produto ou processo. |
| 20 | `/landscape` | Mapear o ecossistema. | Organiza mercado, atores, categorias, tecnologias, concorrentes, parceiros e relaêÂ§êÂµes. |

## 03 ê¢â¬â AnêÂ¡lise e SêÂ­ntese

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 21 | `/analyze` | Analisar um problema. | DecompêÂµe o problema, identifica causas, relaêÂ§êÂµes, evidêÂªncias e implicaêÂ§êÂµes. |
| 22 | `/synthesize` | Integrar mêÂºltiplas informaêÂ§êÂµes. | Combina materiais heterogêÂªneos em uma visêÂ£o coerente sem apagar divergêÂªncias importantes. |
| 23 | `/model` | Criar um modelo mental. | Representa variêÂ¡veis, relaêÂ§êÂµes, mecanismos, entradas, saêÂ­das e feedbacks. |
| 24 | `/framework` | Construir uma estrutura analêÂ­tica. | Cria dimensêÂµes e categorias mutuamente êÂºteis para organizar o problema. |
| 25 | `/causes` | Investigar causalidade. | Distingue correlaêÂ§êÂ£o, causa provêÂ¡vel, causa necessêÂ¡ria, causa suficiente e fatores de confusêÂ£o. |
| 26 | `/secondorder` | Analisar efeitos de segunda ordem. | Investiga consequêÂªncias indiretas, atrasadas, sistêÂªmicas e comportamentais. |
| 27 | `/tradeoffs` | Explicitar concessêÂµes. | Mostra ganhos, perdas e restriêÂ§êÂµes inevitêÂ¡veis entre alternativas. |
| 28 | `/constraints` | Mapear restriêÂ§êÂµes. | Identifica limites têÂ©cnicos, financeiros, humanos, legais, temporais e operacionais. |
| 29 | `/leverage` | Encontrar pontos de alavancagem. | Prioriza mudanêÂ§as pequenas com potencial de produzir impacto desproporcional. |
| 30 | `/simplify` | Reduzir complexidade sem perder essêÂªncia. | Remove detalhes dispensêÂ¡veis e preserva decisêÂµes, mecanismos e riscos centrais. |

## 04 ê¢â¬â CrêÂ­tica, Red Team e Robustez

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 31 | `/pushback` | Contestar a proposta do usuêÂ¡rio. | Tenta refutar a ideia antes de recomendar; mantêÂ©m, modifica ou rejeita com justificativa. |
| 32 | `/challenge` | Testar uma tese. | Procura contraexemplos, condiêÂ§êÂµes de falha e explicaêÂ§êÂµes alternativas. |
| 33 | `/redteam` | Atacar adversarialmente. | Assume postura de adversêÂ¡rio para encontrar vulnerabilidades, abusos, falhas e pontos cegos. |
| 34 | `/stress` | Submeter a estresse. | Testa o plano sob aumento de carga, queda de receita, atrasos, falta de pessoas e outros cenêÂ¡rios extremos. |
| 35 | `/failure` | Imaginar como falharia. | Identifica modos de falha, causas, impacto, detecêÂ§êÂ£o e mitigaêÂ§êÂ£o. |
| 36 | `/premortem` | Simular fracasso futuro. | Assume que o projeto fracassou e reconstrêÂ³i as razêÂµes mais plausêÂ­veis. |
| 37 | `/counterexample` | Buscar caso que contradiga. | Tenta encontrar uma situaêÂ§êÂ£o vêÂ¡lida que derrube uma regra ou conclusêÂ£o generalizada. |
| 38 | `/bias` | Auditar vieses. | Procura vieses cognitivos, de seleêÂ§êÂ£o, incentivo, confirmaêÂ§êÂ£o, sobrevivêÂªncia e mensuraêÂ§êÂ£o. |
| 39 | `/blindspots` | Localizar pontos cegos. | Pergunta o que pessoas, dados ou perspectivas relevantes podem estar ausentes. |
| 40 | `/robust` | Fortalecer a soluêÂ§êÂ£o. | Revisa a proposta para funcionar melhor diante de incerteza, falhas e mudanêÂ§as de contexto. |

## 05 ê¢â¬â ComparaêÂ§êÂ£o e DecisêÂ£o

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 41 | `/rank` | Ordenar alternativas. | Define critêÂ©rios, pesos e evidêÂªncias; entrega ranking com justificativa. |
| 42 | `/score` | Pontuar opêÂ§êÂµes. | Cria escala explêÂ­cita e atribui notas comparêÂ¡veis a cada alternativa. |
| 43 | `/decide` | Tomar decisêÂ£o recomendada. | Combina objetivos, evidêÂªncias, riscos, reversibilidade e custo de oportunidade. |
| 44 | `/compare` | Comparar lado a lado. | Mostra diferenêÂ§as relevantes sem forêÂ§ar uma escolha prematura. |
| 45 | `/criteria` | Definir critêÂ©rios de escolha. | Transforma preferêÂªncias e objetivos em critêÂ©rios mensurêÂ¡veis ou observêÂ¡veis. |
| 46 | `/weights` | Atribuir pesos. | Distribui importêÂ¢ncia relativa entre critêÂ©rios e testa sensibilidade. |
| 47 | `/tradeoffmatrix` | Criar matriz de decisêÂ£o. | Cruza alternativas e critêÂ©rios para tornar perdas e ganhos visêÂ­veis. |
| 48 | `/pareto` | Encontrar soluêÂ§êÂµes dominantes. | Identifica opêÂ§êÂµes dominadas e a fronteira de melhores compromissos. |
| 49 | `/bet` | Escolher sob incerteza. | Formula a decisêÂ£o como aposta: probabilidade, upside, downside, custo e aprendizado. |
| 50 | `/stop` | Definir condiêÂ§êÂ£o de parada. | Estabelece quando continuar, pivotar, pausar ou abandonar uma iniciativa. |

## 06 ê¢â¬â Planejamento e Arquitetura

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 51 | `/blueprint` | Transformar objetivo em plano executêÂ¡vel. | Converte objetivo em etapas, dependêÂªncias, recursos, responsêÂ¡veis, mêÂ©tricas, riscos e prêÂ³xima aêÂ§êÂ£o. |
| 52 | `/roadmap` | Construir sequêÂªncia temporal. | Organiza horizontes, marcos, dependêÂªncias e entregas ao longo do tempo. |
| 53 | `/milestones` | Definir marcos. | Cria pontos verificêÂ¡veis de progresso com critêÂ©rios claros de conclusêÂ£o. |
| 54 | `/dependencies` | Mapear dependêÂªncias. | Identifica prêÂ©-requisitos, bloqueios, ordem de execuêÂ§êÂ£o e dependêÂªncias externas. |
| 55 | `/resources` | Planejar recursos. | Estima pessoas, ferramentas, dados, orêÂ§amento, infraestrutura e conhecimento necessêÂ¡rios. |
| 56 | `/architecture` | Desenhar arquitetura. | Define componentes, interfaces, fluxos, responsabilidades e decisêÂµes estruturais. |
| 57 | `/workflow` | Desenhar fluxo operacional. | Transforma o processo em estados, entradas, aêÂ§êÂµes, decisêÂµes, saêÂ­das e exceêÂ§êÂµes. |
| 58 | `/SOP` | Criar procedimento padrêÂ£o. | Converte um processo recorrente em passos repetêÂ­veis, controles e critêÂ©rios de qualidade. |
| 59 | `/checklist` | Gerar verificaêÂ§êÂ£o operacional. | Cria itens objetivos para evitar omissêÂµes antes, durante ou depois da execuêÂ§êÂ£o. |
| 60 | `/sequence` | Otimizar ordem de aêÂ§êÂµes. | Encontra a menor sequêÂªncia de passos que desbloqueia resultado ou aprendizado real. |

## 07 ê¢â¬â ExecuêÂ§êÂ£o e OperaêÂ§êÂµes

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 61 | `/execute` | Converter plano em aêÂ§êÂµes. | ComeêÂ§a pela prêÂ³xima aêÂ§êÂ£o possêÂ­vel e produz artefatos ou instruêÂ§êÂµes operacionais concretas. |
| 62 | `/next` | Determinar prêÂ³xima melhor aêÂ§êÂ£o. | Escolhe o passo de maior valor esperado considerando bloqueios e reversibilidade. |
| 63 | `/tasks` | Decompor em tarefas. | Transforma objetivo em unidades pequenas, verificêÂ¡veis e atribuêÂ­veis. |
| 64 | `/owner` | Definir responsabilidade. | Atribui dono, apoio, aprovador e dependêÂªncias para cada aêÂ§êÂ£o. |
| 65 | `/estimate` | Estimar esforêÂ§o. | Estima tempo, complexidade, custo e incerteza sem falsa precisêÂ£o. |
| 66 | `/priority` | Priorizar trabalho. | Ordena tarefas por impacto, urgêÂªncia, dependêÂªncias, risco e esforêÂ§o. |
| 67 | `/parallel` | Encontrar o que pode rodar em paralelo. | Separa atividades independentes das que exigem sequêÂªncia. |
| 68 | `/automate` | Identificar automaêÂ§êÂµes. | Procura tarefas repetitivas, regras claras, gatilhos, APIs e pontos adequados para automaêÂ§êÂ£o. |
| 69 | `/monitor` | Definir monitoramento. | Especifica indicadores, frequêÂªncia, limiares e aêÂ§êÂµes quando algo muda. |
| 70 | `/review` | Executar revisêÂ£o operacional. | Compara resultado com critêÂ©rios, registra desvios, aprendizados e correêÂ§êÂµes. |

## 08 ê¢â¬â Produto, NegêÂ³cios e MonetizaêÂ§êÂ£o

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 71 | `/market` | Analisar mercado. | Avalia problema, demanda, segmentos, concorrêÂªncia, dinêÂ¢mica e barreiras. |
| 72 | `/customer` | Entender cliente. | Define jobs, dores, desejos, contexto, alternativas atuais e critêÂ©rios de compra. |
| 73 | `/segment` | Segmentar pêÂºblico. | Cria segmentos êÂºteis por necessidade, comportamento, valor ou contexto de uso. |
| 74 | `/position` | Definir posicionamento. | Clarifica para quem êÂ©, qual problema resolve, categoria, diferenêÂ§a e prova. |
| 75 | `/offer` | Construir oferta. | Organiza promessa, entregêÂ¡veis, preêÂ§o, prova, risco percebido e chamada êÂ  aêÂ§êÂ£o. |
| 76 | `/pricing` | Estruturar preêÂ§o. | Compara modelos de captura de valor, disposiêÂ§êÂ£o a pagar, unidade econêÂ´mica e simplicidade comercial. |
| 77 | `/monetize` | Encontrar formas de monetizaêÂ§êÂ£o. | Converte ativos, audiêÂªncia, dados, software, conhecimento ou distribuiêÂ§êÂ£o em modelos de receita. |
| 78 | `/businessmodel` | Desenhar modelo de negêÂ³cio. | Mapeia criaêÂ§êÂ£o, entrega e captura de valor, custos, canais e vantagens. |
| 79 | `/moat` | Avaliar defensabilidade. | Analisa marca, dados, rede, distribuiêÂ§êÂ£o, switching costs, escala, know-how e velocidade. |
| 80 | `/growth` | Desenhar crescimento. | Identifica loops, canais, gargalos, mêÂ©tricas, experimentos e mecanismos de retenêÂ§êÂ£o. |

## 09 ê¢â¬â Produto Digital, IA e Prototipagem

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 81 | `/prototype` | Criar versêÂ£o mêÂ­nima testêÂ¡vel. | Reduz a ideia ao menor artefato capaz de validar a hipêÂ³tese crêÂ­tica. |
| 82 | `/MVP` | Definir produto mêÂ­nimo viêÂ¡vel. | Escolhe o conjunto mêÂ­nimo de capacidades que entrega valor e gera aprendizado real. |
| 83 | `/spec` | Especificar soluêÂ§êÂ£o. | Define requisitos, interfaces, comportamento, limites, exceêÂ§êÂµes e critêÂ©rios de aceitaêÂ§êÂ£o. |
| 84 | `/agent` | Projetar agente de IA. | Define objetivo, ferramentas, memêÂ³ria, regras, entradas, saêÂ­das, limites e avaliaêÂ§êÂ£o. |
| 85 | `/prompt` | Projetar prompt robusto. | Especifica papel, objetivo, contexto, regras, ferramentas, formato e critêÂ©rios de qualidade. |
| 86 | `/tools` | Selecionar ferramentas. | Mapeia tarefas para ferramentas e define quando usar, nêÂ£o usar ou escalar. |
| 87 | `/memory` | Projetar memêÂ³ria do sistema. | Separa memêÂ³ria de sessêÂ£o, perfil, fatos persistentes, histêÂ³rico e polêÂ­tica de atualizaêÂ§êÂ£o. |
| 88 | `/eval` | Criar avaliaêÂ§êÂ£o. | Define casos de teste, critêÂ©rios, mêÂ©tricas, falhas crêÂ­ticas e limiar de aprovaêÂ§êÂ£o. |
| 89 | `/guardrails` | Definir limites operacionais. | Cria regras de seguranêÂ§a, autorizaêÂ§êÂ£o, validaêÂ§êÂ£o, fallback e escalonamento. |
| 90 | `/integrate` | Planejar integraêÂ§êÂµes. | Mapeia sistemas, APIs, autenticaêÂ§êÂ£o, dados, eventos, erros e sincronizaêÂ§êÂ£o. |

## 10 ê¢â¬â ComunicaêÂ§êÂ£o, Aprendizado e Meta-Comandos

| # | Comando | FunêÂ§êÂ£o | Protocolo |
|---:|---|---|---|
| 91 | `/brief` | Produzir sêÂ­ntese executiva. | Entrega apenas contexto indispensêÂ¡vel, decisêÂ£o, evidêÂªncias, riscos e prêÂ³xima aêÂ§êÂ£o. |
| 92 | `/explain` | Explicar com clareza. | Adapta profundidade e vocabulêÂ¡rio ao nêÂ­vel do pêÂºblico e usa exemplos quando melhoram compreensêÂ£o. |
| 93 | `/teach` | Ensinar progressivamente. | Organiza conceito, intuiêÂ§êÂ£o, exemplo, prêÂ¡tica, erro comum e verificaêÂ§êÂ£o de aprendizado. |
| 94 | `/translate` | Traduzir preservando intenêÂ§êÂ£o. | MantêÂ©m significado, tom, termos têÂ©cnicos e adapta apenas o necessêÂ¡rio ao idioma-alvo. |
| 95 | `/rewrite` | Reescrever para objetivo especêÂ­fico. | Preserva conteêÂºdo essencial e otimiza clareza, tom, persuasêÂ£o ou concisêÂ£o. |
| 96 | `/format` | Transformar formato. | Converte a mesma informaêÂ§êÂ£o para tabela, JSON, checklist, memo, roteiro ou outro formato solicitado. |
| 97 | `/audience` | Adaptar êÂ  audiêÂªncia. | Ajusta linguagem, exemplos, profundidade, objeêÂ§êÂµes e chamada êÂ  aêÂ§êÂ£o para o pêÂºblico definido. |
| 98 | `/mode` | Definir modo global de operaêÂ§êÂ£o. | Ativa um perfil persistente de comportamento para a execuêÂ§êÂ£o atual, como conservador, exploratêÂ³rio ou executivo. |
| 99 | `/chain` | Encadear comandos. | Executa comandos em ordem explêÂ­cita, passando a saêÂ­da relevante de um para o prêÂ³ximo. |
| 100 | `/preset` | Invocar pacote de comandos. | Expande um nome curto para uma cadeia predefinida de comandos com parêÂ¢metros. |

## ComposiêÂ§êÂ£o recomendada

```text
# DecisêÂ£o confiêÂ¡vel
/research /truth /gaps /pushback /rank /decide

# ConstruêÂ§êÂ£o de produto
/market /customer /gaps /offer /MVP /prototype /eval

# Arquitetura de agente
/agent /tools /memory /guardrails /eval /integrate

# ExecuêÂ§êÂ£o de projeto
/blueprint /dependencies /priority /parallel /execute /monitor /review

# Tese de negêÂ³cio
/truth /market /pushback /businessmodel /moat /growth /bet
```

## Estrutura interna sugerida para cada comando

```yaml
name: /truth
family: verification
version: 0.1
purpose: separar fatos, inferêÂªncias, hipêÂ³teses e desconhecidos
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

## PrêÂ³xima versêÂ£o sugerida
A v0.2 deve acrescentar aliases, tipos de parêÂ¢metros, schemas de saêÂ­da, precedêÂªncia formal, nêÂ­veis de permissêÂ£o, polêÂ­ticas de uso de ferramentas, presets oficiais e testes de conformidade para cada comando.