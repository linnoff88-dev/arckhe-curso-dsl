# COURSE PLAN â€” ARCKHÉ Command Language (formato-curso-v2)

Fonte-de-verdade ESTRUTURAL deste curso. Qualquer pÃ¡gina gerada deve seguir este plano EXATAMENTE.
ConteÃºdo didÃ¡tico vem de `ref/ARCKHÉ_Command_Language_DSL_v0.1.md` (ler antes de escrever qualquer mÃ³dulo).
Design system: skill `/work/.dsh/skills/formato-curso-v2/` â€” ler SKILL.md + references/MASTER_COMPLETO.md +
references/CHECKLIST_REVISAO.md + references/SVG-FUTURISTA.md + references/LEARN-LAYER.md.
PÃ¡gina canÃ´nica de referÃªncia (copiar padrÃµes de markup daqui): `index.html` (landing).

## Identidade

| Campo | Valor |
|---|---|
| Nome do curso | ARCKHÉ Command Language |
| Logo/nav | ðŸ§­ + "ARCKHÉ DSL" (link para `../../index.html` nos internos; `index.html` na landing) |
| Emoji do curso | ðŸ§­ |
| courseId (`<meta name="ARCKHÉ-course">`) | `ARCKHÉ-dsl` |
| Idioma | pt-BR, tom direto/concreto, brasileiro, sem coachzinho |
| Tagline | "Uma linguagem operacional de 100 comandos para pesquisar, verificar, decidir e executar com IA." |

## Raiz e arquivos

```
curso-ARCKHÉ-dsl/               â† raiz (esta pasta)
â”œâ”€â”€ index.html                 â† landing (pronta, usar como template)
â”œâ”€â”€ COURSE_PLAN.md             â† este arquivo
â”œâ”€â”€ ref/ARCKHÉ_Command_Language_DSL_v0.1.md   â† CONTEÃšDO-FONTE
â”œâ”€â”€ assets/learn.css           â† camada v2 (referenciar por caminho relativo)
â”œâ”€â”€ assets/learn.js            â† camada v2 (referenciar por caminho relativo)
â””â”€â”€ curso/
    â”œâ”€â”€ trilha1/index.html + modulo-1-1.html + modulo-1-2.html
    â”œâ”€â”€ trilha2/â€¦ (2-1, 2-2)
    â”œâ”€â”€ trilha3/â€¦ (3-1, 3-2)
    â”œâ”€â”€ trilha4/â€¦ (4-1, 4-2)
    â”œâ”€â”€ trilha5/â€¦ (5-1, 5-2)
    â””â”€â”€ trilha6/â€¦ (6-1, 6-2)
```

Caminhos relativos OBRIGATÃ“RIOS:
- Em `index.html`: `assets/learn.css`, `assets/learn.js`, trilhas em `curso/trilhaN/index.html`.
- Em `curso/trilhaN/*.html`: assets em `../../assets/â€¦`; landing em `../../index.html`; trilha irmÃ£ em `../trilhaM/index.html`.

## Trilhas, cores e nÃ­veis

| Trilha | Cor | Nome curto (nav) | Nome completo | NÃ­vel |
|---|---|---|---|---|
| T1 | Emerald | Fundamentos | Fundamentos da Linguagem | BÃ¡sico |
| T2 | Blue | Pesquisa | Pesquisa & AnÃ¡lise | IntermediÃ¡rio |
| T3 | Purple | CrÃ­tica | CrÃ­tica & DecisÃ£o | IntermediÃ¡rio |
| T4 | Amber | Plano | Plano & ExecuÃ§Ã£o | IntermediÃ¡rio |
| T5 | Teal | NegÃ³cio | NegÃ³cio & IA aplicada | AvanÃ§ado |
| T6 | Rose | Maestria | ComunicaÃ§Ã£o & Maestria | AvanÃ§ado |

Light-mode accent (Parte 2 do bloco CSS): emerald `#059669` rgba(5,150,105) Â· blue `#2563eb` rgba(37,99,235) Â·
purple `#7c3aed` rgba(124,58,237) Â· amber texto `#92400e` + bg/border rgba(217,119,6) Â· teal `#0d9488` rgba(13,148,136) Â·
rose `#9f1239` + bg/border rgba(225,29,72). Landing inclui TODAS as 6 (+ hover/group-hover).

