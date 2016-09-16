## Table creation
### Data types
#### Field: trx_id
`trx_id` in InnoDB is 64 bit unsigned:
```
typedef ib_uint64_t ib_id_t;
typedef ib_id_t	trx_id_t;
```
##### `trx_id` field is `BIGINT UNSIGNED`

#### Fields: begin_ts, commit_ts
##### These fields are **TIMESTAMP(6)**

#### Field: concurr_trx
MySQL blob types:

* `TINYBLOB` holds 2^8 bytes, can hold < 2^5 (32) trx_ids
* `BLOB` holds 2^16 bytes, can hold < 2^13 (8192) trx_ids
* `MEDIUMBLOB` holds 2^24 bytes, can hold < 2^21 (2 MiB) trx_ids
* `LONGBLOB` holds 2^32 bytes, can hold < 2^29 (0.5 GiB) trx_ids

From [Limits on InnoDB Tables](http://dev.mysql.com/doc/refman/5.7/en/innodb-restrictions.html):
> The limit on data-modifying transactions is now 96 * 1023 concurrent transactions that generate undo records.

##### The `MEDIUMBLOB` type looks most appropriate,
though it can hold much more than 100 KiB trx_ids...

### Creation query
```
CREATE TABLE VERSIONING_TRANSACTION_QUERY (
    trx_id BIGINT UNSIGNED NOT NULL PRIMARY KEY,
    begin_ts TIMESTAMP(6) NOT NULL,
    commit_ts TIMESTAMP(6) NOT NULL,
    concurr_trx MEDIUMBLOB,
    INDEX USING BTREE (begin_ts DESC),
    INDEX USING BTREE (commit_ts DESC))
ENGINE InnoDB;
```
### Code points
Since VTQ is **system** table, it should be created like any other system tables.

#### Installation procedure
System tables in MariaDB are created with `scripts/mysql_system_tables.sql`.

This SQL code is called from `mysql_install_db` ([mysql_install_db.sh:431](https://github.com/natsys/mariadb_10.2/blob/9fc45f89f5131d3c78290313f3cb8945247e7d0c/scripts/mysql_install_db.sh#L431)).

#### Upgrade procedure
The scripts

* `mysql_system_tables.sql`,
* `mysql_system_tables_fix.sql`
* and `mysql_performance_tables.sql`

are concatenated to `mysql_fix_privilege_tables.sql` and then `mysql_fix_privilege_tables_sql.c` is generated.

This code is executed from `run_sql_fix_privilege_tables()` ([mysql_upgrade.c:1136](https://github.com/natsys/mariadb_10.2/blob/9fc45f89f5131d3c78290313f3cb8945247e7d0c/client/mysql_upgrade.c#L1136)).

There is nothing special to do about the upgrade since it will automatically invoke `CREATE TABLE IF NOT EXISTS` from `mysql_system_tables.sql`.

### Open questions
* Does it have to create VTQ if INNODB_ENGINE is absent?

## Table update
Table should never recieve row update. Only new row creation. We should protect DML statements from modifying existing rows.

From HLD:
> Table should contain only transactions that changed at least one system
versioned table.

We get into COMMIT and check if it changed at least 1 versioned table. In this case we add a row to VTQ table. VTQ change should be consistent, i.e. it should be added to the original COMMIT.

From HLD:
> For all transactions with `trx_id` < min(concurr_trx)
we can assume that ...

On setting `concurr_trx` we should find minimal `trx_id` and put it as first element. We should rely on the fact that all the rest elements in `concurr_trx` are greater than first element.

### Development tasks
1. Insert record to VTQ on first versioned insert/update (`insert_rec_for_system_versioning`)
2. Store `commit_ts` locations of inserted record (both clustered index and REDO log locations must be stored)
3. On commit update `commit_ts` field from stored locations

### Code points
FIXME

### Related API
#### fill_record_n_invoke_before_triggers()
>   Fill fields in list with values from the list of items and invoke
  before triggers.

#### row_mysql_store_col_in_innobase_format()
> Stores a non-SQL-NULL field given in the MySQL format in the InnoDB format.
The counterpart of this function is row_sel_field_store_in_mysql_format() in
row0sel.cc.
@return	up to which byte we used buf in the conversion */

#### From `handler.h`:
```
  TableRecordFormat
  =================
  [Warning: this description is work in progress and may be incomplete]
  The table record is stored in a fixed-size buffer:

    record: null_bytes, column1_data, column2_data, ...

  The offsets of the parts of the buffer are also fixed: every column has
  an offset to its column{i}_data, and if it is nullable it also has its own
  bit in null_bytes.

  The record buffer only includes data about columns that are marked in the
  relevant column set (table->read_set and/or table->write_set, depending on
  the situation).
  <not-sure>It could be that it is required that null bits of non-present
  columns are set to 1</not-sure>

  ...
```

#### use_all_columns()
Sets `read_set` and `write_set` to ON for all columns.

## Table access
### Code points
FIXME
