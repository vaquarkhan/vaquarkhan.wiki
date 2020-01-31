Partitioning (a database design technique) improves performance, manageability, simplifies maintenance and reduce the cost of storing large amounts of data. Partitioning can be achieved without splitting tables by physically putting tables on individual disk drives. Partitioning allows tables, indexes, and index-organized tables to be subdivided into smaller pieces, therefore queries that access only a fraction of the data can run faster because there is fewer data to scan. There are two major forms of partitioning :

- Horizontal Partitioning :

 Horizontal partitioning divides table rows into multiple partitions (based on a logic). All columns defined to a table are found in each partition, so no actual table attributes are missing. All the partition can be addressed individually or collectively. For example, a table that contains whole year sale transaction being partitioned horizontally into twelve distinct partitions, where each partition contains one month's data.

- Vertical Partitioning :

 Vertical partitioning divides a table into multiple tables that contain fewer columns. Like horizontal partitioning, in vertical partitioning a query scan fewer data which increases query performance. For example, a table that contains a number of very wide text or BLOB columns that aren't addressed often being broken into two tables that have the most referenced columns in one table and the text or BLOB data in another.


## Types of MySQL partitioning

Following types of partitioning are available in MySQL 5.6 :

- RANGE Partitioning

         CREATE TABLE sale_mast (bill_no INT NOT NULL, bill_date TIMESTAMP NOT NULL, 
         cust_code VARCHAR(15) NOT NULL, amount DECIMAL(8,2) NOT NULL)  
             PARTITION BY RANGE (UNIX_TIMESTAMP(bill_date))(
             PARTITION p0 VALUES LESS THAN (UNIX_TIMESTAMP('2013-04-01')), 
             PARTITION p1 VALUES LESS THAN (UNIX_TIMESTAMP('2013-07-01')), 
             PARTITION p2 VALUES LESS THAN (UNIX_TIMESTAMP('2013-10-01')), 
             PARTITION p3 VALUES LESS THAN (UNIX_TIMESTAMP('2014-01-01')));



           INSERT INTO sale_mast VALUES 
                  (1, '2013-01-02', 'C001', 125.56), 
                  (2, '2013-01-25', 'C003', 456.50), 
                  (3, '2013-02-15', 'C012', 365.00), 
                  (4, '2013-03-26', 'C345', 785.00), 
                  (5, '2013-04-19', 'C234', 656.00), 
                  (6, '2013-05-31', 'C743', 854.00), 
                  (7, '2013-06-11', 'C234', 542.00), 
                  (8, '2013-07-24', 'C003', 300.00), 
                  (9, '2013-08-02', 'C456', 475.20);
R
- LIST Partitioning


- COLUMNS Partitioning
- HASH Partitioning
- KEY Partitioning
- Subpartitioning

-------------------------




- https://www.w3resource.com/mysql/mysql-partition.php