# Repositórios

Decisão do dono do projeto: **multirepo** ([ADR-0001](decisions/ADR-0001-repository-strategy.md)).

A divisão física segue o que tem contrato, ciclo de mudança e consumidor próprios. A divisão lógica (módulos) é mais fina e vive dentro dos repositórios.

| Repositório | Contém | Depende de | Muda por causa de |
| --- | --- | --- | --- |
| dinastor-docs | Documentos, ADRs, diagramas | nenhum | Muda junto com decisões |
| dinastor-match | Motor de partida (biblioteca Go) | nenhum | Regras e balanceamento da partida |
| dinastor-career | Mundo, clubes, jogadores, competições, mercado, finanças, IA, save; ferramenta `simcli` | dinastor-match | Regras de gestão |
| dinastor-desktop | Aplicativo Wails + React; instaladores | dinastor-career | Telas e distribuição |
| dinastor-data | Gerador e validador de pacotes; pacote fictício | dinastor-career (só `pack`) | Conteúdo e licenças |

## Comparação
| Critério | A: monorepo | B: multirepo | C: híbrido |
| --- | --- | --- | --- |
| Manutenibilidade | boa com regras | boa, se os cortes forem certos | boa |
| Escalabilidade | boa | boa | boa |
| Versionamento | uma versão | uma por biblioteca | uma, depois algumas |
| Complexidade de desenvolvimento | baixa | alta | baixa |
| CI/CD | uma pipeline | uma por repo e token de leitura | uma, depois mais |
| Testes | integração direta | contrato entre versões | integração direta |
| Refatoração | atômica | PRs em sequência | atômica no núcleo |
| Distribuição de bibliotecas | exige extrair ou publicar subpasta | natural | por extração |
| Desenvolvimento individual | melhor | pior | melhor |
| Crescimento da equipe | precisa de CODEOWNERS | posse por repo | gradual |
| Agentes de IA | todo o contexto junto | contexto menor, mas repartido | junto |
| Custo operacional | baixo | maior (minutos, releases) | baixo |
| Dependências entre projetos | implícitas, vigiadas por lint | explícitas no go.mod | mistas |
| Open source | difícil abrir só uma parte | abre por repo | extrai quando quiser |
| Produto comercial | simples | permite licenças diferentes | simples |

Recomendação técnica do Claude para duas pessoas: C. **Decisão do dono: B.** O desenho abaixo reduz o custo de B com poucos repositórios.

## Por que cinco, e não um por módulo
Uma transferência altera elenco, contrato e caixa de uma vez. Separar `market`, `finance` e `team` em repositórios exigiria três versões e três MRs para uma regra só. Eles ficam juntos em `dinastor-career`, isolados pelo `internal/` do Go.

Não há repositório `shared`, `common` ou `contracts`: cada contrato mora com quem o implementa ([ADR-0011](decisions/ADR-0011-no-shared-library.md)).

## Ordem de mudança que atravessa repositórios
1. MR em `dinastor-match`, merge, tag.
2. MR em `dinastor-career` subindo a versão, tag.
3. MR em `dinastor-desktop` subindo a versão.

No dia a dia, um `go.work` local (não versionado), na pasta que contém os repositórios, deixa programar tudo junto sem publicar tags:

```
go 1.26.0

use (
	./dinastor-career
	./dinastor-desktop
	./dinastor-match
)
```

## Como o pacote chega ao instalador
`dinastor-data` publica o pacote numa release, com checksum. `dinastor-desktop` fixa versão e checksum num arquivo e baixa na compilação (release pública). `dinastor-career` tem pacotes mínimos de teste próprios, sem depender de `data`. A CI de `data` valida contra o `pack` fixado e o mais novo.

## Criar outro repositório só quando
Houver um segundo consumidor real, ciclo de versão próprio ou licença diferente. Candidatos futuros: `dinastor-ui` (se surgir um segundo aplicativo), pacotes licenciados.

## GitHub
- **Dono:** começar na conta pessoal; criar uma organização quando entrar alguém ou antes de publicar. Nada de empresa de terceiros.
- **Visibilidade:** todos públicos (decisão do dono em 24/12/2026). O código fica visível, mas a licença não autoriza uso nem cópia.
- **Branch principal:** `main`.
- **Proteção de branch:** `main` só recebe mudança por PR, sem exigir aprovação (há um único mantenedor), inclusive do dono; sem force push nem exclusão.
- **Bibliotecas:** por serem públicas, a CI as baixa sem token.

## Estrutura inicial de diretórios
```
repos/
  dinastor-docs/     *.md  decisions/
  dinastor-match/    match.go  internal/            (testes ao lado)
  dinastor-career/   career.go  pack/  cmd/simcli/  internal/<módulo>/
  dinastor-desktop/  main.go  bindings/  frontend/src/{screens,components,design}
  dinastor-data/     cmd/packtool/  packs/fictional/  sources/
```
Pastas de código nascem com o primeiro código delas. Não há `apps/web` nem `apps/api`: o jogo é desktop e offline ([ADR-0009](decisions/ADR-0009-desktop-offline.md)). Não há `infrastructure/docker`: não existe servidor.
