Spark History Server

ISSUE:
java.lang.OutOfMemoryError: Java heap space 
On spark history server

CAUSE:
One of the possible reason for the memory exception is due to some large job history files under hdfs:///spark-history/ (or hdfs:///spark2-history/for Spark2). On SparkHistory server startup, it will try to load those files into memory, and if those history files are too big, it will cause history server to crash with OutOfMemory error unless heap size is increased through Ambari.

NEXT STEPS:
Please let me know
-Is this issue happening with spark1 or spark2?
-From case details your hdp version is hdp 2.6.4 , is it correct?

Please attach
-tar of /etc/spark/conf 
-tar of /etc/spark2/conf (in case if issue exist with spark2)
output of below commands
#hdfs dfs -ls  /spark-history > /tmp/history-files.txt
#hdfs dfs -ls  /spark2-history > /tmp/history2-files.txt  

If above commands fail with memory issue then please use below command to increase client memory and rerun above commands
export HADOOP_CLIENT_OPTS='$HADOOP_CLIENT_OPTS -Xmx8192m'

SOLUTION:
We can enable periodic spark history data clenaup to limit the heap size

Please update cleanup values with below steps
1. Go to Ambari web UI -> Spark2 -> Configs -> Advanced -> Custom spark2-defaults
2. Click on ' Add Property ' and add below properties:

i. spark.history.fs.cleaner.enabled=true    
Specifies whether the History Server should periodically clean up event logs from storage.

ii. spark.history.fs.cleaner.interval=1d    
How often the job history cleaner checks for files to delete. Files are only deleted if they are older than spark.history.fs.cleaner.maxAge.     

iii. spark.history.fs.cleaner.maxAge=7d    
Job history files older than this will be deleted when the history cleaner runs.

Above values are general recommendation and you can change spark.history.fs.cleaner.maxAge as per your needs.

3. restart required services

(please note that you may require to keep heap size of SHS to 8 GB until old app  cleanup completes)

