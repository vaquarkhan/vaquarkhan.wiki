https://stackoverflow.com/questions/10957238/incorrect-string-value-when-trying-to-insert-utf-8-into-mysql-via-jdbc

1) Create database table 

      CREATE DATABASE hindi_test
           CHARACTER SET utf8
           COLLATE utf8_unicode_ci;

       USE hindi_test;

       CREATE TABLE `hindi` (
            `data` varchar(200) COLLATE utf8_unicode_ci NOT NULL
       ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

     INSERT INTO `hindi` (`data`) VALUES  ('कंप्यूटर');

     
      SELECT * FROM tbl_hindi;


-------------------------------------------------