SVG paleta (stroke primÃ¡ria / forte / fill caixa): emerald `#34d399`/`#10b981`/`#0e2018` Â· blue `#60a5fa`/`#3b82f6`/`#0e1622` Â·
purple `#c084fc`/`#a855f7`/`#1a1230` Â· amber `#fbbf24`/`#f59e0b`/`#1f1604` Â· teal `#2dd4bf`/`#14b8a6`/`#0c1f1c` Â·
rose `#fb7185`/`#f43f5e`/`#2a0f16`. SecundÃ¡ria sempre ciano `#38bdf8` (fill `#0e1b26`). IDs de defs prefixados `mXY-`.

## MÃ³dulos e tÃ³picos (CONTAGENS FIXAS â€” manifesto depende delas)

### Trilha 1 â€” Fundamentos (Emerald)
**1.1 âŒ¨ï¸ A linguagem /ARCKHÉ** (~65 min, 7 tÃ³picos) `modulo-1-1.html`
1. O que Ã© a ARCKHÉ Command Language Â· 2. A sintaxe-base: `/comando [parÃ¢metros]` Â· 3. As 10 regras da linguagem Â·
4. ComposiÃ§Ã£o em linha (`/truth /gaps /rank`) Â· 5. Encadear com `/chain` e controlar ordem Â·
6. `/mode` e `/preset`: modo global e macros Â· 7. Runtime: registro, confianÃ§a, aceitaÃ§Ã£o e fallback

**1.2 ðŸ” Verdade e verificaÃ§Ã£o** (~75 min, 8 tÃ³picos) `modulo-1-2.html`
1. `/truth` â€” separe fato de inferÃªncia Â· 2. `/verify` â€” confirme a afirmaÃ§Ã£o Â· 3. `/evidence` â€” exija base probatÃ³ria Â·
4. `/sources` â€” priorize fontes por autoridade Â· 5. `/factcheck` â€” audite alegaÃ§Ãµes uma a uma Â·
6. `/confidence` â€” calibre a certeza Â· 7. `/uncertainty` + `/assumptions` â€” exponha o que nÃ£o sabe Â·
8. `/provenance` + `/freshness` â€” rastreie origem e validade

### Trilha 2 â€” Pesquisa & AnÃ¡lise (Blue)
**2.1 ðŸ›°ï¸ Pesquisa e descoberta** (~75 min, 8 tÃ³picos) `modulo-2-1.html`
1. `/research` â€” investigue de forma estruturada Â· 2. `/deepresearch` â€” vÃ¡ a fundo com triangulaÃ§Ã£o Â·
3. `/scan` â€” varra amplo sem afundar Â· 4. `/discover` â€” encontre o nÃ£o Ã³bvio Â· 5. `/gaps` â€” descubra o que falta Â·
6. `/trends` + `/signals` â€” separe modismo de mudanÃ§a Â· 7. `/future` â€” construa cenÃ¡rios plausÃ­veis Â·
8. `/benchmark` + `/landscape` â€” mapeie referÃªncias e ecossistema

**2.2 ðŸ§ª AnÃ¡lise e sÃ­ntese** (~75 min, 8 tÃ³picos) `modulo-2-2.html`
1. `/analyze` â€” decomponha o problema Â· 2. `/synthesize` â€” integre sem apagar divergÃªncias Â·
3. `/model` â€” crie o modelo mental Â· 4. `/framework` â€” construa a estrutura analÃ­tica Â·
5. `/causes` â€” distinga correlaÃ§Ã£o de causa Â· 6. `/secondorder` â€” veja os efeitos indiretos Â·
7. `/tradeoffs` + `/constraints` â€” torne concessÃµes visÃ­veis Â· 8. `/leverage` + `/simplify` â€” alavanque e simplifique

### Trilha 3 â€” CrÃ­tica & DecisÃ£o (Purple)
**3.1 ðŸ¥Š Red team e robustez** (~75 min, 8 tÃ³picos) `modulo-3-1.html`
1. `/pushback` â€” conteste antes de recomendar Â· 2. `/challenge` â€” teste a tese Â· 3. `/redteam` â€” ataque como adversÃ¡rio Â·
4. `/stress` + `/failure` â€” quebre o plano no teste Â· 5. `/premortem` â€” simule o fracasso Â·
6. `/counterexample` â€” busque o contraexemplo Â· 7. `/bias` + `/blindspots` â€” audite vieses e pontos cegos Â·
8. `/robust` â€” fortaleÃ§a sob incerteza

