* https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/
* https://www.essentialsql.com/get-ready-to-learn-sql-8-database-first-normal-form-explained-in-simple-english/
* https://www.essentialsql.com/get-ready-to-learn-sql-10-database-second-normal-form-explained-in-simple-english/
* https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/

> The 3 main reasons to normalize a database are:
* Minimize duplicate data
* Minimize or avoid data modification issues
* Simplify queries

* Duplicate data increases storage use and decreases performance while also making it more difficult to maintain data changes

> Data duplication and modification anomalies
* Insert Anomaly
* Update Anomaly
* Deletion Anomaly

> The author at essentialsql.com recommends having a database do one thing, as its easier to modify and read

> The 3 Common Database Normalization Forms:
* 1st (1NF) : Information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
* 2nd (2NF) : The table is in 1NF and all the columns depend on the table's primary key.
* 3rd (3NF) : The table is in 2NF and all of its columns are not transitively dependent on the primary key.