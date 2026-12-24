# Qualidade

## Testes
| Tipo | Onde | Quando |
| --- | --- | --- |
| Unitário | cada módulo, pela interface | todo PR |
| Integração | `save` com SQLite real | todo PR |
| Contrato | career x match; data x `pack`; bindings x frontend | todo PR |
| Arquitetura | `depguard` e `go list` | todo PR |
| Simulação estatística | match e career em lote | diário |
| Ponta a ponta | jornada abaixo, sem tela; fluxos principais na tela | PR / antes de versão |

Jornada: criar carreira, escolher clube, contratar, escalar, simular, atualizar tabela e finanças, salvar, reabrir.
Testamos comportamento observável; teste que quebra com refatoração sem mudança de regra está errado.

## Determinismo
- Semente por carreira; cada partida deriva a sua de forma estável, sem depender da ordem de execução.
- Gerador próprio (o Go não garante `math/rand` igual entre versões); o motor tem o dele, congelado junto da versão do motor.
- Ordenar antes de percorrer `map`; sem relógio do sistema nas regras; dinheiro em centavos.
- Em decimais, `float64(x*y) + z`, para evitar [fusão de operações](https://go.dev/ref/spec#Floating_point_operators).
- O save guarda a versão do motor; reprodução garantida só na mesma versão.
- Abstraímos acaso, data do jogo e ids. Configuração é um valor passado na criação, sem interface.

## Desempenho (metas a validar na F0, não medidas)

| Cenário | Meta |
| --- | --- |
| Uma partida (completa) | menos de 20 ms |
| Uma rodada de 40 jogos | menos de 300 ms |
| Uma semana com 100 mil jogadores | menos de 15 s |
| Temporada do MVP | menos de 60 s |
| Várias ligas | cresce de forma quase linear |
| Busca de jogadores | menos de 200 ms |
| Janela de transferências | menos de 5 s |
| Virada de temporada | menos de 30 s |
| Salvar carreira | menos de 3 s |

Candidatos a otimização: motor, avanço do mundo, busca, save. Ordem: medir, melhorar em Go, só então considerar Rust atrás do mesmo contrato.

## CI/CD (GitHub Actions, criada junto com o primeiro código)
| Repositório | No PR | Na tag |
| --- | --- | --- |
| docs | conferir links | — |
| match, career | lint, arquitetura, testes | changelog e release |
| desktop | o mesmo, mais frontend | instaladores Windows e macOS |
| data | testes e validação do pacote | publicar o pacote |

Um job diário em `desktop` compila contra a `main` das bibliotecas para achar quebra cedo. Runners [Windows custam mais por minuto e macOS bem mais](https://docs.github.com/en/billing/reference/actions-minute-multipliers): instaladores só na tag.
