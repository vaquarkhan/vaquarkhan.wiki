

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



-------------------------------------------------

- https://stackoverflow.com/questions/10957238/incorrect-string-value-when-trying-to-insert-utf-8-into-mysql-via-jdbc
- https://dzone.com/articles/you-should-always-use-a-custom-db-parameter-group
- https://www.youtube.com/watch?v=xZCN9Q-imPU