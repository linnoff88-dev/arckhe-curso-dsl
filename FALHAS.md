# FALHAS â€” curso-ARCKHÉ-dsl

| data | o que quebrou | menor correÃ§Ã£o | prompt \| infra |
|---|---|---|---|
| 2026-09-05 | Modo claro do curso inteiro: caixas com fundo `bg-dark-*/NN` (Copie e rode, stats, painÃ©is) ficavam cinza-escuro com texto ilegÃ­vel â€” bloco light-mode sÃ³ mapeava `/95` | Regras `html:not(.dark) .bg-dark-900\/70â€¦` para todas as variantes de opacidade usadas, nas 19 pÃ¡ginas | prompt |
| 2026-09-05 | Curso publicado em 24/08 com 6 dos 12 mÃ³dulos faltando (trilha4 sÃ³ index; trilha5/6 vazias) â€” 6 links em 404 a partir da landing, sem ninguÃ©m notar por 12 dias | Gerar os 6 mÃ³dulos + 2 Ã­ndices a partir do shell dos existentes; **proteÃ§Ã£o que faltou**: checagem de `href` local antes do push (todo link do manifesto precisa existir em disco) | prompt |
