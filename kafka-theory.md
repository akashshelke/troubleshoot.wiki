session.timeout.ms = 10000
request.timeout.ms = 305000
auto.commit.interval.ms = 5000 how frequently commit the messages 
max.poll.interval.ms = 300000. maximum time between poll invocations before the consumer will proactively leave the group 

max.poll.records = 50 The maximum number of records returned in a single call to poll().
auto.commit.interval.ms = 5000

group.max.session.timeout.ms=300000

session.timeout.ms: The timeout used to detect client failures when using Kafka's group management facility. The client sends periodic heartbeats to indicate its liveness to the broker. If no heartbeats are received by the broker before the expiration of this session timeout, then the broker will remove this client from the group and initiate a rebalance. Note that the value must be in the allowable range as configured in the broker configuration by group.min.session.timeout.ms and group.max.session.timeout.ms.


---------
n what cases, rebalancing can occur other than adding/removing the consumer from a consumer group?
If the group coordinator doesn't receive a heartbeat from a consumer within session.timeout.ms of the last.

If the application hasn't called poll (ReadMessage) within max.poll.interval.ms of the last call to poll.

-----------

These conditions needed to be keep in mind to change session.timeout.ms:

group.max.session.timeout.ms in the server.properties > session.timeout.ms in the consumer.properties.
group.min.session.timeout.ms in the server.properties < session.timeout.ms in the consumer.properties.
request.timeout.ms > session.timeout.ms + fetch.wait.max.ms
(session.timeout.ms)/3 > heartbeat.interval.ms
session.timeout.ms > Worst case processing time of Consumer Records per consumer poll(ms).

------------
request.timeout.ms specifies how long the consumer will wait for a response from the broker.

max.poll.interval.ms is used in a couple of use cases. It first specifies how often the consumer was to intereact with brokers (to confirm it's alive) but it's also used when the consumer joins a group. In this case, it indicates how long the broker can take to respond to the join group request.

So if max.poll.interval.ms is larger than request.timeout.ms, you see that the broker may take longer to respond than the consumer will wait. So the consumer could timeout requests.

----=kafka tuning 
[1] Ambari >>kafka>>conf
socket.receive.buffer.bytes=1048576 
replica.socket.receive.buffer.bytes=1048576  
replica.fetch.max.bytes=5242880 

num.io.threads=14   (based on number of disk used by kafka. Current val is 8)
num.network.threads=8  (based on concurrent new client conn, and setting 8 would enable a faster connection/authentication phase. Current val is 3)
num.replica.fetchers=3   (3 replica-fetcher threads to every broker for each broker. Current val is 1)

[2]OS level, To be updated in /etc/sysctl.conf (  For 10Gbps NIC, but should be checked with linux vendor once)

net.core.rmem_max = 67108864
net.core.wmem_max = 67108864
net.core.rmem_default = 65536 
net.core.wmem_default = 65536 
net.ipv4.tcp_rmem = 65536 65536 67108864
net.ipv4.tcp_wmem = 65536 65536 67108864 
net.ipv4.tcp_mem = 67108864 67108864 67108864 
net.core.netdev_max_backlog = 250000
net.ipv4.tcp_sack = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_moderate_rcvbuf = 1