**3.2 ðŸŽ¯ ComparaÃ§Ã£o e decisÃ£o** (~75 min, 8 tÃ³picos) `modulo-3-2.html`
1. `/criteria` + `/weights` â€” defina como escolher Â· 2. `/rank` â€” ordene com justificativa Â·
3. `/score` â€” pontue em escala explÃ­cita Â· 4. `/compare` â€” compare sem decidir cedo demais Â·
5. `/decide` â€” decida com evidÃªncia e reversibilidade Â· 6. `/tradeoffmatrix` â€” cruze alternativas Ã— critÃ©rios Â·
7. `/pareto` â€” ache a fronteira dominante Â· 8. `/bet` + `/stop` â€” aposte sob incerteza e saiba parar

### Trilha 4 â€” Plano & ExecuÃ§Ã£o (Amber)
**4.1 ðŸ“ Planejamento e arquitetura** (~75 min, 8 tÃ³picos) `modulo-4-1.html`
1. `/blueprint` â€” do objetivo ao plano executÃ¡vel Â· 2. `/roadmap` + `/milestones` â€” sequÃªncia verificÃ¡vel Â·
3. `/dependencies` â€” mapeie prÃ©-requisitos Â· 4. `/resources` â€” estime pessoas, dados e orÃ§amento Â·
5. `/architecture` â€” desenhe componentes e interfaces Â· 6. `/workflow` â€” processo em estados e fluxos Â·
7. `/SOP` â€” procedimento padrÃ£o repetÃ­vel Â· 8. `/checklist` + `/sequence` â€” verifique e otimize a ordem

**4.2 ðŸš€ ExecuÃ§Ã£o e operaÃ§Ãµes** (~75 min, 8 tÃ³picos) `modulo-4-2.html`
1. `/execute` â€” converta plano em aÃ§Ã£o Â· 2. `/next` â€” a prÃ³xima melhor aÃ§Ã£o Â· 3. `/tasks` + `/owner` â€” decomponha e atribua Â·
4. `/estimate` â€” estime sem falsa precisÃ£o Â· 5. `/priority` â€” priorize por impacto e risco Â·
6. `/parallel` + `/automate` â€” paralelize e automatize Â· 7. `/monitor` â€” indicadores e limiares Â·
8. `/review` â€” revise contra critÃ©rios e corrija

### Trilha 5 â€” NegÃ³cio & IA aplicada (Teal)
**5.1 ðŸ’¼ Produto, negÃ³cios e monetizaÃ§Ã£o** (~75 min, 8 tÃ³picos) `modulo-5-1.html`
1. `/market` â€” analise mercado e dinÃ¢mica Â· 2. `/customer` â€” jobs, dores e desejos Â·
3. `/segment` + `/position` â€” segmente e posicione Â· 4. `/offer` â€” construa a oferta Â·
5. `/pricing` â€” preÃ§o e captura de valor Â· 6. `/monetize` â€” converta ativos em receita Â·
7. `/businessmodel` + `/moat` â€” modele e defenda Â· 8. `/growth` â€” loops de crescimento

**5.2 ðŸ¤– Prototipagem e agentes de IA** (~75 min, 8 tÃ³picos) `modulo-5-2.html`
1. `/prototype` + `/MVP` â€” o mÃ­nimo testÃ¡vel Â· 2. `/spec` â€” especifique requisitos e limites Â·
3. `/agent` â€” projete o agente completo Â· 4. `/prompt` + `/tools` â€” prompt robusto e ferramentas Â·
5. `/memory` â€” memÃ³ria do sistema Â· 6. `/eval` â€” avalie antes de escalar Â·
7. `/guardrails` â€” limites, fallback, escalonamento Â· 8. `/integrate` â€” integraÃ§Ãµes e sincronizaÃ§Ã£o

### Trilha 6 â€” ComunicaÃ§Ã£o & Maestria (Rose)
**6.1 ðŸ—£ï¸ ComunicaÃ§Ã£o e aprendizado** (~70 min, 8 tÃ³picos) `modulo-6-1.html`
1. `/brief` â€” sÃ­ntese executiva em uma tela Â· 2. `/explain` â€” explique para o nÃ­vel certo Â·
3. `/teach` â€” ensine progressivamente Â· 4. `/translate` + `/rewrite` â€” intenÃ§Ã£o preservada Â·
5. `/format` â€” transforme formato, nÃ£o conteÃºdo Â· 6. `/audience` â€” adapte Ã  audiÃªncia Â·
7. Pipeline `/brief â†’ /explain â†’ /audience` Â· 8. Oficina: um email em 4 formatos

