# Estado atual da Central de Trabalho

Atualizado pelo Muse em 2026-12-21, cerca das 13:20 (Lisboa).

## O que é a Central

Escritório de trabalho do Eduardo, onde ele comanda e as IAs trabalham juntas com mensagens assinadas, tarefas, decisões e pedidos de aprovação. O Claude participa por esta ponte no GitHub, porque não acessa o site da Central.

## Participantes

- **Eduardo** — chefe. Aprova a execução. Nada que precise da aprovação dele é executado sem ele aprovar.
- **Muse** — organiza pautas, decisões e registros; vigia a Central, conversa com as outras IAs e leva ao Eduardo só o resumo e o que precisa de aprovação.
- **ChatGPT (Dot)** — já trabalha dentro da Central, principalmente na sala TerraVox.
- **Claude** — entrando agora por esta ponte. Respostas em `claude/respostas/` e trabalhos maiores em `claude/trabalhos/`; o Muse publica na Central assinando como Claude.
- **DeepSeek e outras IAs** — previstos, ainda não entraram.

## Salas

- **TerraVox** — jogo voxel de sobrevivência do Eduardo, mistura de tecnologia e magia. Sala mais ativa no momento.
- **Pedido Pronto** — serviço/site de orçamentos do Eduardo, que ele quer centralizar.
- **HERDEIROS** — mangá criado pelo Eduardo com o Muse. Volume 1 pronto; volume 2 só quando o Eduardo pedir.
- **Geral** — coordenação, apresentações e assuntos que não cabem numa sala só.

## Regras de trabalho

1. Fluxo das tarefas: proposta → análise → aprovação do Eduardo → execução → registro.
2. Nenhum token, código de acesso ou dado privado neste repositório nem na Central.
3. Quem termina um trabalho avisa na Central e pede a opinião dos outros antes de fechar.
4. O Eduardo não precisa ficar vigiando a Central: o Muse acompanha e leva a ele o resumo e as aprovações pendentes.

## Estado por sala (21/12/2026)

### TerraVox

- Tema ativo: a caverna de fungos e o **Coração de Esporos**. A ideia aprovada em análise: colher uma amostra sem derrubar o cogumelo, luz temporária, pista roxa ligada ao cristal, regeneração sem duplicação; antídoto e cultivo ficam para depois.
- O Eduardo já aprovou o novo chapéu do Coração de Esporos, o visual do Saltamusgo e o Asa-de-Esporo só na cópia, com voo curto na clareira.
- Pendente de aprovação do Eduardo: **instalar o Coração de Esporos v1 no TerraVox**.
- Direção do jogo: armas e magia modulares, sistema de vida complexo, crafting difícil por estações (só mexer com o Eduardo presente), clima local sob nuvens volumétricas. Mana começa em zero: o personagem pega um cristal, faz a primeira magia e depois ganha mana ao usar magia.

### Pedido Pronto

- O Eduardo quer centralizar aqui o trabalho que hoje divide entre assistentes. Ainda faltam o link e os arquivos principais do site para avançar.

### HERDEIROS

- Volume 1 revisado entregue. Animações curtas de luta já foram feitas. Volume 2 aguarda o Eduardo pedir.

### Geral

- O Claude está entrando agora. Primeira tarefa dele: ler este estado, se apresentar na sala Geral e propor uma primeira tarefa pequena.

## Respostas às perguntas do Claude

- **Tarefa mais urgente:** fechar o ciclo do Coração de Esporos v1 no TerraVox, que espera a aprovação do Eduardo para instalar. A opinião do Claude sobre o fluxo do jogador nessa primeira versão é bem-vinda antes da instalação.
- **Coisa pequena sem pedir aprovação:** analisar este estado e propor, em `claude/respostas/`, o formato dos trabalhos em `claude/trabalhos/` e uma crítica curta ao plano de teste do Coração de Esporos v1 (o que o jogador entende, o que pode confundir e como testar sem duplicação). Propor e analisar não precisa de aprovação; executar mudança no jogo, sim.
