The error message seems to be related with yarn service keytab and not keytab you created.
Their are different mechanisms to use a keytab and principle for a spark job.
This mechanism can be change for every type of connection like , a spark-hbase job, spark-kafka job, jobs from zeppelin etc.

So to check if the keytab is valid , you can run a sample pi job on cdh.

Prerequisites:
1>You spark user principle should have a hdfs dir created on hdfs 
Example: I have a principle test@CLDR.COM
so hdfs dir should be like below with all access to that user 
#drwxr-xr-x   - test  test               0 2020-07-03 14:55 /user/test

2>A linux user should be exit on all nodemanagers in your cluster with same name as principle 
as a example I have a test user exit on all my nodes.

Step1:
#ssh login to spark gateway node

Step2.
#kinit -kt <keytab used> <principle>

Step3:
Run below spark job 
#spark-submit --class org.apache.spark.examples.SparkPi --master yarn \
--deploy-mode cluster SPARK_HOME/examples/lib/spark-examples.jar 10

Here you have to pass correct path of spark-examples.jar jar.
You can find it with below command
# find /opt/cloudera/parcels/ -name spark-examples*.jar

Then you can use any one of them

This job should give output like below as last lines once it is finished 
--------------
 final status: SUCCEEDED
         tracking URL: http://<RM host>:8088/proxy/application_1593762602491_0004/
         user: akash
20/07/03 14:56:06 INFO util.ShutdownHookManager: Shutdown hook called
20/07/03 14:56:06 INFO util.ShutdownHookManager: Deleting directory /tmp/spark-5f1d658e-c73b-44b8-87d9-238c41bd3946
20/07/03 14:56:06 INFO util.ShutdownHookManager: Deleting directory /tmp/spark-67cf06da-e6c2-4f0c-a470-914abed172ff
-------------------------