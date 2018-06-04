# Networking

We implement the (Postgres Wire Protocol)[https://www.postgresql.org/docs/current/static/protocol.html] as a network interface. To start the server, simply run `./build/hyriseServer [port]`. To connect to it, run `psql -h localhost -p [port]`. We suggest to run the server as a background process so that you can see its output:

```
> ./build/hyriseServer 1234 &
[1] 25190
[PERF] Hyrise is running as a debug build. at src/lib/utils/performance_warning.cpp:13
	Performance can be affected. This warning is only shown once.

1& > /usr/local/Cellar/libpq/10.3/bin/psql -h localhost -p 1234
psql (10.3, server 9.5)
Type "help" for help.

markus=> load src/test/tables/int.tbl myfirstnetworktable;
Successfully loaded myfirstnetworktable
markus=> SELECT * FROM myfirstnetworktable;

Compilation time (µs): 384
Execution time (µs): 293
   a
-------
   123
  1234
 12345
(3 rows)
```

## Implementation

The server component is built around `boost::asio::ip::tcp` for the socket management and `boost::future` for handling the asynchronous parts.