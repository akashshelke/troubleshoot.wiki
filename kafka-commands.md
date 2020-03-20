producer/consumer for kafka 2
[kafka@c4157-node1 root]$ /usr/hdp/current/kafka-broker/bin/kafka-console-consumer.sh --bootstrap-server <kafka 
 broker fqdn>:6667 --topic test --consumer-property "security.protocol=SASL_PLAINTEXT" --from-beginning  
[kafka@c4157-node1 root]$ /usr/hdp/current/kafka-broker/bin/kafka-console-producer.sh --broker-list <kafka 
 broker fqdn>:6667 --topic test  --producer-property "security.protocol=SASL_PLAINTEXT"