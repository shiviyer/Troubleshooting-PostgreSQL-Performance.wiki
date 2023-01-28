# Welcome to the Troubleshooting-PostgreSQL-Performance wiki!


**### # PSQL-Top-Idx.py**

### **Python script to monitor top 50 indexes in PostgreSQL by Disk I/O in real-time: **This script will run indefinitely and will print the top 50 indexes sorted by disk I/O usage every 10 seconds. The pg_statio_user_indexes view contains statistics about the usage of indexes, including the number of blocks read and hit. The query selects the index name, blocks read, and blocks hit and orders them by the sum of blocks read and hit in descending order. It then limits the results to the top 50.

Please note that you will need to replace the hostname, port, user, password, and database in the script with the correct details for your PostgreSQL setup.

Also, please note that this script is intended for monitoring and troubleshooting purposes only and should not be used in a production environment without proper testing and consideration of the potential impact on the performance of your database.
