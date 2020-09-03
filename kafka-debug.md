-to enabled kerberos login

Please take backup of 
Then please add below line in the same script at the end of the file /usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh
export KAFKA_CLIENT_KERBEROS_PARAMS="-Djava.security.auth.login.config=$KAFKA_HOME/config/kafka_client_jaas.conf"

