# COURSE PLAN ê¢â¬â ARCKHê Command Language (formato-curso-v2)

Fonte-de-verdade ESTRUTURAL deste curso. Qualquer pêÂ¡gina gerada deve seguir este plano EXATAMENTE.
ConteêÂºdo didêÂ¡tico vem de `ref/ARCKHê_Command_Language_DSL_v0.1.md` (ler antes de escrever qualquer mêÂ³dulo).
Design system: skill `/work/.dsh/skills/formato-curso-v2/` ê¢â¬â ler SKILL.md + references/MASTER_COMPLETO.md +
references/CHECKLIST_REVISAO.md + references/SVG-FUTURISTA.md + references/LEARN-LAYER.md.
PêÂ¡gina canêÂ´nica de referêÂªncia (copiar padrêÂµes de markup daqui): `index.html` (landing).

## Identidade

| Campo | Valor |
|---|---|
| Nome do curso | ARCKHê Command Language |
| Logo/nav | ê°Å¸Â§Â­ + "ARCKHê DSL" (link para `../../index.html` nos internos; `index.html` na landing) |
| Emoji do curso | ê°Å¸Â§Â­ |
| courseId (`<meta name="ARCKHê-course">`) | `ARCKHê-dsl` |
| Idioma | pt-BR, tom direto/concreto, brasileiro, sem coachzinho |
| Tagline | "Uma linguagem operacional de 100 comandos para pesquisar, verificar, decidir e executar com IA." |

## Raiz e arquivos

```
curso-ARCKHê-dsl/               ê¢â Â raiz (esta pasta)
ê¢âÅê¢ââ¬ê¢ââ¬ index.html                 ê¢â Â landing (pronta, usar como template)
ê¢âÅê¢ââ¬ê¢ââ¬ COURSE_PLAN.md             ê¢â Â este arquivo
ê¢âÅê¢ââ¬ê¢ââ¬ ref/ARCKHê_Command_Language_DSL_v0.1.md   ê¢â Â CONTEêÅ¡DO-FONTE
ê¢âÅê¢ââ¬ê¢ââ¬ assets/learn.css           ê¢â Â camada v2 (referenciar por caminho relativo)
ê¢âÅê¢ââ¬ê¢ââ¬ assets/learn.js            ê¢â Â camada v2 (referenciar por caminho relativo)
ê¢ââê¢ââ¬ê¢ââ¬ curso/
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha1/index.html + modulo-1-1.html + modulo-1-2.html
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha2/ê¢â¬Â¦ (2-1, 2-2)
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha3/ê¢â¬Â¦ (3-1, 3-2)
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha4/ê¢â¬Â¦ (4-1, 4-2)
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha5/ê¢â¬Â¦ (5-1, 5-2)
    ê¢ââê¢ââ¬ê¢ââ¬ trilha6/ê¢â¬Â¦ (6-1, 6-2)
```

Caminhos relativos OBRIGATêâRIOS:
- Em `index.html`: `assets/learn.css`, `assets/learn.js`, trilhas em `curso/trilhaN/index.html`.
- Em `curso/trilhaN/*.html`: assets em `../../assets/ê¢â¬Â¦`; landing em `../../index.html`; trilha irmêÂ£ em `../trilhaM/index.html`.

## Trilhas, cores e nêÂ­veis

| Trilha | Cor | Nome curto (nav) | Nome completo | NêÂ­vel |
|---|---|---|---|---|
| T1 | Emerald | Fundamentos | Fundamentos da Linguagem | BêÂ¡sico |
| T2 | Blue | Pesquisa | Pesquisa & AnêÂ¡lise | IntermediêÂ¡rio |
| T3 | Purple | CrêÂ­tica | CrêÂ­tica & DecisêÂ£o | IntermediêÂ¡rio |
| T4 | Amber | Plano | Plano & ExecuêÂ§êÂ£o | IntermediêÂ¡rio |
| T5 | Teal | NegêÂ³cio | NegêÂ³cio & IA aplicada | AvanêÂ§ado |
| T6 | Rose | Maestria | ComunicaêÂ§êÂ£o & Maestria | AvanêÂ§ado |

