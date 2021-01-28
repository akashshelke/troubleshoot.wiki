-to enabled kerberos login

-Please enable kerberos debug and share the producer output in a file (please share from working and non working node)
To enable the kerberos debug please take backup of /usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh.
Then add below line before the last line of file /usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh

export KAFKA_CLIENT_KERBEROS_PARAMS="$KAFKA_CLIENT_KERBEROS_PARAMS -Dsun.security.krb5.debug=true"


-lagging replicas
#netstat -s | egrep "retransmited|sent out|socket|buffer|overflow|total packets received"

If we see retransmited packets
This indicates networking bottlenecks issues in the TCP buffers. When the kernel socket buffer is nearing its max size, a procedure called “collapsing” is performed, which is sort of like garbage collection. If collapsing fails to free sufficient space for additional traffic, then data is “pruned”, meaning the data is dropped from memory and the packet is lost. This has to be changes at the kernel level: 
net.core.rmem_max and net.core.wmem_max: should be set based on BDP (bandwidth delay product). For a 10Gbps NIC, this comes to somewhere around 128MB (should be calculated based on the network latency) (check with the sysadmin on this).

On the other hand, we can fine tune kafka by adding/changing below properties:

replica.socket.receive.buffer.bytes = 3.5 ~ 4MB
socket.receive.buffer.bytes = 3.5 ~ 4MB
socket.send.buffer.bytes = 3.5 ~ 4MB

This would helps to reduce the number of broker disconnections because of TCP buffer bottlenecks.
