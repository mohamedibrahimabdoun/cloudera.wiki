* List the tables in the Loudacre database.  
`$ sqoop list-tables  --connect jdbc:mysql://localhost/mydbname--username myusername --password mypass`  


*  Use Sqoop to import the  accounts table in the  mydbname database and save it in HDFS under  /accountdir_in_HDFS:  
`$ sqoop import  --connect jdbc:mysql://localhost/mydbname--username myusername --password mypass--table accounts  --target-dir /accountdir_in_HDFS --null-non-string '\\N' `

* Importing Incremental Updates :  
`$ sqoop import \
--connect jdbc:mysql://localhost/loudacre --username training --password training --incremental append --null-non-string ' \\N' --table accounts --target-dir /loudacre/accounts --check-column acct_num --last-value <largest_acct_num>`


* Evaluate the data:  
`$  sqoop eval --query "SELECT * FROM webpage LIMIT 10" --connect jdbc:mysql://localhost/loudacre --username training --password training`