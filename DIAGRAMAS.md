# Diagramas

Atualize no mesmo PR que mudar a arquitetura.

## Contexto do sistema

```mermaid
flowchart LR
  P[Jogador] --> G[Dinastor no computador]
  G --> S[(Saves locais)]
  M[Mantenedores] --> T[packtool]
  T -->|pacote no instalador| G
```

## Containers

```mermaid
flowchart TB
  subgraph App[Processo desktop]
    UI[React na WebView] <--> B[bindings Go]
    B --> C[dinastor-career]
    C --> E[dinastor-match]
  end
  C --> DB[(SQLite da carreira)]
  C --> PK[(Pacote)]
```

## Componentes do career

```mermaid
flowchart TB
  API[career] --> W[world]
  API --> SV[save]
  W --> AI[ai]
  W --> MK[market]
  W --> CP[competitions]
  W --> NR[narrative]
  AI -.visoes.-> SC[scouting]
  AI -.devolve ordens.-> W
  MK --> FI[finance]
  MK --> TM[team]
  MK --> PL[people]
  TM --> PL
```

## Mapa de domínios

```mermaid
flowchart LR
  subgraph Core
    Partida
    Mundo
    Jogadores
    Mercado
    Competicoes
    Scouting
  end
  subgraph Supporting
    Clube
    Financas
    Tatica
    Narrativa
  end
  subgraph Generic
    Persistencia
    Dados
  end
  Core --> Supporting
  Core --> Generic
```

## Dependências entre repositórios

```mermaid
flowchart LR
  desktop --> career
  career --> match
  data --> career
```

## Partida

```mermaid
sequenceDiagram
  participant W as world
  participant CP as competitions e club
  participant T as team e people
  participant M as match
  participant C as resultado em competitions
  W->>CP: elegiveis e estadio
  CP-->>W: lista
  W->>T: montar ficha com elegiveis
  T-->>W: ficha
  W->>M: Simulate(ficha, semente)
  M-->>W: resultado
  W->>C: Record(resultado)
  W->>T: ApplyMatch(efeitos)
```

## Transferência

```mermaid
sequenceDiagram
  participant U as usuario ou ai
  participant W as world
  participant K as market
  participant F as finance
  participant T as team
  U->>W: ordem de proposta
  W->>K: Check e Apply
  K->>F: Reserve
  U->>W: ordem de fechamento
  W->>K: Check
  K->>F: Check
  W->>K: Apply
  K->>F: Commit
  K->>T: Forget
  K-->>W: PlayerTransferred
  W->>W: reputacao, moral, noticia
```

## Fim de temporada

```mermaid
flowchart TB
  A[Ultima rodada] --> B[Classificacao final]
  B --> C[Premios e acesso]
  C --> D[Contratos vencem]
  D --> E[Aposentadoria e base]
  E --> F[Orcamentos]
  F --> G[Novo calendario]
  G --> H[Save]
```

## Atualização de dados

```mermaid
flowchart LR
  F[Fonte autorizada ou gerador] --> I[packtool importa]
  I --> V{Validate}
  V -->|erro| X[Recusa com relatorio]
  V -->|ok| P[Pacote versionado] --> N[Vale em carreiras novas]
```

## Save

```mermaid
sequenceDiagram
  participant C as career
  participant S as save
  participant D as disco
  C->>S: retrato do estado
  S->>D: grava arquivo novo
  S->>D: confere
  S->>D: troca pelo anterior
```

## Eventos

```mermaid
flowchart LR
  CMD[Comando] --> R[Dominio valida e aplica]
  R --> EV[Lista de eventos devolvida]
  EV --> W[world, ordem fixa]
  W --> N[narrative]
  W --> CL[club]
  W --> PE[people: moral]
```
