Hive- NiFI checklist 
Make sure that 
1. Cross realm is setup between hive and nifi cluster
2. Keytab in kerberos credentials service is distributed on all nodes
3.you are able to do kinit with keytabs and princ mentioned in kerberos credential service
4. Hive-site and core-site.xml path is correct in hive3ConnectionPool config with comma separated 
ex:Hive Configuration Resources = /etc/nifi/conf/hive-site.xml,/etc/nifi/conf/core-site.xml
5.hive-site.xml and core-site.xml are exactly same as hive cluster 
Use md5sum <file-name> to compare
6.hive-site.xml and core-site,xml present on all nifi nodes
7. hive-site.xml and core-site,xml  and keytab have read access for nifi super user 
8. Nifi cluster have correct /etc/hosts or dn entries for hive cluster (all nodes including hdfs namenode and datanodes)
9. Jdbc url is in hive3connectionPool is copied from ambati correclty 
Verify it using beeline 
10. Make sure that yarn on hive cluster have enough resources to launch the apps. No apps are getting stuck in accepted 

Kafka-nifi checklist 

Make sure that 
1. Cross realm is setup between kafka and nifi cluster (if SASL protocol is involved)
2. Keytab in kerberos credentials service is distributed on all nodes (if SASL protocol is involved)
3.you are able to do kinit with keytabs and princ mentioned in kerberos credential service (if SASL protocol is involved)
4keytab have read access for nifi super user 
5. keystore and truststore passed to SSLContextService  are exit on all nifi nodes with read access to nifi (If SSL or SASL_SSL is used)
-check if those keystores are valid 
-check if that cert DN have access on kafka ranger plugin 
-kafka CA or server public cert should be there in kafka processor SSLContecxt Service plugin 
-nifi certs should be there in kafka truststore  



6. Nifi cluster have correct /etc/hosts or dn entries for kafka cluster (including all brokers and zk nodes)
7. brokers port and protocol is matching (it lead to connection disconnected error )
make sure of it by below command on broker node
#grep -i list server.properties (kafka.properties in cdh cluster)
