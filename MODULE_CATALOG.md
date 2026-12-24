# Catálogo de módulos

Um módulo novo só nasce quando a regra dele existe. A coluna "Quando nasce" segue o [ROADMAP](ROADMAP.md).

## match (dinastor-match)

| Campo | Valor |
| --- | --- |
| Objetivo | Simular uma partida |
| Responsabilidades | Jogadas, placar, estatísticas, lesões e cartões ocorridos |
| Não é responsabilidade | Guardar resultado, suspender, desenhar |
| Entradas | Ficha, semente, detalhe |
| Saídas | Resultado |
| Interface pública | `Simulate`, `Start`, `Advance`, `Change` |
| Eventos publicados | nenhum (vão no resultado) |
| Eventos consumidos | nenhum |
| Pode depender de | biblioteca padrão |
| Não pode depender de | tudo do projeto, banco, relógio, rede |
| Persistência | nenhuma |
| Testes | determinismo, distribuições, invariantes |
| Métricas | ms e alocações por partida |
| Exemplo | `Simulate(in, seed)` |
| Quando nasce | F0/F1 |

## career (pacote público)

| Campo | Valor |
| --- | --- |
| Objetivo | Única porta para uma carreira |
| Responsabilidades | Criar, abrir, executar, avançar, partida ao vivo, consultar |
| Não é responsabilidade | Regra de negócio |
| Entradas | Comandos, consultas |
| Saídas | Visões, relatórios, erros |
| Interface pública | `New`, `Open`, `Execute`, `Advance`, `Match` (sessão ao vivo), consultas agrupadas por uso (`Squad`, `Market`, `Season`) |
| Eventos publicados | relatório de avanço |
| Eventos consumidos | nenhum |
| Pode depender de | world, save, orders, módulos de domínio |
| Não pode depender de | desktop |
| Persistência | nenhuma própria |
| Testes | jornada completa sem tela |
| Métricas | duração do comando |
| Exemplo | `career.Open(path)` |
| Quando nasce | F2 |

## pack (público)

| Campo | Valor |
| --- | --- |
| Objetivo | Formato dos pacotes |
| Responsabilidades | Ler, validar, versionar |
| Não é responsabilidade | Gerar conteúdo |
| Entradas | Arquivo de pacote |
| Saídas | Pacote válido ou erros |
| Interface pública | `Load`, `Validate` |
| Eventos publicados | nenhum |
| Eventos consumidos | nenhum |
| Pode depender de | money, gamedate |
| Não pode depender de | módulos de domínio |
| Persistência | arquivo somente leitura |
| Testes | contrato com pacotes antigos |
| Métricas | tempo de carga |
| Exemplo | `pack.Validate(p)` |
| Quando nasce | F1 |

## world

| Campo | Valor |
| --- | --- |
| Objetivo | Fazer o tempo passar |
| Responsabilidades | Executar ordens, ordem das rotinas, montar a ficha (elegibilidade e estádio), chamar `Tick` por data, virada |
| Não é responsabilidade | Regras dos domínios |
| Entradas | Estado, até quando avançar |
| Saídas | Relatório |
| Interface pública | `Advance`, `Dispatch(order)` |
| Eventos publicados | SeasonEnded |
| Eventos consumidos | todos os eventos de domínio |
| Pode depender de | todos os módulos de domínio, match, orders, facts |
| Não pode depender de | save |
| Persistência | data atual |
| Testes | 10 temporadas, tudo ou nada |
| Métricas | tempo por semana e temporada |
| Exemplo | `Advance(UntilNextMatch)` |
| Quando nasce | F1 (mínimo), F2 |

## people

| Campo | Valor |
| --- | --- |
| Objetivo | Pessoas e seu corpo |
| Responsabilidades | Atributos, evolução, condição, lesão, moral, base, aposentadoria |
| Não é responsabilidade | Contrato, salário, escalação |
| Entradas | Treino, resultado de partida |
| Saídas | Perfis |
| Interface pública | `Train`, `ApplyMatch`, `Profile`, `Tick(date)` |
| Eventos publicados | PlayerInjured, PlayerRetired |
| Eventos consumidos | nenhum |
| Pode depender de | ids, rng, gamedate, facts |
| Não pode depender de | market, finance, team |
| Persistência | seção `people` |
| Testes | curvas em lote |
| Métricas | evolução média por idade |
| Exemplo | `ApplyMatch(effects)` |
| Quando nasce | F1 |

## club

| Campo | Valor |
| --- | --- |
| Objetivo | O clube como instituição |
| Responsabilidades | Instalações, estádio, torcida, diretoria, reputação |
| Não é responsabilidade | Caixa |
| Entradas | Resultados, investimentos |
| Saídas | Situação do clube |
| Interface pública | `Upgrade`, `React`, `Profile` |
| Eventos publicados | BoardVerdict |
| Eventos consumidos | via world |
| Pode depender de | ids, money, gamedate, finance, facts |
| Não pode depender de | market, ai |
| Persistência | seção `club` |
| Testes | limites de humor e reputação |
| Métricas | distribuição de reputação |
| Exemplo | `React(result)` |
| Quando nasce | F3 |

