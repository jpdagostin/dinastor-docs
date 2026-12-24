# Governança

## Trabalho
- Branches curtas a partir de `main`: `feat/`, `fix/`, `refactor/`, `docs/`. Sem `develop`.
- PR pequeno, pipeline verde, squash. O dono revisa o que o Claude escrever.
- [Conventional Commits](https://www.conventionalcommits.org/) com o módulo como escopo.
- Issues no repositório onde o código muda. Labels: `bug`, `feature`, `arquitetura`, `dados`, `performance`, `bloqueado`.
- Um milestone por fase, com o mesmo nome em todos os repositórios.
- `CODEOWNERS` registra o dono; só passa a obrigar em plano pago ou organização.

## Versões
| Item | Regra |
| --- | --- |
| Bibliotecas | SemVer, `v0.x` até a 1.0; em `v0`, quebra sobe o número do meio |
| Produto | a tag do `dinastor-desktop` |
| Motor | versão gravada no save |
| Save | número de esquema com migração |
| Pacote | versão própria do formato |
| Changelog | `CHANGELOG.md` por repositório, escrito no PR |
| Changesets | não usar: ferramenta do mundo npm, sem ganho aqui |

## Arquitetura
- Mudança de dependência, contrato ou repositório exige ADR ou atualização de um.
- Antes de criar abstração: aplicar o teste da exclusão (se apagar o módulo, a complexidade some ou reaparece nos chamadores?). Um adapter é seam hipotético; dois, real.
- Ao fim de cada fase, revisar com a skill `improve-codebase-architecture`.

## Sobre a skill
Instalada em `mattpocock-skills` 1.3.1. Ela só pode ser disparada pelo usuário (`/improve-codebase-architecture`). No planejamento, o Claude leu as instruções e seguiu o processo à mão, com o vocabulário de `codebase-design`.
