Name - Apoorva Geetanjali Avadhanula
Class ID - 34
Aim :

Install Sqoop.
Use Sqoop to import and export mySQL tables to HDFS.
Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
Perform three queries from databases.
Part 1-

![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/1.JPG)

We have to first create a database with a name BDP

Create a table ICP and insert values into it. 

Output of the table
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/2.JPG)

Importing table into HDFS


![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/3.JPG)

![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/4.JPG)


Listing the files on Hadoop System 

Importing into target directory 



Creating a table employee 

Exporting the table employee from Hadoop file system to mySQL. 

Result 

Display the employee table 

Part 2
Open Hive Create table part 2 in mySQL.

Import the part2 table from mySQL to hive. 



Show and describe tables 

Display the table part2. 

Create a table 'emp' in hive, and load the data from acad table. 

Use the hadoop ls command to find the location of the emp table. 

Export the table from hive to mySQL using sqoop to empNew. 



Display the exported table empNew. 

Part 3
Create a SQL table part3, and loading the shakespeare.txt data into the table. 

Import the part3 table into the hive. 



Show tables command results shows that the part3 is imported successfully into hive.



To perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.









Command and its result to perform statistics on the data. 

Command and the output to perform wordcount on the data.    

