# Mills Ecosystem

Mills reúne frameworks e bibliotecas para desenvolver aplicações em Moi. Cada componente tem seu próprio repositório, ciclo de versões e testes. O código dos frameworks é escrito em Moi.

## Persistência

| Projeto | Papel |
| --- | --- |
| [mills.persistence.database](https://github.com/mills-ecosystem/mills-persistence-database) | Conexões diretas pelo DatabaseDriver da Moi e escopos de transação |
| [Mills Persistence Framework](https://github.com/mills-ecosystem/mills-persistence-framework) | Conexões, transações e repositórios tipados no pacote mills.persistence |
| [SqlMl](https://github.com/mills-ecosystem/SqlMl) | Inspeção de esquema e geração de SQL e mapeadores em tempo de build |
| [SqliteMl](https://github.com/mills-ecosystem/SqliteMl) | Leitura de snapshots SQLite por rowid |
| [PgMl](https://github.com/mills-ecosystem/PgMl) | PostgreSQL com suporte limitado de autenticação |
| [MySqlMl](https://github.com/mills-ecosystem/MySqlMl) | MySQL experimental com parâmetros binários |
| [MsSqlMl](https://github.com/mills-ecosystem/MsSqlMl) | SQL Server sobre canal TDS autenticado |
| [OracleMl](https://github.com/mills-ecosystem/OracleMl) | Adaptador Oracle que requer canal autenticado e codec TTC |

Os drivers implementam os contratos de banco da biblioteca padrão de Moi. Para começar com dados locais, use o exemplo SQLite do SqlMl. Consulte os limites de protocolo e autenticação em cada repositório antes de escolher o driver.

## Aplicações e segurança

| Pacote | Função |
| --- | --- |
| [mills.core](https://github.com/mills-ecosystem/mills-core) | Ciclo de vida, DI tipada e liberação de serviços |
| [mills.web](https://github.com/mills-ecosystem/mills-web) | Roteamento HTTP, requests, responses, headers, cookies e erros |
| [mills.security.web](https://github.com/mills-ecosystem/mills-security-web) | Autenticação de rotas, autorização por escopo e verificação de origem |
| [mills.security.web.jwt](https://github.com/mills-ecosystem/mills-security-web/tree/master/jwt) | Perfil experimental de JWT HS256 |

Core, Web e Security Web usam o Logger da biblioteca padrão da Moi. Core e Web funcionam de forma independente. [O exemplo protegido](https://github.com/mills-ecosystem/mills-security-web/blob/master/tests/Contracts.moi) combina Web com o JWT incorporado ao Security Web. O subpacote JWT pode ser compilado isoladamente.

## Próximas áreas

Bibliotecas de baixo nível para áudio, memória e processos estão planejadas. Os pacotes deverão declarar as plataformas suportadas e explicitar quem controla e libera cada recurso.