Light-mode accent (Parte 2 do bloco CSS): emerald `#059669` rgba(5,150,105) êÂ· blue `#2563eb` rgba(37,99,235) êÂ·
purple `#7c3aed` rgba(124,58,237) êÂ· amber texto `#92400e` + bg/border rgba(217,119,6) êÂ· teal `#0d9488` rgba(13,148,136) êÂ·
rose `#9f1239` + bg/border rgba(225,29,72). Landing inclui TODAS as 6 (+ hover/group-hover).

SVG paleta (stroke primêÂ¡ria / forte / fill caixa): emerald `#34d399`/`#10b981`/`#0e2018` êÂ· blue `#60a5fa`/`#3b82f6`/`#0e1622` êÂ·
purple `#c084fc`/`#a855f7`/`#1a1230` êÂ· amber `#fbbf24`/`#f59e0b`/`#1f1604` êÂ· teal `#2dd4bf`/`#14b8a6`/`#0c1f1c` êÂ·
rose `#fb7185`/`#f43f5e`/`#2a0f16`. SecundêÂ¡ria sempre ciano `#697B93` (fill `#0e1b26`). IDs de defs prefixados `mXY-`.

## MêÂ³dulos e têÂ³picos (CONTAGENS FIXAS ê¢â¬â manifesto depende delas)

### Trilha 1 ê¢â¬â Fundamentos (Emerald)
**1.1 ê¢ÅÂ¨ê¯Â¸Â A linguagem /ARCKHê** (~65 min, 7 têÂ³picos) `modulo-1-1.html`
1. O que êÂ© a ARCKHê Command Language êÂ· 2. A sintaxe-base: `/comando [parêÂ¢metros]` êÂ· 3. As 10 regras da linguagem êÂ·
4. ComposiêÂ§êÂ£o em linha (`/truth /gaps /rank`) êÂ· 5. Encadear com `/chain` e controlar ordem êÂ·
6. `/mode` e `/preset`: modo global e macros êÂ· 7. Runtime: registro, confianêÂ§a, aceitaêÂ§êÂ£o e fallback

**1.2 ê°Å¸âÂ Verdade e verificaêÂ§êÂ£o** (~75 min, 8 têÂ³picos) `modulo-1-2.html`
1. `/truth` ê¢â¬â separe fato de inferêÂªncia êÂ· 2. `/verify` ê¢â¬â confirme a afirmaêÂ§êÂ£o êÂ· 3. `/evidence` ê¢â¬â exija base probatêÂ³ria êÂ·
4. `/sources` ê¢â¬â priorize fontes por autoridade êÂ· 5. `/factcheck` ê¢â¬â audite alegaêÂ§êÂµes uma a uma êÂ·
6. `/confidence` ê¢â¬â calibre a certeza êÂ· 7. `/uncertainty` + `/assumptions` ê¢â¬â exponha o que nêÂ£o sabe êÂ·
8. `/provenance` + `/freshness` ê¢â¬â rastreie origem e validade

### Trilha 2 ê¢â¬â Pesquisa & AnêÂ¡lise (Blue)
**2.1 ê°Å¸âºÂ°ê¯Â¸Â Pesquisa e descoberta** (~75 min, 8 têÂ³picos) `modulo-2-1.html`
1. `/research` ê¢â¬â investigue de forma estruturada êÂ· 2. `/deepresearch` ê¢â¬â vêÂ¡ a fundo com triangulaêÂ§êÂ£o êÂ·
3. `/scan` ê¢â¬â varra amplo sem afundar êÂ· 4. `/discover` ê¢â¬â encontre o nêÂ£o êÂ³bvio êÂ· 5. `/gaps` ê¢â¬â descubra o que falta êÂ·
6. `/trends` + `/signals` ê¢â¬â separe modismo de mudanêÂ§a êÂ· 7. `/future` ê¢â¬â construa cenêÂ¡rios plausêÂ­veis êÂ·
8. `/benchmark` + `/landscape` ê¢â¬â mapeie referêÂªncias e ecossistema

