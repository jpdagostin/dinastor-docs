# Roadmap

**Onde estamos:** planejamento aprovado em 24/12/2026. F0 em andamento, repositórios públicos no GitHub desde 24/12/2026.

## F0
- [x] Cinco repositórios Git locais
- [x] Motor: `Simulate` determinístico (mínimo, não calibrado): 1,6 µs por partida num Apple M2
- [x] Semana com 100 mil jogadores: média 6 ms, pior 14 ms (meta: 15 s). Piso: sem IA, mercado, finanças ou gravação
- [x] Aplicativo vazio empacota no macOS e abre com a rede bloqueada
- [ ] Instalar e abrir no Windows sem rede (não testado)
- [x] CI verde no GitHub em match, career e desktop (o desktop compila e testa no Windows)

## Pendências do dono
- [x] Nome: Dinastor ([NOME.md](NOME.md)); buscas e registro pendentes

## Fases (por critério, sem datas)
| Fase | Entrega | Pronta quando |
| --- | --- | --- |
| F0 Fundação | repos, CI, protótipos | 100 mil jogadores avançam uma semana na meta; app vazio instala e abre sem rede |
| F1 Núcleo | match, people, competitions, world mínimo, save, pack, simcli | liga roda 10 temporadas sem tela |
| F2 Fatia vertical | team, world completo, career, partida ao vivo, primeiras telas | uma temporada jogável |
| F3 MVP | finance, club, scouting, market, ai, narrative mínimo | 30 temporadas estáveis |
| F4 Acesso antecipado | imprensa, premiações, funcionários, editor, inglês | saves compatíveis entre versões |
| F5 1.0 | vários países, continentais, seleções | metas com o mundo grande |
| F6 Expansão | motor 2D, pacotes licenciados, outras plataformas | caso a caso |

**MVP:** um país fictício, 4 divisões de 20 clubes, copa, estaduais simplificados, cerca de 2.500 jogadores, PC offline em português, um jogador.

## Plano de implementação do MVP
1. Criar os repositórios com os arquivos de governança e a CI.
2. `match`: `Simulate` com teste de determinismo e benchmark.
3. `career`: `pack`, gerador mínimo no `data`, liga de pontos corridos no `simcli`.
4. `save`: gravar, reabrir, continuar com o mesmo resultado.
5. `desktop`: instalar, abrir offline, ver elenco e tabela.
6. Escalar e jogar uma rodada pela tela.
7. Finanças e mercado, com os testes da transferência.
8. Scouting, IA, virada de temporada.
9. Balanceamento em lote e testadores.

Cada passo termina executável.

## Evolução
| De | Para | O que preserva o contrato |
| --- | --- | --- |
| uma competição | centenas | regulamento é dado |
| partida em texto | 2D | a tela lê os eventos do motor |
| dados fictícios | fontes externas | só o `packtool` muda |
| SQLite | outro banco | troca do adapter de `save` |
| um jogador | multiplayer | comandos serializáveis; ainda sem promessa |
| módulo interno | biblioteca | já tem pacote e interface próprios |

## Custos
| Item | Custo |
| --- | --- |
| GitHub com repositórios públicos | gratuito |
| Minutos de Actions | sem cobrança em repositórios públicos com runners padrão |
| Apple Developer | US$ 99 por ano |
| Steam Direct | US$ 100 por jogo |
| Domínios, registro de marca, parecer jurídico | a cotar |

## Trade-offs aceitos
- Multirepo custa versões e PRs em sequência.
- Motor em repositório próprio só se paga se a interface dele ficar estável.
- Estado em memória pode pesar com o mundo grande.
- Wails v3 é recente.
- Sem servidor, não há correção remota de dados.
