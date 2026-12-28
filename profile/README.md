# Mills Ecosystem

Mills reúne frameworks e bibliotecas para desenvolver aplicações em Moi. Cada componente tem seu próprio repositório, ciclo de versões e testes. O código dos frameworks é escrito em Moi.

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

## Aplicações e HTTP

| Projeto | Função |
| --- | --- |
| [Mills Lifecycle](https://github.com/mills-ecosystem/mills-lifecycle) | Inicialização ordenada, reversão e encerramento |
| [Mills DI](https://github.com/mills-ecosystem/mills-di) | Provedores tipados por aplicação, escopo ou resolução |
| [Mills HTTP](https://github.com/mills-ecosystem/mills-http) | Roteamento, requisições e respostas em memória |
| [Mills Headers](https://github.com/mills-ecosystem/mills-headers) | Campos HTTP indexados com múltiplos valores |
| [Mills Cookies](https://github.com/mills-ecosystem/mills-cookies) | Leitura, emissão e expiração de cookies |
| [Mills HTTP Errors](https://github.com/mills-ecosystem/mills-http-errors) | Falhas tipadas e respostas JSON de erro |
| [Mills JWT](https://github.com/mills-ecosystem/mills-jwt) | Perfil experimental de assinatura e validação HS256 |

Cada pacote pode ser compilado separadamente. O [exemplo de sessão](https://github.com/mills-ecosystem/mills-http/blob/master/example/Session.moi) mostra como combinar HTTP, cookies, erros e JWT.

## Próximas áreas

Bibliotecas de baixo nível para áudio, memória e processos estão planejadas. Os pacotes deverão declarar as plataformas suportadas e explicitar quem controla e libera cada recurso.
