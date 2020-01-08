https://stackoverflow.com/questions/10957238/incorrect-string-value-when-trying-to-insert-utf-8-into-mysql-via-jdbc

1) Create database table for Hindi 

      CREATE DATABASE hindi_test
           CHARACTER SET utf8
           COLLATE utf8_unicode_ci;

       USE hindi_test;

       CREATE TABLE `hindi` (
            `data` varchar(200) COLLATE utf8_unicode_ci NOT NULL
       ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

        INSERT INTO `hindi` (`data`) VALUES  ('कंप्यूटर');
        commit; 
        SELECT * FROM tbl_hindi;


2) Create table in arabic

       

        CREATE TABLE `categories` (                        
          `category_id` tinyint(2) NOT NULL auto_increment,           
          `category_name` varchar(50)character set utf8 NOT NULL ,  
        PRIMARY KEY  (`category_id`) 


       insert into categories  (`category_id`, `category_name`)  values (1,'کتگوری');
       commit;


-------------------------------------------------
