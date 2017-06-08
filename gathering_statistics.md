## Gathering Statistics
One essential challenge is to decide when and how to update the statistics we curate. We expect it not to be feasible to always keep every statistic up-to-date.

### Periodically
Statistics could be updated periodically. Periods could either be based on time or events, e.g. every 1,000th modifying query (insert, update, delete).

> The query optimizer determines when statistics might be out-of-date by counting the number of data modifications since the
> last statistics update and comparing the number of modifications to a threshold. The threshold is based on the number of
> rows in the table or indexed view.  
> [SQL Server - Statistics](https://docs.microsoft.com/en-us/sql/relational-databases/statistics/statistics)

> The recommended approach to gathering optimizer statistics is to allow Oracle Database to automatically gather the
> statistics. Oracle Database gathers optimizer statistics on all database objects automatically and maintains those
> statistics as an automated maintenance task. The automated maintenance tasks infrastructure (known as AutoTask) schedules
> tasks to run automatically in Oracle Scheduler windows known as maintenance windows. By default, one window is scheduled
> for each day of the week. You can customize attributes of these maintenance windows, including start and end time,
> frequency, and days of the week. AutoTask schedules statistics gathering as an automated maintenance task in the
> maintenance windows to automatically collect optimizer statistics for all schema objects in the database for which there
> are no statistics or only stale statistics. This process is called automatic optimizer statistics collection.
>
> Automatic optimizer statistics collection gathers optimizer statistics by calling the
> DBMS_STATS.GATHER_DATABASE_STATS_JOB_PROC procedure. The GATHER_DATABASE_STATS_JOB_PROC procedure collects statistics on
> database objects when the object has no previously gathered statistics or the existing statistics are stale because the
> underlying object has been modified significantly (more than 10% of the rows).  
> [Managing Optimizer Statistics - Oracle](http://docs.oracle.com/cd/B28359_01/server.111/b28274/stats.htm#CIHDGIID)

### Result-based
Our operator concept would also allow us to update statistics based on intermediate results.  
Let's assume we have a simple query that just filters on one column. The optimizer estimates the expected cardinality of the result based on one or more statistics. If the estimate deviates significantly from the result, the optimizer could either update the statistic directly (if possible) or trigger an update for the statistic.  
With this technique we could also build up dependencies between two columns over time.  
Obviously, the feasibility of this approach heavily depends on the type of statistic.

### Sampling
> The most common misconception is that dynamic sampling can be used as a substitute for Optimizer statistics.
> The goal of dynamic sampling is to augment the existing statistics;
> it is used when regular statistics are not sufficient to get good quality cardinality estimates.  
> [...]  
> During the compilation of a SQL statement, the Optimizer decides whether to use dynamic sampling or not
> by considering whether the available statistics are sufficient to generate a good execution plan.
> If the available statistics are not enough, dynamic sampling will be used.
> It is typically used to compensate for missing or insufficient statistics that would otherwise lead to a very bad plan.
> For the case where one or more of the tables in the query does not have statistics,
> dynamic sampling is used by the Optimizer to gather basic statistics on these tables before optimizing the statement.
> The statistics gathered in this case are not as high a quality or as complete as
> the statistics gathered using the DBMS_STATS package.  
> [...]  
> The second scenario where dynamic sampling is used is when the statement contains a complex predicate expression,
> and extended statistics are not available, or cannot be used.  
> [Oracle - Understanding Optimizer Statistics](http://www.oracle.com/technetwork/database/bi-datawarehousing/twp-optimizer-stats-concepts-110711-1354477.pdf)