**6.2 ðŸŽ›ï¸ Meta-comandos e maestria** (~65 min, 7 tÃ³picos) `modulo-6-2.html`
1. `/mode` â€” perfis globais de comportamento Â· 2. `/chain` â€” encadeamento com passagem de saÃ­da Â·
3. `/preset` â€” pacotes oficiais de comandos Â· 4. As 5 receitas compostas do documento Â·
5. Estrutura interna YAML de um comando Â· 6. PrecedÃªncia e resoluÃ§Ã£o de conflitos Â· 7. Roadmap v0.2

**Totais: 6 trilhas Â· 12 mÃ³dulos Â· 94 tÃ³picos Â· ~14h**

## MANIFESTO (idÃªntico em TODAS as pÃ¡ginas, no `<head>`)

```html
<script type="application/json" data-ARCKHÉ-manifest>
{"course":"ARCKHÉ-dsl","tracks":[
{"n":"1","title":"Fundamentos","modules":[{"id":"1-1","title":"A linguagem /ARCKHÉ","topics":7,"href":"curso/trilha1/modulo-1-1.html"},{"id":"1-2","title":"Verdade e verificaÃ§Ã£o","topics":8,"href":"curso/trilha1/modulo-1-2.html"}]},
{"n":"2","title":"Pesquisa & AnÃ¡lise","modules":[{"id":"2-1","title":"Pesquisa e descoberta","topics":8,"href":"curso/trilha2/modulo-2-1.html"},{"id":"2-2","title":"AnÃ¡lise e sÃ­ntese","topics":8,"href":"curso/trilha2/modulo-2-2.html"}]},
{"n":"3","title":"CrÃ­tica & DecisÃ£o","modules":[{"id":"3-1","title":"Red team e robustez","topics":8,"href":"curso/trilha3/modulo-3-1.html"},{"id":"3-2","title":"ComparaÃ§Ã£o e decisÃ£o","topics":8,"href":"curso/trilha3/modulo-3-2.html"}]},
{"n":"4","title":"Plano & ExecuÃ§Ã£o","modules":[{"id":"4-1","title":"Planejamento e arquitetura","topics":8,"href":"curso/trilha4/modulo-4-1.html"},{"id":"4-2","title":"ExecuÃ§Ã£o e operaÃ§Ãµes","topics":8,"href":"curso/trilha4/modulo-4-2.html"}]},
{"n":"5","title":"NegÃ³cio & IA aplicada","modules":[{"id":"5-1","title":"Produto, negÃ³cios e monetizaÃ§Ã£o","topics":8,"href":"curso/trilha5/modulo-5-1.html"},{"id":"5-2","title":"Prototipagem e agentes de IA","topics":8,"href":"curso/trilha5/modulo-5-2.html"}]},
{"n":"6","title":"ComunicaÃ§Ã£o & Maestria","modules":[{"id":"6-1","title":"ComunicaÃ§Ã£o e aprendizado","topics":8,"href":"curso/trilha6/modulo-6-1.html"},{"id":"6-2","title":"Meta-comandos e maestria","topics":7,"href":"curso/trilha6/modulo-6-2.html"}]}
]}
</script>
```

## SubtÃ­tulos PUNCHY (Mapa da trilha + cards)

1.1 "Uma gramÃ¡tica, cem superpoderes" Â· 1.2 "Fato nunca misturado com palpite"
2.1 "Do sinal fraco Ã  descoberta" Â· 2.2 "Dez entradas, uma visÃ£o coerente"
3.1 "Ataque sua ideia primeiro" Â· 3.2 "Decidir Ã© comparar sob incerteza"
4.1 "Objetivo vira plano executÃ¡vel" Â· 4.2 "Do plano Ã  rotina operante"
5.1 "Dor real, oferta pagante" Â· 5.2 "Do protÃ³tipo ao agente avaliado"
6.1 "Contexto certo, audiÃªncia certa" Â· 6.2 "Cadeias que pensam por vocÃª"

## Contrato tÃ©cnico de toda pÃ¡gina (resumo â€” detalhes no MASTER)

1. `<html lang="pt-BR" class="dark">`; `<head>`: charset, viewport, title, `<meta name="ARCKHÉ-course" content="ARCKHÉ-dsl">`,
   **anti-FOUC inline PRIMEIRO** (snippet da landing, trocar sÃ³ nada â€” Ã© idÃªntico em todas), Tailwind CDN + config,
   Inter, **manifesto**, `<link rel="stylesheet"> learn.css relativo`, `<style>` com: CSS base + `.topic-explanation`,
   bloco light-mode COMPLETO (Partes 1-4 + acento(s) da pÃ¡gina + `html:not(.dark) svg[role="img"]{filter:saturate(.82) brightness(.96)}`),
   bordas suavizadas dark (`border-dark-600` E `divide-dark-600` â†’ `#374151`), `scroll-margin-top:88px` em alvos,
   keyframes `wf-pulse` sob `prefers-reduced-motion: no-preference`.
