Multiple schemas for same table at different time points will burden client software.

Let's look at some ALTER operations:

    1. column rename;
    2. column reorder;
    3. column add;
    4. column drop, transform or split (add + drop);

1. When column is renamed from N0 to N1 for versioned table V, versioned DDL remembers old name N0 for time T0. Then client software must keep the knowledge of both names for V. To achieve data extraction it needs:
    ```sql
    select N0 from V for system_time as of T0;
    select N1 from V;
    ```
Different names at different timepoints require client software to know all these names at corresponding timepoints. This is significant complication. Much easier would be to just know the last name:
    ```sql
    select N1 from V for system_time as of T0;
    select N1 from V;
    ```

2. The same applies to column positions. When columns are reordered it is easier to keep all history in current order, than keep the knowledge about different orders at different time points.

3. When column is added there is nothing special about history. Previous time points will contain NULL value (there should be some special treatment decided for NOT NULL columns).

4. Data transormation or deletion means algorithmic changes. New algorithm treats data differently, so it may require some significant changes like these:

    - a) column drop due to data redundancy or move to another table;
    - b) data transformation (type change, data split to multiple columns or merged, etc).

For versioned DDL it means, that client code must keep all algorithms for each time point of such significant change. This is quite a burden in maintenance of such software. It would be better to just apply same transformation to history as well and treat history and current data by single algorithm. Case a) is trivial one -- it is easy to drop it or move to different table. Case b) is a bit more complex, f.ex. applying split transformation of field X to fields Y, Z:

```sql
update V set Y= get_Y(X), Z= get_Z(X);
alter table V drop column X;
```

For such manipulation there should be possiblity of versioned UPDATE:

```sql
update V set Y= get_Y(X), Z= get_Z(X) for system_time all;
```

Or if multiple versioned tables are used:

```sql
update V set Y= get_Y(X), Z= get_Z(X) from V inner join W on V.ID = W.V_ID for system_time all;
```

In case of both V and W versioned, W record must be retrieved according to time of V record.
