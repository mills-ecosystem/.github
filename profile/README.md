# Mills Ecosystem

Mills reúne frameworks e bibliotecas para desenvolver aplicações em Moi. Cada componente tem seu próprio repositório, ciclo de versões e testes. A primeira família é a de persistência.

## Persistência

| Projeto | Papel |
| --- | --- |
| [Mills Persistence Framework](https://github.com/mills-ecosystem/mills-persistence-framework) | Conexões, transações e repositórios tipados no pacote mills.persistence |
| [SqlMl](https://github.com/mills-ecosystem/SqlMl) | Inspeção de esquema e geração de SQL e mapeadores em tempo de build |
| [SqliteMl](https://github.com/mills-ecosystem/SqliteMl) | Leitura de snapshots SQLite por rowid |
| [PgMl](https://github.com/mills-ecosystem/PgMl) | PostgreSQL com suporte limitado de autenticação |
| [MySqlMl](https://github.com/mills-ecosystem/MySqlMl) | MySQL experimental com parâmetros binários |
| [MsSqlMl](https://github.com/mills-ecosystem/MsSqlMl) | SQL Server sobre canal TDS autenticado |
| [OracleMl](https://github.com/mills-ecosystem/OracleMl) | Adaptador Oracle que requer canal autenticado e codec TTC |

Os drivers implementam os contratos de banco da biblioteca padrão de Moi. Para começar com dados locais, use o exemplo SQLite do SqlMl. Consulte os limites de protocolo e autenticação em cada repositório antes de escolher o driver.

## Próximas áreas

O escopo do Mills também inclui ferramentas para APIs e bibliotecas de baixo nível para áudio, memória e processos. Essas áreas estão planejadas. Os pacotes deverão declarar as plataformas suportadas e explicitar quem controla e libera cada recurso.
