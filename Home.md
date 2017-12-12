# MariaDB System Versioning

System versioning is defined by [SQL:2011](https://en.wikipedia.org/wiki/SQL:2011).
System versioned tables contain historical data for all transactions ever run
against the table. Consider following example (note the new syntax extensions
`with system versioning`):

```sql
> create table t(x int) with system versioning;
> insert into t values (1);
> update t set x=2;
> delete from t;
```

Now the table `t` doesn't have any data:

```sql
> select * from t;
Empty set (0.00 sec)
```

However, the system versioned table stores all versions of the row and we can
query any of them:

```sql
> select * from t for system_time all;
+------+---------------+-------------+
| x    | sys_trx_start | sys_trx_end |
+------+---------------+-------------+
|    2 |          2323 |        2330 |
|    1 |          2320 |        2323 |
+------+---------------+-------------+
```

Note the invisible columns `sys_trx_stat` and `sys_trx_end`. The columns contain
transaction IDs for the appropriate row versions: `sys_trx_stat` describes which
transaction created the row version and `sys_trx_end` describes which
transaction deleted the row version. Besides the new hidden columns, the example
above uses `for system_time` syntax extension, which is also new.

This is the most trivial example. Of course you can rum much more complicated
historical queries.


# References

* [HLD: SYSTEM VERSIONING FOR MARIADB](https://github.com/natsys/mariadb/blob/master/Docs/flashback/spec.txt)
* [TR: SQL support for time-related information (PDF)](http://jtc1sc32.org/doc/N2401-2450/32N2439-text_for_ballot-PDTR_19075-2.pdf)
* [Temporal Table Usage Scenarios](https://msdn.microsoft.com/en-us/library/mt631669.aspx)
* [TECHNICAL PREVIEW: TEMPORAL QUERYING WITH ASOF](https://www.youtube.com/watch?v=bUqcDbrlDaw)

