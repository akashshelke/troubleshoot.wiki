1. Create a keystore using your client certificate
<client-home-dir>/keystore.jks

2. Create truststore using your ca and intermediate ca cert 
<client-home-dir>/truststore.jks

3. Add a SSL  listener to your kafka configs
Ambari>>Kafka Broker>>listeners
SSL://localhost:<SSL-port>
Here I have supposed ssl port is 9993

listeners=SASL_SSL://localhost:6667,SSL://localhost:9993

Note:you can also change security.inter.broker.protocol in "Advance kafka broker" for broker authentication on SSL

4. Then please confirm your brokers are running successfully on SSL with 
openssl s_client  -connect <kafka-broker>:9993 

It will display you public cert for your broker with cert chain
If not then please verify your keystores on your kafka broker servers

5.When you change inter.broker.secuiry.protocol to SSL your broker now will be using identities of your SSL certs
Generally SSL certs have full dn in the identity and its tough to give them access via ranger
To resolv this we need to get kafka ssl principle convertor jar that convert identity of you ssl cert to commen name.
Here Commen name will be equal to CN of your server.
Jar file is attached with the article
Copy the jar(attached with case) to libs path /usr/hdf/current/kafka-broker/libs/ on all kafka broker hosts
cp kafka-ssl-principal-builder-0.0.1-SNAPSHOT.jar /usr/hdf/current/kafka-broker/libs/ 

Change permissions
chown kafka:hadoop /usr/hdf/current/kafka-broker/libs/kafka-ssl-principal-builder-0.0.1-SNAPSHOT.jar

Configured below properties to set the dn pattern in "Custom kafka-broker" from Ambari: 

principal.builder.class=kafka.security.auth.CustomPrincipalBuilder 
kafka.security.identity.mapping.pattern.dn = .*CN=(.*?),.* 
kafka.security.identity.mapping.value.dn = $1


5. Now go on the ranger UI
Create users with the value in CN=<value> for all kafka brokers (generally hostnames)

and update the all-topic policy with access to your kafka-broker (value in CN=<value>)


5.create a client property files with below content


cat <client-home-dir>/kafkaclient.properties
security.protocol=SSL
ssl.keystore.location=/etc/server.keystore.jks
ssl.keystore.password=Centos
ssl.keystore.type=JKS 
ssl.truststore.location=/etc/server.truststore.jks
ssl.truststore.password=Centos
ssl.truststore.type=JKS

Note:

6. Then run producer
/usr/hdf/current/kafka-broker/bin/kafka-console-producer.sh --broker-list `hostname`:9993 --topic akash   --producer.config client.properties

7. Then run consumer
/usr/hdf/current/kafka-broker/bin/kafka-console-consumer.sh --bootstrap-server `hostname`:9993 --topic akash   --consumer.config client.properties --from-beginning