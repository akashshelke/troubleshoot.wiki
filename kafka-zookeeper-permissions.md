#ssh to any of the node
#kinit -kt <zookeeper-service-keytab> <zk-principle>
setAcl /brokers/topics world:anyone:r,sasl:kafka:crdwa
setAcl /config world:anyone:r,sasl:kafka:crdwa
setAcl /config/topics world:anyone:r,sasl:kafka:crdwa