**2.2 ê°Å¸Â§Âª AnêÂ¡lise e sêÂ­ntese** (~75 min, 8 têÂ³picos) `modulo-2-2.html`
1. `/analyze` ê¢â¬â decomponha o problema êÂ· 2. `/synthesize` ê¢â¬â integre sem apagar divergêÂªncias êÂ·
3. `/model` ê¢â¬â crie o modelo mental êÂ· 4. `/framework` ê¢â¬â construa a estrutura analêÂ­tica êÂ·
5. `/causes` ê¢â¬â distinga correlaêÂ§êÂ£o de causa êÂ· 6. `/secondorder` ê¢â¬â veja os efeitos indiretos êÂ·
7. `/tradeoffs` + `/constraints` ê¢â¬â torne concessêÂµes visêÂ­veis êÂ· 8. `/leverage` + `/simplify` ê¢â¬â alavanque e simplifique

### Trilha 3 ê¢â¬â CrêÂ­tica & DecisêÂ£o (Purple)
**3.1 ê°Å¸Â¥Å  Red team e robustez** (~75 min, 8 têÂ³picos) `modulo-3-1.html`
1. `/pushback` ê¢â¬â conteste antes de recomendar êÂ· 2. `/challenge` ê¢â¬â teste a tese êÂ· 3. `/redteam` ê¢â¬â ataque como adversêÂ¡rio êÂ·
4. `/stress` + `/failure` ê¢â¬â quebre o plano no teste êÂ· 5. `/premortem` ê¢â¬â simule o fracasso êÂ·
6. `/counterexample` ê¢â¬â busque o contraexemplo êÂ· 7. `/bias` + `/blindspots` ê¢â¬â audite vieses e pontos cegos êÂ·
8. `/robust` ê¢â¬â fortaleêÂ§a sob incerteza

**3.2 ê°Å¸Å½Â¯ ComparaêÂ§êÂ£o e decisêÂ£o** (~75 min, 8 têÂ³picos) `modulo-3-2.html`
1. `/criteria` + `/weights` ê¢â¬â defina como escolher êÂ· 2. `/rank` ê¢â¬â ordene com justificativa êÂ·
3. `/score` ê¢â¬â pontue em escala explêÂ­cita êÂ· 4. `/compare` ê¢â¬â compare sem decidir cedo demais êÂ·
5. `/decide` ê¢â¬â decida com evidêÂªncia e reversibilidade êÂ· 6. `/tradeoffmatrix` ê¢â¬â cruze alternativas êâ critêÂ©rios êÂ·
7. `/pareto` ê¢â¬â ache a fronteira dominante êÂ· 8. `/bet` + `/stop` ê¢â¬â aposte sob incerteza e saiba parar

### Trilha 4 ê¢â¬â Plano & ExecuêÂ§êÂ£o (Amber)
**4.1 ê°Å¸âÂ Planejamento e arquitetura** (~75 min, 8 têÂ³picos) `modulo-4-1.html`
1. `/blueprint` ê¢â¬â do objetivo ao plano executêÂ¡vel êÂ· 2. `/roadmap` + `/milestones` ê¢â¬â sequêÂªncia verificêÂ¡vel êÂ·
3. `/dependencies` ê¢â¬â mapeie prêÂ©-requisitos êÂ· 4. `/resources` ê¢â¬â estime pessoas, dados e orêÂ§amento êÂ·
5. `/architecture` ê¢â¬â desenhe componentes e interfaces êÂ· 6. `/workflow` ê¢â¬â processo em estados e fluxos êÂ·
7. `/SOP` ê¢â¬â procedimento padrêÂ£o repetêÂ­vel êÂ· 8. `/checklist` + `/sequence` ê¢â¬â verifique e otimize a ordem

**4.2 ê°Å¸Å¡â¬ ExecuêÂ§êÂ£o e operaêÂ§êÂµes** (~75 min, 8 têÂ³picos) `modulo-4-2.html`
1. `/execute` ê¢â¬â converta plano em aêÂ§êÂ£o êÂ· 2. `/next` ê¢â¬â a prêÂ³xima melhor aêÂ§êÂ£o êÂ· 3. `/tasks` + `/owner` ê¢â¬â decomponha e atribua êÂ·
4. `/estimate` ê¢â¬â estime sem falsa precisêÂ£o êÂ· 5. `/priority` ê¢â¬â priorize por impacto e risco êÂ·
6. `/parallel` + `/automate` ê¢â¬â paralelize e automatize êÂ· 7. `/monitor` ê¢â¬â indicadores e limiares êÂ·
8. `/review` ê¢â¬â revise contra critêÂ©rios e corrija

