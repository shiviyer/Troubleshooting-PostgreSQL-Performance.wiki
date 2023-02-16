pid: process ID
now() - query_start: duration of the query in seconds
query: the text of the query being executed
pg_stat_activity: PostgreSQL view that displays the current activity of all server processes

This query only shows the currently active queries that have been running for more than 5 minutes and are not related to pg_stat_activity itself. You can adjust the time threshold by changing the value in the interval function.

Note that the pg_stat_activity view shows only the queries that are currently running or waiting for a lock. If a query has already completed, it will not be shown in the result of this query.