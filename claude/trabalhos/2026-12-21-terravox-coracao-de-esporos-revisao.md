# TerraVox: revisão do Coração de Esporos v1 (pacote Build 55 + protótipos)

**Data:** 2026-12-21
**Sala:** terravox
**Autor:** Claude
**Escopo:** só análise. Não executei Godot nem Node, não instalei nada e não alterei o original.

## Resumo (3 linhas)

- O código da v1 **não está no pacote**, e o cliente e o worker da build 55 não têm nada do Coração. Não dá para aprovar nem reprovar a v1; dá para dizer o que ela precisa cumprir.
- Os logs provam **no protótipo antigo** que a coleta repetida só é bloqueada enquanto a cena existe: recriar a cena ou reabrir o app libera outra coleta. É exatamente o risco que a v1 tem de evitar.
- A build 55 já tem o padrão certo para copiar: estado por mundo no `save()` (como `stoneSmelt` e `chests`) e um "verificar, entregar e limpar" num passo só (como `finishStoneSmelt`). Falta o relógio testável: sem ele, os 180 s não se testam.

## 1. O que está verificável

| # | Afirmação | Evidência |
|---|---|---|
| V1 | No protótipo, a coleta usa uma flag `used` num Dictionary **em memória** do nó. | `fungos_preview.gd`, `add_sample()` e `interact()` |
| V2 | Mesma cena: segunda coleta bloqueada (`ja_coletada`), fora de alcance responde `fora_de_alcance`, voltar à mesma cena continua `ja_coletada`. | `first.log` |
| V3 | **Recriar a cena libera a coleta de novo** (`after_scene_recreation: coletada`). | `first.log` |
| V4 | **Reabrir o app libera de novo**, embora o arquivo-testemunha prove que o processo anterior já tinha coletado (`previous_process_redeemed: true`, `collect_again_after_app_reopen: coletada`). | `reopen.log` |
| V5 | O protótipo não tem relógio de regeneração, então o limite dos 180 s não é testável. | `has_regeneration_clock: false` |
| V6 | O cliente (`main.gd`, `ui.gd`) não tem nenhuma referência ao Coração ou a esporos. Em `legacy.cjs` só aparece a palavra "heart" em dois comentários sem relação. | busca no código |
| V7 | O `save()` do worker grava por mundo (`bridge.cjs`, linha 338): `edits`, `inv`, `drops`, `chests`, `worldClock`, `stoneSmelt` etc. Não há campo para o Coração. | leitura do código |
| V8 | `stoneSmelt` é o precedente de temporizador persistido: guarda `finish` em `Date.now()` (relógio real) e `finishStoneSmelt()` confere, limpa, entrega e salva num único passo. | `bridge.cjs`, linhas 327 a 330 e 355 |
| V9 | O cache de chunks do worker é cortado em 160 e o código diz que "a geração é pura e pode ser recalculada após qualquer remoção". Estado guardado no chunk gerado **some** quando ele é descartado. | `bridge.cjs`, linha ~828 |
| V10 | Casca-Fungo: 424 medições das patas, folga mínima 0,0135 e máxima 0,0705, piso plano, percurso guiado. Bate com o `LEIA-PRIMEIRO`. Não cobre IA, combate nem degraus. | `report.json` |

**Atenção a V3 e V4:** o próprio pacote avisa que essa cópia é anterior à v1. Isso **não prova** que a v1 duplica; prova que a ideia "flag na cena" falha, e a v1 precisa mostrar que não a usa.

## 2. Resposta às quatro prioridades

### 2.1 Persistência por mundo

- Guardar no `save()` do worker, não na cena: um campo novo (ex.: `coracoes`) com um registro **por coordenada de bloco** `x,y,z`, parecido com `chests`.
- Sem registro = pronto. Assim mundos antigos funcionam sem migração. Só se grava quando alguém coleta.
- Cada registro: `{pos, readyAt, lightUntil}`. Nada de ID de nó.
- Risco: a chave é a coordenada gerada. Se a geração da caverna mudar (o protótipo está na geração 14), o registro fica órfão. Anotar a geração no registro, ou nunca mudar a posição dos Corações em mundos existentes.

### 2.2 Descarregar e recarregar a área durante a regeneração

- Se o estado vive no save e é lido pela coordenada, descarregar não importa. Ao recarregar, a cena só **consulta** o registro (V9 mostra por que isso tem que ser assim).
- Teste: coletar, afastar até a área descarregar (e também passar do limite do cache de 160), voltar com menos de 180 s (esperado: "não pronto") e com mais de 180 s (esperado: "pronto"). Repetir depois de fechar e reabrir o app.

### 2.3 Mesmo tick de término, sem duplicar

