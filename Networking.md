# Networking

We implement the [PostgreSQL Wire Protocol](https://www.postgresql.org/docs/current/static/protocol.html) as a network interface. The server component is built around `boost::asio::ip::tcp` for the socket management.

### Running the Hyrise server

1. Start the server: `./build/hyriseServer [port]` (run `./build/hyriseServer --help` to get a list of possible parameters)
1. To connect to it, run `psql -h localhost -p [port]` or use one of the example clients ([C++ client using pqxx](https://gist.github.com/toniSta/9ec645985c497dd19b616f70c0e9a5c5), [Python client using psycopg2](https://gist.github.com/toniSta/801cc221b8a8c1184ead88528c26a7b4))


```
> ./build/hyriseServer &
[1] 25190
1& > psql -h localhost
psql (11.5 (Ubuntu 11.5-0ubuntu0.19.04.1), server 12)
WARNING: psql major version 11, server major version 12.
         Some psql features might not work.
Type "help" for help.

toni=> CREATE TABLE TEST_TABLE(A int);
 OK 
----
(0 rows)

toni=> INSERT INTO TEST_TABLE VALUES(1);
INSERT 0 1
toni=> SELECT * FROM TEST_TABLE;
 A 
---
 1
(1 row)
```

### Supported/Unsupported operations

Supported:

- All SQL statements supported by Hyrise
- Prepared Statements (named + unnamed)

Unsupported:

- Transactions: currently the parser does not understand "begin", "commit", "rollback". Therefore, use autocommit mode for client connections. Statements will be executed immediately.
- SQL CURSOR operations: cursors operate on so called *portals*. However, CURSORs are currently not supported by Hyrise. Nevertheless, the PostgreSQL Wire Protocol relies on those portals when it comes to execution of prepared statements. Therefore, the Hyrise server implements some basic operations on unnamed portals.
- Predefinition of a prepared statements parameter types: the PostgreSQL C-library allows to specify the data types of parameters. We do not support this.
- Multiple prepared statements at once: neither the PostgreSQL Wire Protocol nor Hyrise supports this.

## TODOs:

### Error handling

### Implementation

- documentation in file

#### Thread-Model

- synchronous operations

#### Buffer


### Further development

### Benchmarks (?)