### Trilha 5 ê¢â¬â NegêÂ³cio & IA aplicada (Teal)
**5.1 ê°Å¸âÂ¼ Produto, negêÂ³cios e monetizaêÂ§êÂ£o** (~75 min, 8 têÂ³picos) `modulo-5-1.html`
1. `/market` ê¢â¬â analise mercado e dinêÂ¢mica êÂ· 2. `/customer` ê¢â¬â jobs, dores e desejos êÂ·
3. `/segment` + `/position` ê¢â¬â segmente e posicione êÂ· 4. `/offer` ê¢â¬â construa a oferta êÂ·
5. `/pricing` ê¢â¬â preêÂ§o e captura de valor êÂ· 6. `/monetize` ê¢â¬â converta ativos em receita êÂ·
7. `/businessmodel` + `/moat` ê¢â¬â modele e defenda êÂ· 8. `/growth` ê¢â¬â loops de crescimento

**5.2 ê°Å¸Â¤â Prototipagem e agentes de IA** (~75 min, 8 têÂ³picos) `modulo-5-2.html`
1. `/prototype` + `/MVP` ê¢â¬â o mêÂ­nimo testêÂ¡vel êÂ· 2. `/spec` ê¢â¬â especifique requisitos e limites êÂ·
3. `/agent` ê¢â¬â projete o agente completo êÂ· 4. `/prompt` + `/tools` ê¢â¬â prompt robusto e ferramentas êÂ·
5. `/memory` ê¢â¬â memêÂ³ria do sistema êÂ· 6. `/eval` ê¢â¬â avalie antes de escalar êÂ·
7. `/guardrails` ê¢â¬â limites, fallback, escalonamento êÂ· 8. `/integrate` ê¢â¬â integraêÂ§êÂµes e sincronizaêÂ§êÂ£o

### Trilha 6 ê¢â¬â ComunicaêÂ§êÂ£o & Maestria (Rose)
**6.1 ê°Å¸âÂ£ê¯Â¸Â ComunicaêÂ§êÂ£o e aprendizado** (~70 min, 8 têÂ³picos) `modulo-6-1.html`
1. `/brief` ê¢â¬â sêÂ­ntese executiva em uma tela êÂ· 2. `/explain` ê¢â¬â explique para o nêÂ­vel certo êÂ·
3. `/teach` ê¢â¬â ensine progressivamente êÂ· 4. `/translate` + `/rewrite` ê¢â¬â intenêÂ§êÂ£o preservada êÂ·
5. `/format` ê¢â¬â transforme formato, nêÂ£o conteêÂºdo êÂ· 6. `/audience` ê¢â¬â adapte êÂ  audiêÂªncia êÂ·
7. Pipeline `/brief ê¢â â /explain ê¢â â /audience` êÂ· 8. Oficina: um email em 4 formatos

**6.2 ê°Å¸Å½âºê¯Â¸Â Meta-comandos e maestria** (~65 min, 7 têÂ³picos) `modulo-6-2.html`
1. `/mode` ê¢â¬â perfis globais de comportamento êÂ· 2. `/chain` ê¢â¬â encadeamento com passagem de saêÂ­da êÂ·
3. `/preset` ê¢â¬â pacotes oficiais de comandos êÂ· 4. As 5 receitas compostas do documento êÂ·
5. Estrutura interna YAML de um comando êÂ· 6. PrecedêÂªncia e resoluêÂ§êÂ£o de conflitos êÂ· 7. Roadmap v0.2

**Totais: 6 trilhas êÂ· 12 mêÂ³dulos êÂ· 94 têÂ³picos êÂ· ~14h**

## MANIFESTO (idêÂªntico em TODAS as pêÂ¡ginas, no `<head>`)