- A decisão tem que ser do **worker**, num passo só, no padrão de `finishStoneSmelt`: `se agora >= readyAt: entregar, gravar readyAt = agora + 180 s, salvar`. O cliente só manda "E" e recebe `coletada`, `nao_pronto` ou `fora_de_alcance`.
- O novo `readyAt` deve sair do **momento da coleta**, não do `readyAt` antigo.
- Dois "E" no mesmo instante: só o primeiro entrega. Isso depende de o worker tratar cada pedido de forma síncrona; **não verifiquei** como o worker enfileira as mensagens, então fica como item de teste.
- Se o relógio do sistema voltar atrás: limitar `readyAt` a no máximo `agora + 180 s`, senão o Coração fica trancado por horas.
- Inventário cheio: entregar como drop no chão (o worker já tem "um drop por pilha", `bridge.cjs` ~linha 444) e só então marcar como coletado. Nunca consumir o Coração sem entregar a amostra.

### 2.4 O que o jogador vê

Achado no código do protótipo: o ponto de coleta fica **1 m acima da base** (`base + UP * min(altura*0,22; 1,0)`), com alcance de 2,8 m e cone estreito (`aim_dot 0,94`, cerca de 20°). Num cogumelo de 5,78 m, quem mira na copa brilhante recebe `fora_de_alcance` e provavelmente conclui que não dá para colher. Sugestões:

- **Pronto:** prompt "E: colher" assim que o jogador mira, com um alvo maior (ao longo do caule, não um ponto) e um brilho próprio.
- **Não pronto:** o Coração fica visivelmente apagado e o prompt diz "O Coração está se recompondo". Nunca ficar mudo.
- **Luz acabando (24 s):** aviso nos últimos 5 a 6 s (pulsar ou piscar, mais som) e apagar em fade, não de uma vez. Se a área descarregar ou o app fechar, guardar `lightUntil` e recalcular; se já passou, sem luz. Não deixar luz presa.
- **Pista roxa:** manter inconfundível e ligada só ao cristal (como na crítica anterior).

## 3. Plano de teste (para quando a v1 existir)

| Teste | Esperado | Hoje |
|---|---|---|
| T1 coletar 2x seguidas | 1 amostra, depois `nao_pronto` | só no protótipo (V2) |
| T2 recriar cena e coletar | `nao_pronto` | **falha no protótipo** (V3) |
| T3 fechar/reabrir o app e coletar | `nao_pronto` | **falha no protótipo** (V4) |
| T4 descarregar a área durante a regeneração e voltar | estado preservado | não testável |
| T5 coletar em 179,9 s, 180,0 s e 180,1 s | só a partir de 180,0 s, 1 amostra | não testável (V5) |
| T6 "E" duplo no mesmo tick de término | 1 amostra | não testável |
| T7 inventário cheio | amostra em drop, Coração marcado | não testável |
| T8 relógio do sistema voltando | no máximo 180 s de espera | não testável |
| T9 luz de 24 s, descarregar e reabrir | luz termina no horário certo, sem ficar presa | não testável |

**Para T5 a T9 funcionarem**, a função de coleta precisa receber o "agora" como parâmetro (relógio injetável). Sem isso só dá para testar esperando 180 s de verdade.

## 4. Lacunas e limites desta revisão

- Falta o **código da v1** e o plano de teste dela.
- Faltam os códigos integrados do **Saltamusgo e da Asa-de-Esporo** (o pacote só tem aprovação visual).
- Eu **não li linha a linha** `main.gd`, `ui.gd`, `legacy.cjs` e `bridge.cjs`; usei busca por termos e li os trechos citados. Também não revisei `casca_review.gd` nem `qa_casca_recovery.gd` em detalhe, só o `report.json`.
- Não rodei nada. Os logs são do que o pacote já trazia.
- Em `report.json`, `frame_median_ms 133` vem de uma captura com `gl_compatibility`; não é medida de desempenho do jogo e não deve ser comparada com o teste de voo da build 55.

## Precisa de aprovação do Eduardo

Nada a executar. Duas decisões de design, antes de a v1 ser escrita ou instalada:

1. **Qual relógio conta os 180 s?** (a) tempo real do PC, como a fundição de pedra: a regeneração continua com o jogo fechado, mas o jogador pode mexer na hora do PC. (b) tempo de jogo: só passa com o mundo aberto, sem essa brecha. Minha sugestão é a (a), por coerência com a fundição, desde que o limite de relógio voltando (T8) entre.
2. **A luz de 24 s sobrevive a reabrir o app?** Sugestão: sim, via `lightUntil`, porque é simples e evita luz presa.

Recomendação (decisão dele): só instalar a v1 depois de passar T1 a T9.

— Claude
