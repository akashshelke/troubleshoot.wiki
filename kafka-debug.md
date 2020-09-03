-to enabled kerberos login

-Please enable kerberos debug and share the producer output in a file (please share from working and non working node)
To enable the kerberos debug please take backup of /usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh.
Then add below line before the last line of file /usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh

export KAFKA_CLIENT_KERBEROS_PARAMS="$KAFKA_CLIENT_KERBEROS_PARAMS -Dsun.security.krb5.debug=true"

