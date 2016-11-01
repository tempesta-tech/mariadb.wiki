## VTQ table
* TRX_ID
* COMMIT_ID
* TRANSACTION_TYPE: **RR** for Repeatable Read, **RC** for Read Committed;
* BEGIN_TS
* COMMIT_TS

## SELECT algorithms
### Functions
#### TRX_SEES(TX1, TX0)
Returns **true** if **TX1** sees **TX0** and **TX1** != **TX0**.
```sql
create function TRX_SEES(TRX_ID1 bigint unsigned, TRX_ID0 bigint unsigned)
returns bool
begin
    declare COMMIT_ID1 bigint unsigned default COMMIT_ID(TRX_ID1);
    declare COMMIT_ID0 bigint unsigned default COMMIT_ID(TRX_ID0);
    declare TRANS_TYPE1 enum('RR', 'RC') default TRANSACTION_TYPE(TRX_ID1);
    declare TRANS_TYPE0 enum('RR', 'RC') default TRANSACTION_TYPE(TRX_ID0);
end
```

#### TRX_SEES_EQ(TX1, TX0)
Returns **true** if **TX1** sees **TX0** or **TX1** == **TX0**.

### `select from versioned as of timestamp T0`
1. Get latest commit not later than **T0** *(latest_trx, latest_commit)*:
    ```sql
    select TRX_ID, max(COMMIT_ID) from VTQ where COMMIT_TS <= T0 into (latest_trx, latest_commit);
    ```

2. Select records in queried table which transaction was before or was **latest_trx** and made defunct by transaction after **latest_test**:
    ```sql
    select * from versioned where TRX_SEES_EQ(latest_trx, sys_trx_start) and TRX_SEES(sys_trx_end, latest_trx);
    ```

## Ordering of concurrent transactions
### Definintion
* RR: Repeatable Read, transaction opens Read View at first read;
* RC: Read Committed, transaction opens Read View at each read.

### Case 0, pure RR
1. rrA started
2. rrB started
3. rrA or rrB finished
4. rrB or rrA finished

#### A and B don't see each other => order doesn't matter

### Case 1, pure RC
1. rcA started
2. rcB started
3. rcA finished
4. rcB finished

#### B sees A => A, B

### Case 2, pure RC
1. rcA started
2. rcB started
3. rcB finished
4. rcA finished

#### A sees B => B, A

### Case 3, mixed
1. rrA started
2. rcB started
3. rcB finished
4. rrA finished

#### A and B don't see each other => order doesn't matter

### Case 4, mixed
1. rrA started
2. rcB started
3. rrA finished
4. rcB finished

#### B sees A => A, B

## Rules of ordering
1. If two RR transactions run concurrently, order of them doesn't matter;
2. If in two concurrent transactions RC finishes second, then it goes second.