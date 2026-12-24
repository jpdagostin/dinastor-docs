# Revisão da arquitetura

Processo da skill `improve-codebase-architecture`, seguido à mão sobre o desenho (não há código): um agente de exploração criticou os documentos em 24/12/2026. Os dez achados foram aceitos e aplicados.

| Achado | Correção |
| --- | --- |
| Fatos e ids sem dono; `narrative` criaria ciclo | Folhas `ids` e `facts` |
| Ordens da IA criariam ciclo de importação | Folha `orders`; só `world` executa |
| Transferência atômica sem mecanismo; elenco sem dono | `Check` e `Apply`; contrato define o elenco |
| `save` dependeria de todos os módulos e perderia histórico | Seções opacas versionadas e tabela de histórico |
| Escalação não via suspensões | `world` passa os elegíveis |
| Partida ao vivo sem caminho até a tela | `career.Match` com tipos próprios |
| Ninguém disparava salários e vencimentos; F1 sem orquestrador | `Tick(date)` e `world` mínimo na F1 |
| `pack` público exporia tipos internos | `pack` com tipos próprios |
| Pacote sem caminho até o instalador | Release com checksum fixado no desktop |
| Atributo oculto podia vazar; `career` cresceria sem limite | Só visões de `scouting`; consultas por uso |

Continua em aberto: a interface de `career` e a forma de `orders` só se confirmam com o primeiro teste.
