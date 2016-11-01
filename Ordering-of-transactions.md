## VTQ table
* TRX_ID
* COMMIT_ID
* TRANSACTION_TYPE
* BEGIN_TS
* COMMIT_TS

## SELECT algorithms
### `select from versioned as of timestamp T0`
1. Get latest commit not later than **T0** *(latest_commit)*:
    ```sql
    select max(COMMIT_ID) from VTQ where COMMIT_TS <= T0 into latest_commit;
    ```

2. Select all records in queried table which was committed before or at **latest_commit** and made defunct after **latest_commit**:
    ```sql
    select * from versioned where commit_id(sys_trx_start) <= latest_commit and commit_id(sys_trx_end) > latest_commit;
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