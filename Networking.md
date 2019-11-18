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
- Predefinition of a prepared statement's parameter types: the PostgreSQL C-library allows to specify the data types of parameters. We do not support this.
- Multiple prepared statements at once: neither the PostgreSQL Wire Protocol nor Hyrise supports this.

### Implementation

A short description of the server specific classes can be found in `src/lib/server.hpp`:

https://github.com/hyrise/hyrise/blob/master/src/lib/server/server.hpp#L12-L26

#### Network socket interaction

The communication between the server and network socket is realized by [Boost.Asio](https://www.boost.org/doc/libs/1_70_0/doc/html/boost_asio/overview.html) using an asynchronous acceptor. The logic runs in a separate thread.

#### Thread model

Each connection runs within exactly one new thread. All operations within this thread are performed synchronously. When executing a query or prepared statement the tasks are submitted to the Hyrise scheduler.

#### Buffer management

Both read and write buffer are implemented as a circular buffer. This is realized by an `InputIterator` on an `std::array` of `char`s. Data received from the network device will be written into the `ReadBuffer`, data that is going to be sent to the client is written in the `WriteBuffer`. The `WriteBuffer`s size was determined experimentally. Therefore, we transmitted 1024 rows of the `lineitem` table and measured the query's round trip time (c.f. chart below). The `ReadBuffer` size mainly depends on the workload being executed. However, in order to determine a size, we used the average query size of the TPC-DS benchmark. Both sizes are set to 4096 Bytes.

<img src="https://github.com/hyrise/hyrise/wiki/figures/server_buffer_sizes.png" width=70%>

#### Error handling

During request handling different types of errors or might occur. Some of them are expected, others are based on invalid inputs for example. The way errors or exceptions are handled depend on their type. The main goals are (1) keeping the server running and (2) keeping the session alive. This is a list of possible errors and how they are handled:


- Transaction conflicts: statement execution was rolled back, since a conflict occurred (`SQLPipelineStatus::RolledBack`). This is not an error and might be expected. Nevertheless, a PostgreSQL error message with error code 40001 will be sent out.
- Client disconnects: at some point a client might close the connection unexpectedly. When reading or writing on a closed connection either boost handles this error or the amount of bytes read/written equals 0. In order to terminate the session, we throw a `ClientDisconnectException` in one of the buffers. This exception gets handled within the session object.
- Error during execution: An exception might happen during execution of a query or prepared statement thrown by a worker. Since it is not being caught within the worker it will cause the server to crash.
- Any other exception will be caught in the session object. The exception description is going to be send out as a PostgreSQL error message followed by a ReadyForQuery message. Already received packets will be handled anyway, since we do not know if a new query already arrived. In order to avoid sending out multiple ReadyForQuery message, we introduce a boolean flag that is going to be set in case of an error. It will be unset if a new query or prepared statement is going to be processed.

### Further development

This is a small collection of links and hints for further development of the server component.

#### Useful links

A good documentation about message formats can be found [here](https://www.postgresql.org/docs/12/protocol-message-formats.html).

Fields for error messages are documented here [here](https://www.postgresql.org/docs/12/protocol-error-fields.html).

The official documentation of the message flow is available [here](https://www.postgresql.org/docs/12/protocol-flow.html).

A good summary of the message flow and also message fields can be found [here](https://www.pgcon.org/2014/schedule/attachments/330_postgres-for-the-wire.pdf).


#### Misc

A good tool for implementing new protocol features is [Wireshark](https://www.wireshark.org/). It captures and analyzes network traffic on a specified network device and understands the PostgreSQL Wire Protocol (cf. figure below). If the Hyrise server is started on the default port (same as PostgreSQL's default port: 5432) Wireshark detects the protocol automatically. Otherwise, you have to set it manually. As soon as you want to analyze PostgreSQL's network traffic make sure to disable SSL. This can be done easily in PSQL via `psql -h localhost "sslmode=disable"` or within the client script respectively.

<img src="https://github.com/hyrise/hyrise/wiki/figures/wireshark_pg_protocol.png" width=70%>

### Benchmarks

This section shows Hyrise' server performance compared to other established database systems. The benchmarks were performed on a machine with 240 logical cores, 6 TB of main memory, using a 1 Gbit Ethernet connection.

Effective: July 2019 (performance might have changed until today)

To compare the latency of the systems we used a simple query (`SELECT 1;` in relational DBs and `{'1': 1}` in MongoDB). Results are shown below.

<img src="https://github.com/hyrise/hyrise/wiki/figures/server_latency_comparison.png" width=70%>

To measure the throughput of the systems we selected 1024 rows of the `lineitem` table using one client. See graphic below.

<img src="https://github.com/hyrise/hyrise/wiki/figures/server_throughput_comparison.png" width=70%>
