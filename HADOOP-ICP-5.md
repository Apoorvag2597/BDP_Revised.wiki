### Name - Apoorva Geetanjali Avadhanula

### Class ID - 34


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

Listing the files on Hadoop System 

Importing into target directory 

![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/3.JPG)

![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/4.JPG)







Creating a table icp

Exporting the table employee from Hadoop file system to mySQL. 

Result 
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/5.JPG)

Display the table in hue
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/6.JPG) 

Part 2
Open Hive Create table icps in mySQL.
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/7.JPG)

Import the icps table from mySQL to hive. 
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/8.JPG)



Show and describe tables 

![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/9.JPG)

Display the table icps. 


Create a table 'new' in hive, and load the data from bdp table. 
![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/11.JPG)

Use the hadoop ls command to find the location of the emp table. 

Export the table from hive to mySQL using sqoop to New. 

I have performed two queries:

1.![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/12.JPG)

2.![](https://github.com/Apoorvag2597/BDP_Revised/blob/master/HADOOP/icp5/13.JPG)



