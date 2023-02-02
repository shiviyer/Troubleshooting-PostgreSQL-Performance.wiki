Python coe to analyze PostgreSQL slow query log, groups the queries by source, and prints the source, query text, latency, and number of times the query has been executed:

This code uses regular expressions to extract the relevant information from the slow query log file. The information is stored in two dictionaries, where the first dictionary's keys are the sources and the values are dictionaries containing the queries. The second dictionary's keys are the query text and the values are dictionaries containing the latency and count information. The code then loops through the dictionaries and prints the information for each source and query.

This is a simple example, and you may want to modify it to suit your specific needs, such as aggregating the information in different ways, or filtering out queries that don't meet certain criteria.