```html
<script type="application/json" data-ARCKHê-manifest>
{"course":"ARCKHê-dsl","tracks":[
{"n":"1","title":"Fundamentos","modules":[{"id":"1-1","title":"A linguagem /ARCKHê","topics":7,"href":"curso/trilha1/modulo-1-1.html"},{"id":"1-2","title":"Verdade e verificaêÂ§êÂ£o","topics":8,"href":"curso/trilha1/modulo-1-2.html"}]},
{"n":"2","title":"Pesquisa & AnêÂ¡lise","modules":[{"id":"2-1","title":"Pesquisa e descoberta","topics":8,"href":"curso/trilha2/modulo-2-1.html"},{"id":"2-2","title":"AnêÂ¡lise e sêÂ­ntese","topics":8,"href":"curso/trilha2/modulo-2-2.html"}]},
{"n":"3","title":"CrêÂ­tica & DecisêÂ£o","modules":[{"id":"3-1","title":"Red team e robustez","topics":8,"href":"curso/trilha3/modulo-3-1.html"},{"id":"3-2","title":"ComparaêÂ§êÂ£o e decisêÂ£o","topics":8,"href":"curso/trilha3/modulo-3-2.html"}]},
{"n":"4","title":"Plano & ExecuêÂ§êÂ£o","modules":[{"id":"4-1","title":"Planejamento e arquitetura","topics":8,"href":"curso/trilha4/modulo-4-1.html"},{"id":"4-2","title":"ExecuêÂ§êÂ£o e operaêÂ§êÂµes","topics":8,"href":"curso/trilha4/modulo-4-2.html"}]},
{"n":"5","title":"NegêÂ³cio & IA aplicada","modules":[{"id":"5-1","title":"Produto, negêÂ³cios e monetizaêÂ§êÂ£o","topics":8,"href":"curso/trilha5/modulo-5-1.html"},{"id":"5-2","title":"Prototipagem e agentes de IA","topics":8,"href":"curso/trilha5/modulo-5-2.html"}]},
{"n":"6","title":"ComunicaêÂ§êÂ£o & Maestria","modules":[{"id":"6-1","title":"ComunicaêÂ§êÂ£o e aprendizado","topics":8,"href":"curso/trilha6/modulo-6-1.html"},{"id":"6-2","title":"Meta-comandos e maestria","topics":7,"href":"curso/trilha6/modulo-6-2.html"}]}
]}
</script>
```

## SubtêÂ­tulos PUNCHY (Mapa da trilha + cards)

1.1 "Uma gramêÂ¡tica, cem superpoderes" êÂ· 1.2 "Fato nunca misturado com palpite"
2.1 "Do sinal fraco êÂ  descoberta" êÂ· 2.2 "Dez entradas, uma visêÂ£o coerente"
3.1 "Ataque sua ideia primeiro" êÂ· 3.2 "Decidir êÂ© comparar sob incerteza"
4.1 "Objetivo vira plano executêÂ¡vel" êÂ· 4.2 "Do plano êÂ  rotina operante"
5.1 "Dor real, oferta pagante" êÂ· 5.2 "Do protêÂ³tipo ao agente avaliado"
6.1 "Contexto certo, audiêÂªncia certa" êÂ· 6.2 "Cadeias que pensam por vocêÂª"

## Contrato têÂ©cnico de toda pêÂ¡gina (resumo ê¢â¬â detalhes no MASTER)

1. `<html lang="pt-BR" class="dark">`; `<head>`: charset, viewport, title, `<meta name="ARCKHê-course" content="ARCKHê-dsl">`,
   **anti-FOUC inline PRIMEIRO** (snippet da landing, trocar sêÂ³ nada ê¢â¬â êÂ© idêÂªntico em todas), Tailwind CDN + config,
   Inter, **manifesto**, `<link rel="stylesheet"> learn.css relativo`, `<style>` com: CSS base + `.topic-explanation`,
   bloco light-mode COMPLETO (Partes 1-4 + acento(s) da pêÂ¡gina + `html:not(.dark) svg[role="img"]{filter:saturate(.82) brightness(.96)}`),
   bordas suavizadas dark (`border-dark-600` E `divide-dark-600` ê¢â â `#374151`), `scroll-margin-top:88px` em alvos,
   keyframes `wf-pulse` sob `prefers-reduced-motion: no-preference`.
