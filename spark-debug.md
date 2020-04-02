-------------Enable debug----------
1) Copy the log4j.properties to a different location.
# cp /etc/spark2/conf/log4j.properties /tmp/
2) Change the log level to DEBUG.
# sed -i 's/log4j.rootCategory=INFO, console/log4j.rootCategory=DEBUG, console/' /tmp/log4j.properties
3) Run the Spark job with the DEBUG parameters.
# spark-submit --master yarn --deploy-mode cluster --files /tmp/log4j.properties#log4j.properties --conf "spark.driver.extraJavaOptions=-Dlog4j.configuration=log4j.properties" --conf "spark.executor.extraJavaOptions=-Dlog4j.configuration=log4j.properties" <your_spark_arguments>
4) Once the job is completed, get the application logs.
# yarn logs -applicationId <app_id>