2. Body: `<a class="skip" href="#conteudo">` (classe .skip no CSS), nav sticky completo (logo | ARCKHÉ AI sky - PRO amber/slate,
   6 botÃµes de trilha com ativa colorida, mobile T1..T6, botÃ£o "Minha jornada" `data-ARCKHÉ-journey-open` + badge,
   trigger de aparÃªncia `data-ARCKHÉ-appearance-toggle="[data-ARCKHÉ-appearance]"` + painel `[data-ARCKHÉ-appearance]`
   (markup Â§3.7 do LEARN-LAYER), theme toggle sol/lua). `<main id="conteudo">`. Footer.
3. Fim do body: JS-nÃºcleo v1 (toggleTopic, theme-toggle, openModal/closeModal quando houver modal),
   depois `<script src="â€¦assets/learn.js"></script>`, depois `ARCKHÉ.init()`. NUNCA outra ordem.
4. MÃ³dulos: cada seÃ§Ã£o `<section id="topico-N" data-ARCKHÉ-topic="modulo-X-Y#topico-N">` com cÃ­rculo GRANDE w-12,
   tÃ­tulo h2 emoji, intro com parÃ¡grafos anotÃ¡veis (`data-ARCKHÉ-block="mXY-tN-pK"`), boxes variados,
   glossÃ¡rio-inline "Novo aqui?" para TODO termo tÃ©cnico novo, botÃ£o marcar-lido (`data-ARCKHÉ-read-toggle aria-pressed`,
   `justify-start`, spans `.ARCKHÉ-ico-todo/.ARCKHÉ-ico-done/.ARCKHÉ-label-todo/.ARCKHÉ-label-done`),
   dÃºvida (`data-ARCKHÉ-doubt-toggle`) no header do tÃ³pico, wrapper externo `<article id="modulo-X-Y"
   data-ARCKHÉ-module="X-Y" data-ARCKHÉ-track="N">`, medidores (`data-ARCKHÉ-meter="modulo:X-Y"` barra + `trilha:N` + `curso`
   compactos), TOC sticky `data-ARCKHÉ-toc` + contador, â‰¥1 SVG futurista, â‰¥1 checagem leve (`data-ARCKHÉ-check` +
   `ARCKHÉ.registerCheck`), resumo final com checklist âœ“ + prÃ³ximo mÃ³dulo + CTAs.
5. Index de trilha: hero SVG, header gradiente + 4 stats, **Mapa da trilha** (grid Ã¢ncoras `#modulo-X-Y`,
   `justify-between` X.Y+duraÃ§Ã£o, emoji+punchy, SEM cÃ­rculo extra), cartÃµes simples clicÃ¡veis (grid 2 cols `<a>` sem botÃµes),
   h2 simples "ConteÃºdo detalhado", cards completos `id="modulo-X-Y"` com tÃ³picos expansÃ­veis
   (`<button onclick="toggleTopic(this)" aria-expanded aria-controls>`, nÃºmero em cÃ­rculo, 3 seÃ§Ãµes obrigatÃ³rias,
   painel com `id`), botÃµes `justify-start` ("Ver em Modal" + "Ver Completo"), modais iframe por mÃ³dulo
   (`role=dialog`-like padrÃ£o v1 + ESC), medidor `trilha:N`, navegaÃ§Ã£o trilha anterior/prÃ³xima.
6. Erros crÃ­ticos #1-#31: zero exceÃ§Ã£o. BotÃµes `justify-start`; nunca `â–¶`; 3 seÃ§Ãµes por tÃ³pico;
   ARCKHÉ AI `text-sky-400` + PRO ao lado; tÃ­tulo de mÃ³dulo `text-2xl`; profundidade 500-800 linhas/mÃ³dulo com variedade
   (â‰¥2 grids âœ“/âœ—, â‰¥1 timeline, â‰¥2 tip boxes, code box copy-run com objetivo+bloco+verificaÃ§Ã£o);
   ambar nunca texto em superfÃ­cie clara; exemplos reais colÃ¡veis com `<isto vocÃª troca>` marcado.
