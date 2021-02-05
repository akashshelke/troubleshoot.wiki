Please let me know
-How many brokers you have
-when did you started to see this issue?was their any change performed which caused this?

Please attach
-current controller logs
To get the current controller for kafka first please run below command to get id
#zookeeper-client -server <zookeeper-host-fqdn>:2181 get /controller |grep -i brokerid
Then please use below command to get broker fqdn using id from above command.
#zookeeper-client -server <zookeeper-host-fqdn>:2181 get /brokers/ids/<id from above command> |grep -i endpoints

-server logs from all the brokers.
- /var/log/kafka/ranger_kafka.log
-describe output for all the topics.
To get describe output for all topics, you can use below command(please change kafka-topics.sh path if using anything else.
#/usr/hdf/current/kafka-broker/bin/kafka-topics.sh --describe --zookeeper <zookeeper-host-fqdn>:2181 >>/tmp/describe_kafka.txt

-/etc/kafka/conf/server.properties

