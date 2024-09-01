# Identifying and Resolving Lock Contention in PostgreSQL: A Query to Detect Blocking and Waiting Queries


`SELECT`
  `waiting.pid AS waiting_pid,`
  `waiting.query AS waiting_query,`
  `blocking.pid AS blocking_pid,`
  `blocking.query AS blocking_query`
`FROM`
  `pg_stat_activity AS waiting`
  `JOIN pg_locks AS w_lock ON waiting.pid = w_lock.pid`
  `JOIN pg_locks AS b_lock ON w_lock.locktype = b_lock.locktype`
       `AND w_lock.database = b_lock.database`
       `AND w_lock.relation = b_lock.relation`
       `AND w_lock.page = b_lock.page`
       `AND w_lock.tuple = b_lock.tuple`
       `AND w_lock.virtualxid = b_lock.virtualxid`
       `AND w_lock.transactionid = b_lock.transactionid`
       `AND w_lock.classid = b_lock.classid`
       `AND w_lock.objid = b_lock.objid`
       `AND w_lock.objsubid = b_lock.objsubid`
       `AND w_lock.pid != b_lock.pid`
  `JOIN pg_stat_activity AS blocking ON blocking.pid = b_lock.pid`
`WHERE`
  `w_lock.granted AND NOT b_lock.granted;`


This PostgreSQL query is designed to identify blocking and waiting queries within the database. Blocking queries occur when one query holds a lock on a resource (like a table or row) that another query is waiting to acquire. This query helps in diagnosing issues related to lock contention by displaying the details of both blocking and waiting queries.

### Breakdown of the Query:

1. **Selection of Columns**:
    - `waiting.pid AS waiting_pid`: The process ID of the query that is waiting.
    - `waiting.query AS waiting_query`: The SQL text of the query that is waiting.
    - `blocking.pid AS blocking_pid`: The process ID of the query that is blocking the waiting query.
    - `blocking.query AS blocking_query`: The SQL text of the query that is blocking.
2. **From Clause**:
    - `pg_stat_activity AS waiting`: This system view shows the current activity of all processes (queries) in the PostgreSQL database. It is used here to identify the query that is waiting for a lock.
3. **Joining on `pg_locks`**:
    - `pg_locks AS w_lock`: This system view contains information about the locks held by active processes (queries). The `pg_stat_activity` is joined with `pg_locks` on the process ID (`waiting.pid = w_lock.pid`) to identify the lock that the waiting query is trying to acquire.
    - The subsequent join conditions match the properties of the lock (like `locktype`, `database`, `relation`, etc.) between the waiting lock (`w_lock`) and the blocking lock (`b_lock`).
    - The final condition in the join (`w_lock.pid != b_lock.pid`) ensures that the lock belongs to different processes (i.e., one is blocking the other).
4. **Joining with `pg_stat_activity` for Blocking Query**:
    - `JOIN pg_stat_activity AS blocking ON blocking.pid = b_lock.pid`: This join retrieves the activity details of the blocking process by matching the process ID (`pid`) from the blocking lock with the blocking query's process ID.
5. **Where Clause**:
    - `w_lock.granted AND NOT b_lock.granted`: The query filters for cases where the waiting lock is granted, but the blocking lock is not, indicating a blocking situation.

### Purpose:

This query is used for monitoring and troubleshooting locking issues in PostgreSQL. It helps database administrators quickly identify which queries are causing locks and which queries are waiting because of those locks. This information is crucial for resolving performance bottlenecks due to lock contention in the database.

