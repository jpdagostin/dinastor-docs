# Arquitetura

Monólito modular local, distribuído em bibliotecas versionadas. Um processo, sem servidor.

## Stack
| Parte | Escolha |
| --- | --- |
| Motores | Go |
| Telas | React + TypeScript |
| Janela desktop | Wails v3 (validar instalação offline na F0) |
| Save | SQLite (`modernc.org/sqlite`, sem CGO), migrações com `goose` |
| Listas | TanStack Table e Virtual |
| Testes | `testify`, `rapid`, Vitest |
| Fronteiras | `internal/` do Go, `depguard`, teste de arquitetura |

O código Go segue o estilo comum da linguagem, sem sufixos em interfaces e structs.

## Dependências entre repositórios
```
dinastor-desktop -> dinastor-career -> dinastor-match
dinastor-data    -> dinastor-career/pack
```
Sem ciclos. `dinastor-match` não depende de nada do projeto. A tela não importa o motor.

## Dentro de dinastor-career
```
career (pacote público)
  -> world                 (único que executa ordens)
       -> ai  market  narrative  team  scouting  competitions  people  club  finance
  -> save                  (não conhece nenhum módulo de domínio)
pack (público, com tipos primitivos próprios)
folhas: ids, money, rng, gamedate, orders (pedidos), facts (o que aconteceu)
```

## Regras
| Permitido | Proibido |
| --- | --- |
| Usar o pacote raiz de um módulo listado no catálogo | Importar `internal/<m>/internal/` de outro módulo |
| `save` guardar seções opacas que cada módulo codifica | `save` ou regra de negócio conhecerem as tabelas um do outro |
| `ai` receber visões e devolver `orders` | `ai` chamar quem altera estado ou ler atributo real oculto |
| Tela chamar `career` | Regra de negócio em React ou nos bindings |
| Motor receber tudo na entrada | Motor ler banco, relógio ou rede |

Verificação: o compilador (Go `internal/`), `depguard` com a lista do catálogo e um teste que compara `go list -deps` com o permitido. Os três rodam na CI.

## Organização interna de um módulo
Um pacote com a interface e, quando crescer, `internal/`. Sem a árvore `domain/application/infrastructure` repetida: na maioria dos módulos ela criaria pastas rasas.

## Padrões avaliados

| Padrão | Problema | Benefício | Desvantagem | Complexidade | Alternativa descartada | Manutenção | Desempenho | Decisão |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Modular monolith | Limites sem rede | Um processo, chamadas simples | Exige disciplina | Baixa | Microsserviços | Bom | Nulo | Adotado |
| Functional core, imperative shell | Testar regra e reproduzir bug | Motor puro | Montar a entrada | Baixa | Motor que lê o banco | Muito bom | Bom: roda em paralelo | Adotado no motor |
| Hexagonal / ports and adapters | Trocar o que varia | Teste sem disco | Indireção | Baixa | Porta para tudo | Bom onde há dois adapters | Desprezível | Só no armazenamento do save |
| Domain-Driven Design | Linguagem e donos dos dados | Menos ambiguidade | Vocabulário a manter | Média | Modelo único | Muito bom | Nulo | Contextos e linguagem; sem cerimônia tática |
| Bounded contexts | `Jogador` significa coisas diferentes | Cada dono protege a sua parte | Conversões | Média | Entidade global | Muito bom | Cópias pequenas | Adotado |
| SOLID / inversão de dependência | Acoplamento | Testável | Interfaces rasas se exagerar | Baixa | Interface por struct | Bom | Nulo | Com o teste da exclusão |
| Separation of concerns, information hiding, coesão e acoplamento | Mudança espalhada | Localidade | Nenhuma relevante | Baixa | — | Muito bom | Nulo | Adotado |
| Design by contract | Erro silencioso entre módulos | Invariantes testadas | Escrever o contrato | Baixa | Só tipos | Muito bom | Validação na borda | Adotado nas interfaces |
| Composition over inheritance | Hierarquias rígidas | Natural em Go | — | Nenhuma | — | Bom | Nulo | Padrão da linguagem |
| Clean Architecture em camadas | Direção das dependências | Regra clara | Muitas pastas rasas | Média | Repetir domain/application/infrastructure | Pode piorar | Nulo | Só a direção; sem pastas obrigatórias |
| Eventos de domínio | Reações posteriores | Desacopla notícia e moral | Fluxo oculto | Média | Barramento | Bom se explícito | Baixo | Valores devolvidos, ordem fixa |
| Event-driven (barramento) | Muitos consumidores independentes | Extensível | Difícil depurar | Alta | Chamada direta | Ruim aqui | Médio | Rejeitado |
| CQRS | Leitura e escrita muito diferentes | Telas rápidas | Dois modelos | Média | Um modelo | Pior | Melhor em buscas | Só consultas separadas de comandos |
| Event sourcing | Auditoria e replay | Histórico total | Migrar eventos antigos | Muito alta | Estado atual + histórico | Pior | Pior | Rejeitado |