## finance

| Campo | Valor |
| --- | --- |
| Objetivo | O dinheiro |
| Responsabilidades | Lançamentos, orçamento, reserva |
| Não é responsabilidade | Decidir o que comprar |
| Entradas | Pedidos de reserva e pagamento |
| Saídas | Saldos, recusas |
| Interface pública | `Reserve`, `Commit`, `Release`, `Post`, `Tick(date)` (salários) |
| Eventos publicados | BudgetExceeded |
| Eventos consumidos | nenhum |
| Pode depender de | ids, money, gamedate, facts |
| Não pode depender de | outros domínios |
| Persistência | seção `finance` (razão vai para o histórico, que só cresce) |
| Testes | propriedades do razão |
| Métricas | clubes insolventes em 30 temporadas |
| Exemplo | `Reserve(club, amount)` |
| Quando nasce | F3 |

## competitions

| Campo | Valor |
| --- | --- |
| Objetivo | Regulamentos e resultados oficiais |
| Responsabilidades | Calendário, tabela, fases, suspensão, inscrições, convocação |
| Não é responsabilidade | Simular jogo |
| Entradas | Regulamento, resultados |
| Saídas | Rodadas, classificação |
| Interface pública | `Schedule`, `Record`, `Table`, `Eligible(club, date)` |
| Eventos publicados | RoundClosed, ChampionDecided |
| Eventos consumidos | nenhum |
| Pode depender de | ids, rng, gamedate, facts |
| Não pode depender de | market, finance |
| Persistência | seção `competitions` |
| Testes | desempates, acesso, calendário sem choque |
| Métricas | tempo de tabela |
| Exemplo | `Record(result)` |
| Quando nasce | F1 |

## team

| Campo | Valor |
| --- | --- |
| Objetivo | O elenco em uso |
| Responsabilidades | Escalação, tática, hierarquia, promessas; o elenco em si vem dos contratos ativos de `market` |
| Não é responsabilidade | Contrato |
| Entradas | Escolhas do técnico e lista de elegíveis |
| Saídas | Titulares válidos |
| Interface pública | `SetLineup(xi, eligible)`, `SetTactics`, `Forget(person)` |
| Eventos publicados | PromiseBroken |
| Eventos consumidos | via world |
| Pode depender de | ids, gamedate, people, facts |
| Não pode depender de | market |
| Persistência | seção `team` |
| Testes | nenhum lesionado ou suspenso titular |
| Métricas | escalações inválidas recusadas |
| Exemplo | `SetLineup(club, xi)` |
| Quando nasce | F2 |

## scouting

| Campo | Valor |
| --- | --- |
| Objetivo | Conhecimento imperfeito |
| Responsabilidades | Observação, relatório, incerteza |
| Não é responsabilidade | Revelar verdade absoluta |
| Entradas | Observações |
| Saídas | Visões |
| Interface pública | `Assign`, `View`, `Tick(date)` |
| Eventos publicados | ReportReady |
| Eventos consumidos | nenhum |
| Pode depender de | ids, rng, gamedate, people, facts |
| Não pode depender de | market |
| Persistência | seção `scouting` |
| Testes | visão nunca vaza valor oculto |
| Métricas | erro médio da estimativa |
| Exemplo | `View(club, person)` |
| Quando nasce | F3 |

## market

| Campo | Valor |
| --- | --- |
| Objetivo | Negociar e contratar |
| Responsabilidades | Proposta, resposta, contrato, empréstimo, pré-contrato; contratos ativos definem o elenco; guarda o registro do negócio |
| Não é responsabilidade | Calcular caixa |
| Entradas | Propostas, respostas |
| Saídas | Negócio fechado ou motivo |
| Interface pública | `Check`/`Apply` de proposta, resposta e fechamento, `Tick(date)` (vencimentos) |
| Eventos publicados | PlayerTransferred, ContractExpired |
| Eventos consumidos | nenhum |
| Pode depender de | ids, finance, team, people, scouting, club, facts |
| Não pode depender de | ai |
| Persistência | seção `market` |
| Testes | os invariantes da transferência |
| Métricas | transferências por janela |
| Exemplo | `Finalize(deal)` |
| Quando nasce | F3 |

## ai

