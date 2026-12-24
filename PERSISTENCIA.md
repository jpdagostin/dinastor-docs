# Persistência

| Opção | Avaliação |
| --- | --- |
| SQLite, um arquivo por carreira | **Adotado**: offline, sem instalação, backup é copiar |
| PostgreSQL | Rejeitado: exige servidor na máquina do jogador |
| Schemas por domínio | Não se aplica: cada domínio tem a sua seção, que só ele lê |
| Banco por módulo | Rejeitado: quebraria a transação da transferência |
| Repositório por módulo | Rejeitado: interfaces rasas. Cada módulo codifica a sua seção versionada |

- **Base mundial:** pacote somente leitura, copiado para a carreira na criação.
- **Estado:** ativo em memória; SQLite é o formato do save e a fonte das consultas históricas.
- **Posse:** `save` não entende o conteúdo. Cada módulo oferece `Snapshot`/`Restore` da própria seção, com número de versão, e migra a si mesmo.
- **Histórico:** o que só cresce (campeões, negócios, recordes) é acrescentado numa tabela por assunto e data, e consultado sem ficar em memória.
- Consulta que cruza domínios vira modelo de leitura em `career`, sobre o estado em memória.
- **Migrações:** `goose` para as tabelas de `save`; versão por seção para o conteúdo. Só para a frente, cópia do arquivo antes, três autosaves gravados em arquivo novo (com o histórico copiado) e trocados ao final.
- **Porta:** há dois adapters reais (SQLite e memória, para testes e lote), então a porta se justifica.
