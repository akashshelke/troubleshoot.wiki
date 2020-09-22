1. Did this application work earlier? If yes, what were the recent changes?
2. Any recent change in Spark configs or input data?
3. Please share the Spark submit command.
4.please share app logs of spark
#yarn logs  --applicationId <application ID> >> /tmp/appid_logs.txt
5. Please share the Spark configs, /etc/spark/conf/ in case of Spark1 or /etc/spark2/conf/ in case of Spark2.
6. The Spark event log, this can be found on HDFS at hdfs:///spark2-history/ followed by the application id. Use hdfs dfs -ls and grep for the application id to make it easier, then download the file and share it.
7. Please explain the nature/workflow of the Spark application so that it helps me to understand your usecase.
8. Is it an intermittent failure or fails every time you run this application?