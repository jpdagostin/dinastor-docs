# Domínios

Core: o que faz o jogo valer a pena. Supporting: necessário e próprio do futebol. Generic: resolvido por ferramenta comum.

## Contextos

| Contexto | Tipo | Dono | Entra em |
| --- | --- | --- | --- |
| Partidas | Core | match | MVP |
| Calendário e mundo | Core | world | MVP |
| Jogadores | Core | people | MVP |
| Transferências | Core | market | MVP |
| Contratos | Core | market | MVP |
| Competições | Core | competitions | MVP |
| Treinamentos | Core | people | MVP (simples) |
| Táticas | Supporting | team | MVP |
| Lesões | Supporting | people | MVP |
| Clubes | Supporting | club | MVP |
| Finanças | Supporting | finance | MVP |
| Instalações | Supporting | club | MVP (nível único) |
| Categorias de base | Supporting | people | MVP (geração anual) |
| Técnicos | Supporting | people | MVP (perfil) |
| Funcionários | Supporting | club | F4 |
| Torcida | Supporting | club | MVP (humor) |
| Reputação | Supporting | club | MVP |
| Imprensa | Supporting | narrative | F4 |
| Premiações | Supporting | narrative | F4 |
| Histórico | Supporting | narrative | MVP (campeões e artilheiros) |
| Seleções nacionais | Supporting | competitions | F5 |
| Scouting | Core | scouting | MVP |
| Persistência | Generic | save | MVP |
| Importação de dados | Generic | dinastor-data | MVP (gerador) |

## Relações
- `market` pede a `finance` reserva e pagamento; pede a `team` a remoção do elenco.
- `world` monta a ficha a partir de `people` e `team`, chama `match`, entrega o resultado a `competitions` e `people`.
- `ai` lê visões e usa os mesmos comandos do usuário.

## Jogador não é uma entidade global
Todos referenciam um `PersonID`. Cada contexto guarda só o seu.

| Informação | Dono | Observação |
| --- | --- | --- |
| Identidade, atributos, potencial | people | market lê visão |
| Condição, lesão, moral, evolução | people | match recebe cópia |
| Contrato, salário, valor, empréstimo | market | finance lê valores |
| Escalação, tática, promessa | team | ai comanda |
| Cartão, suspensão, estatística | competitions | alimentado pelo resultado |
| Desempenho na partida | match calcula; competitions guarda |  |
| Caixa, orçamento, reserva | finance | market pede reserva |
| O que um clube sabe | scouting | ai e tela só veem isso |
| Notícia, recorde | narrative |  |
| Data do jogo | world |  |

## Linguagem ubíqua
| Termo | Significado |
| --- | --- |
| Carreira | Um mundo em andamento |
| Pacote | Dados iniciais versionados |
| Ficha | Tudo que o motor precisa para uma partida |
| Semente | Número que torna o acaso reproduzível |
| Comando | Pedido de mudança, que pode ser recusado |
| Consulta | Leitura sem efeito |
| Reserva | Verba comprometida em negociação aberta |
| Visão | O que um clube sabe, com incerteza |
| Virada | Encerramento de temporada |
