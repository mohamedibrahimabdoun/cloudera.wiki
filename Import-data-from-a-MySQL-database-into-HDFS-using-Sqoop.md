* List the tables in the Loudacre database.  
`$ sqoop list-tables  --connect jdbc:mysql://localhost/mydbname--username myusername --password mypass`  


*  Use Sqoop to import the  accounts table in the  mydbname database and save it in HDFS under  /accountdir_in_HDFS:  
`$ sqoop import  --connect jdbc:mysql://localhost/mydbname--username myusername --password mypass--table accounts  --target-dir /accountdir_in_HDFS --null-non-string '\\N' `