2. Body: `<a class="skip" href="#conteudo">` (classe .skip no CSS), nav sticky completo (logo | ARCKHê AI sky - PRO amber/slate,
   6 botêÂµes de trilha com ativa colorida, mobile T1..T6, botêÂ£o "Minha jornada" `data-ARCKHê-journey-open` + badge,
   trigger de aparêÂªncia `data-ARCKHê-appearance-toggle="[data-ARCKHê-appearance]"` + painel `[data-ARCKHê-appearance]`
   (markup êÂ§3.7 do LEARN-LAYER), theme toggle sol/lua). `<main id="conteudo">`. Footer.
3. Fim do body: JS-nêÂºcleo v1 (toggleTopic, theme-toggle, openModal/closeModal quando houver modal),
   depois `<script src="ê¢â¬Â¦assets/learn.js"></script>`, depois `ARCKHê.init()`. NUNCA outra ordem.
4. MêÂ³dulos: cada seêÂ§êÂ£o `<section id="topico-N" data-ARCKHê-topic="modulo-X-Y#topico-N">` com cêÂ­rculo GRANDE w-12,
   têÂ­tulo h2 emoji, intro com parêÂ¡grafos anotêÂ¡veis (`data-ARCKHê-block="mXY-tN-pK"`), boxes variados,
   glossêÂ¡rio-inline "Novo aqui?" para TODO termo têÂ©cnico novo, botêÂ£o marcar-lido (`data-ARCKHê-read-toggle aria-pressed`,
   `justify-start`, spans `.ARCKHê-ico-todo/.ARCKHê-ico-done/.ARCKHê-label-todo/.ARCKHê-label-done`),
   dêÂºvida (`data-ARCKHê-doubt-toggle`) no header do têÂ³pico, wrapper externo `<article id="modulo-X-Y"
   data-ARCKHê-module="X-Y" data-ARCKHê-track="N">`, medidores (`data-ARCKHê-meter="modulo:X-Y"` barra + `trilha:N` + `curso`
   compactos), TOC sticky `data-ARCKHê-toc` + contador, ê¢â°Â¥1 SVG futurista, ê¢â°Â¥1 checagem leve (`data-ARCKHê-check` +
   `ARCKHê.registerCheck`), resumo final com checklist ê¢Åâ + prêÂ³ximo mêÂ³dulo + CTAs.
5. Index de trilha: hero SVG, header gradiente + 4 stats, **Mapa da trilha** (grid êÂ¢ncoras `#modulo-X-Y`,
   `justify-between` X.Y+duraêÂ§êÂ£o, emoji+punchy, SEM cêÂ­rculo extra), cartêÂµes simples clicêÂ¡veis (grid 2 cols `<a>` sem botêÂµes),
   h2 simples "ConteêÂºdo detalhado", cards completos `id="modulo-X-Y"` com têÂ³picos expansêÂ­veis
   (`<button onclick="toggleTopic(this)" aria-expanded aria-controls>`, nêÂºmero em cêÂ­rculo, 3 seêÂ§êÂµes obrigatêÂ³rias,
   painel com `id`), botêÂµes `justify-start` ("Ver em Modal" + "Ver Completo"), modais iframe por mêÂ³dulo
   (`role=dialog`-like padrêÂ£o v1 + ESC), medidor `trilha:N`, navegaêÂ§êÂ£o trilha anterior/prêÂ³xima.
6. Erros crêÂ­ticos #1-#31: zero exceêÂ§êÂ£o. BotêÂµes `justify-start`; nunca `ê¢âÂ¶`; 3 seêÂ§êÂµes por têÂ³pico;
   ARCKHê AI `text-sky-400` + PRO ao lado; têÂ­tulo de mêÂ³dulo `text-2xl`; profundidade 500-800 linhas/mêÂ³dulo com variedade
   (ê¢â°Â¥2 grids ê¢Åâ/ê¢Åâ, ê¢â°Â¥1 timeline, ê¢â°Â¥2 tip boxes, code box copy-run com objetivo+bloco+verificaêÂ§êÂ£o);
   ambar nunca texto em superfêÂ­cie clara; exemplos reais colêÂ¡veis com `<isto vocêÂª troca>` marcado.
