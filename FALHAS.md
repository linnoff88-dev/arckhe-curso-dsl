# FALHAS ê¢â¬â curso-ARCKHê-dsl

| data | o que quebrou | menor correêÂ§êÂ£o | prompt \| infra |
|---|---|---|---|
| 2026-09-05 | Modo claro do curso inteiro: caixas com fundo `bg-dark-*/NN` (Copie e rode, stats, painêÂ©is) ficavam cinza-escuro com texto ilegêÂ­vel ê¢â¬â bloco light-mode sêÂ³ mapeava `/95` | Regras `html:not(.dark) .bg-dark-900\/70ê¢â¬Â¦` para todas as variantes de opacidade usadas, nas 19 pêÂ¡ginas | prompt |
| 2026-09-05 | Curso publicado em 24/08 com 6 dos 12 mêÂ³dulos faltando (trilha4 sêÂ³ index; trilha5/6 vazias) ê¢â¬â 6 links em 404 a partir da landing, sem ninguêÂ©m notar por 12 dias | Gerar os 6 mêÂ³dulos + 2 êÂ­ndices a partir do shell dos existentes; **proteêÂ§êÂ£o que faltou**: checagem de `href` local antes do push (todo link do manifesto precisa existir em disco) | prompt |
