Register
https://community.cloud.databricks.com/?o=8478266947513467#notebook/4210525528637728

Create a cluster 
Inline images 1


Create table by importing csv:
Inline images 2

Trace your file to where it is uploaded >>
/ Databricks notebook source exported at Tue, 1 Nov 2016 17:52:11 UTC
// MAGIC 
%fs ls FileStore/tables/bawm2l571476742935479/Relevant.csv

Create RDD>>
//
COMMAND ----------

val RDD1 = sc.textFile("/FileStore/tables/bawm2l571476742935479/Relevant.csv")

Split into CSV>>
// 
COMMAND ----------

val RDD2 = RDD1.map(_.split(","));
Create Schema >>
// 
COMMAND ----------

case class sample(A: String, B: String, C: String,D: String);

MAP schema>>
// COMMAND ----------

val RDD3 = RDD2.map(p=>sample(p(0),p(1),p(2),p(3)));


// COMMAND ----------

RDD3.toDF().show();


Result: 
+-------------+---------------+--------------+--------------------+
|            A|              B|             C|                   D|
+-------------+---------------+--------------+--------------------+
|    FirstName|       LastName|Certifications|Linkedin Reccomen...|
|    Ba      j|  *********udar|             3|                   5|
|        James|            Sun|             5|                   7|
|          ien|             uu|             4|                   8|
|    
+-------------+---------------+--------------+--------------------+
only showing top 20 rows

now create SQL context and give sql commands :

val RDD4 = RDD3.toDF();
RDD4.registerTempTable("RDD5");
val result = sqlContext.sql("Select * from RDD5");
result.show();
