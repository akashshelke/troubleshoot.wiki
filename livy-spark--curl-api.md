First create a json 

{
"className": "org.apache.spark.examples.SparkPi",
"driverMemory": "512m",
"driverCores": 1,
"executorCores": 1,
"executorMemory": "512m",
"numExecutors": 2,
"queue": "akash",
"name": "test",
"conf": {"spark.yarn.access.hadoopFileSystem": "hdfs://namenodeha"},
"file": "local:/usr/hdp/3.1.4.0-315/spark2/examples/jars/spark-examples_2.11-2.3.2.3.1.4.0-315.jar",
"args": [10000000]
}

---------livy curl
#kinit
#curl -H "Content-Type: application/json" --negotiate -u :  -X POST -d @/tmp/app.json http://c4157-node1.squadron.support.hortonworks.com:8999/batches