| Campo | Valor |
| --- | --- |
| Objetivo | Decidir pelos outros clubes |
| Responsabilidades | Metas, escalação, contratação |
| Não é responsabilidade | Alterar estado |
| Entradas | Visões |
| Saídas | Ordens |
| Interface pública | `Decide(club, views) []orders.Order` |
| Eventos publicados | nenhum |
| Eventos consumidos | nenhum |
| Pode depender de | ids, orders, tipos de visão de scouting e competitions, rng |
| Não pode depender de | save, world, métodos que alteram estado |
| Persistência | só estratégia do clube |
| Testes | comportamento em lote |
| Métricas | decisões por segundo |
| Exemplo | `Decide(club, view)` |
| Quando nasce | F3 |

## narrative

| Campo | Valor |
| --- | --- |
| Objetivo | Contar o que aconteceu |
| Responsabilidades | Notícia, recorde, prêmio, história |
| Não é responsabilidade | Mudar o mundo |
| Entradas | Eventos |
| Saídas | Textos (chaves + dados) |
| Interface pública | `Handle`, `Feed` |
| Eventos publicados | nenhum |
| Eventos consumidos | fatos definidos em `facts` |
| Pode depender de | ids, gamedate, facts |
| Não pode depender de | todos os demais domínios |
| Persistência | seção `narrative` |
| Testes | mesma entrada, mesma notícia |
| Métricas | itens por temporada |
| Exemplo | `Handle(events)` |
| Quando nasce | F3 (mínimo) |

## save

| Campo | Valor |
| --- | --- |
| Objetivo | Gravar e abrir carreiras |
| Responsabilidades | Arquivo SQLite, seções versionadas por módulo, histórico que só cresce, backup |
| Não é responsabilidade | Regra de negócio |
| Entradas | Seções em bytes e registros de histórico |
| Saídas | Arquivo |
| Interface pública | `Write(sections, history)`, `Read`, `History(subject, período)` |
| Eventos publicados | nenhum |
| Eventos consumidos | nenhum |
| Pode depender de | ids, gamedate |
| Não pode depender de | qualquer módulo de domínio |
| Persistência | arquivo da carreira |
| Testes | arquivo antigo abre; falha preserva |
| Métricas | tempo e tamanho do save |
| Exemplo | `Write(path, sections, history)` |
| Quando nasce | F1 |

## ids, money, rng, gamedate, orders, facts

| Campo | Valor |
| --- | --- |
| Objetivo | Folhas sem regra de futebol |
| Responsabilidades | Identificadores; centavos; gerador com semente; datas; formatos de pedido e de fato |
| Não é responsabilidade | Qualquer decisão |
| Entradas | valores |
| Saídas | valores |
| Interface pública | tipos e operações |
| Eventos publicados | nenhum |
| Eventos consumidos | nenhum |
| Pode depender de | entre si e biblioteca padrão |
| Não pode depender de | módulos com regra |
| Persistência | nenhuma |
| Testes | propriedades |
| Métricas | — |
| Exemplo | `orders.MakeOffer{...}` |
| Quando nasce | F1 |

## bindings (dinastor-desktop)

| Campo | Valor |
| --- | --- |
| Objetivo | Ligar tela e núcleo |
| Responsabilidades | Expor `career` ao TypeScript, traduzir erros |
| Não é responsabilidade | Regra de negócio |
| Entradas | Chamadas da tela |
| Saídas | DTOs |
| Interface pública | um método por comando ou consulta |
| Eventos publicados | progresso do avanço |
| Eventos consumidos | nenhum |
| Pode depender de | career |
| Não pode depender de | match, pacotes internos |
| Persistência | configurações do app |
| Testes | contrato dos DTOs |
| Métricas | latência por chamada |
| Exemplo | `Squad(clubID)` |
| Quando nasce | F2 |

## frontend (dinastor-desktop)

| Campo | Valor |
| --- | --- |
| Objetivo | Mostrar e coletar |
| Responsabilidades | Telas, componentes, idioma, acessibilidade |
| Não é responsabilidade | Regra de negócio |
| Entradas | DTOs |
| Saídas | Comandos |
| Interface pública | gerada pelo Wails |
| Eventos publicados | nenhum |
| Eventos consumidos | progresso |
| Pode depender de | bindings |
| Não pode depender de | rede |
| Persistência | preferências |
| Testes | Vitest e fluxos principais |
| Métricas | tempo de abrir telas |
| Exemplo | tela de elenco |
| Quando nasce | F2 |

## packtool (dinastor-data)

| Campo | Valor |
| --- | --- |
| Objetivo | Produzir pacotes |
| Responsabilidades | Gerar mundo fictício, importar fonte autorizada, validar |
| Não é responsabilidade | Ser dono do formato |
| Entradas | Fontes, semente |
| Saídas | Pacote |
| Interface pública | linha de comando |
| Eventos publicados | nenhum |
| Eventos consumidos | nenhum |
| Pode depender de | career/pack |
| Não pode depender de | internos do career |
| Persistência | arquivos |
| Testes | pacote gerado passa em `Validate` |
| Métricas | erros por importação |
| Exemplo | `packtool generate` |
| Quando nasce | F1 |
