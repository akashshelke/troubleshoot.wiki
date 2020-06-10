-pyspark producer 
pyspark \
--jars spark-streaming-kafka-0-10_2.11-2.3.2.jar,spark-sql-kafka-0-10_2.11-2.3.2.jar,kafka-clients-2.0.0.3.1.0.0-78.jar \
--driver-java-options="-Djava.security.auth.login.config=./kafka_client_jaas.conf" \
--conf spark.executor.extraJavaOptions="-Djava.security.auth.login.config=./kafka_client_jaas.conf" \
--keytab /tmp/user1.keytab \
--principal user@EXAMPLE.COM \
--files /tmp/user.keytab,/tmp/kafka_client_jaas.conf \
--master yarn

#cat kafka_client_jaas.conf
KafkaClient {
  com.sun.security.auth.module.Krb5LoginModule required
  doNotPrompt=false
  useTicketCache=false
  principal="user@EXAMPLE.COM"
  useKeyTab=true
  serviceName="kafka"
  keyTab="./user.keytab";
};

>>jaas and keytab in files is for spark internal use(driver and executor) while --keytab and --principle is for spark client 