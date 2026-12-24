# Contratos e comunicação

Os trechos são esboços; a forma final é desenhada com o primeiro teste.

## dinastor-match
```go
func Simulate(in Input, seed uint64) (Result, error) // existe (F0)

func Start(in Input, seed uint64) (*Session, error)
func (s *Session) Advance() (Segment, bool)   // partida ao vivo
func (s *Session) Change(i Instruction) error // substituição, tática
```
`Input`: mandante, visitante, jogadores, táticas, regras, condições do estádio, contexto.
`Result`: placar, eventos, estatísticas, atuações, lesões, cartões, desgaste.
Suspensão não sai do motor: depende do regulamento, então é de `competitions`.
Invariantes: gols no placar = eventos de gol; nenhum jogador fora da ficha aparece; mesma entrada, semente e versão dão o mesmo resultado.

## dinastor-career
```go
func New(p pack.Pack, path string, setup Setup) (*Career, error)
func Open(path string) (*Career, error)

func (c *Career) Execute(cmd Command) (Outcome, error) // tudo ou nada
func (c *Career) Advance(until Stop) (Report, error)
func (c *Career) Match(fixture FixtureID) (*LiveMatch, error) // Next, Change, Finish
func (c *Career) Squad(club ClubID) (SquadView, error)        // consultas agrupadas por uso
```
`Command` é um apelido público dos tipos de `orders`; o usuário e a IA passam pelo mesmo `world.Dispatch`.
`LiveMatch` tem tipos próprios, porque a tela não importa o motor. `Advance` para antes da partida do usuário; `Finish` grava o resultado.

## Tudo ou nada, em memória
Cada comando tem duas fases: todos os módulos envolvidos conferem (`Check`) e só então aplicam (`Apply`), que não pode falhar. Um só goroutine altera o estado. O SQLite não participa: ele recebe o retrato no salvamento.

## Segredo entre clubes
`ai` e a tela só recebem, sobre pessoas de outro clube, tipos de visão de `scouting`. Há teste nessa interface.

## Quando usar cada forma
| Forma | Uso | Exemplo |
| --- | --- | --- |
| Chamada direta | Regra que precisa valer na hora | `market` pede reserva a `finance` |
| Comando | Intenção de usuário ou IA | fazer proposta |
| Consulta | Ler para mostrar ou decidir | tabela, elenco |
| Evento de domínio | Reação que pode vir depois do fato | notícia, moral |
| Evento de integração | Não existe: não há outro sistema | — |
| Assíncrono | Só dentro do avanço: partidas em paralelo, save em segundo plano | rodada |

## Transferência: imediato e posterior
| Na mesma transação | Depois, em ordem fixa por `world` |
| --- | --- |
| Pagamento, contrato (que define o elenco), remoção da escalação, registro do negócio em `market` | Reputação, moral, torcida, notícia |

Uma falha no primeiro grupo deixa tudo como antes. Eventos são valores devolvidos pelo comando; não há barramento nem assinatura escondida. A lista de reações fica em um único arquivo de `world`.
