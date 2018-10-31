Welcome to the Preparation-Note wiki!

- incase of sqoop import-all-tables we can't use --target-dir. We have to use --warehouse-dir, which will create folders with table names and stored the respective data

- Hive>saveAsTable stores the data into table/file path in parquet format and gzip compression as default.

- We can't check the avro compression without assigning any (i.e. sqlContext.getConf("spark.sql.avro.compression.codec")). Hence we have to assign one first by "setConf" and then we can validate

- if we save a file in avro and snappy compression, file does *not* stored as filename.snappy.avro rather it's stored in just filename.snappy. Hence validate the compression codec we have to first move the file to local (hadoop fs -copyToLocal /user/data/result13/part*) and then inspect the avro file by using avro-tools utility:

**avro-tools getmeta <filepath with name>

**avro-tools getmeta part-0000.avro

- validate a parquet file by below code

**hadoop parquet.tools.Main meta /user/root/exam/question_6/newJsonAvroPy/AnsParquet/part-r-00000-a3df5869-87e1-4b2e-93d5-16d6373caebf.snappy.parquet

- Tried to read a text file and trying to save it into Hive DB called SSS with a table called customers2 in parquet snappy format and below is the code that used to achieve:

val a = sc.textFile()
val b = a.map(split).map(df).toDF()
set compression to snappy
b.write.format("parquet").saveAsTable("customers")