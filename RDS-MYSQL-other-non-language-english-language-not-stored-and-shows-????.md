

1) Create database table for Hindi and arabic


     			create database hindi_test;

			USE hindi_test;

			CREATE TABLE `hindi` (
				 `data` varchar(200) COLLATE utf8_unicode_ci NOT NULL
			) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

			 INSERT INTO `hindi` (`data`) VALUES  ('कंप्यूटर');
			 commit; 
			 
			 SELECT * FROM hindi;

			CREATE TABLE `arabic` (
				 `data` varchar(200) COLLATE utf8_unicode_ci NOT NULL
			) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;


			insert into arabic  (`data`)  values ('کتگوری');
			 commit; 

			 SELECT * FROM arabic;
---------------------------------------------
2) Check version 
select version()


3) create parameter group


change the column encoding from utf8 to utf8mb4. This encoding allows storage of characters that occupy 4 bytes in UTF-8.

character_set_database	

character_set_client, 
character_set_connection, 
character_set_results are utf8mb4: 

character_set_client and character_set_connection indicate the character set in which statements are sent by the client, character_set_results indicates the character set in which the server returns query results to the client
------------------------------------------------

character_set_client: utf8mb4

character_set_database: utf8mb4

character_set_results: utf8mb4

character_set_connection: utf8mb4

character_set_server: utf8mb4

collation_connection: utf8mb4_unicode_ci

collation_server: utf8mb4_unicode_ci

innodb_file_format=barracuda

innodb_file_per_table=1

innodb_large_prefix=1

-------------------------------------------------
- https://dev.mysql.com/doc/refman/5.5/en/charset-unicode-utf8mb4.html
- https://stackoverflow.com/questions/10957238/incorrect-string-value-when-trying-to-insert-utf-8-into-mysql-via-jdbc
- https://dzone.com/articles/you-should-always-use-a-custom-db-parameter-group
- https://www.youtube.com/watch?v=xZCN9Q-imPU
- https://medium.com/@manish_demblani/breaking-out-from-the-mysql-character-set-hell-24c6a306e1e5