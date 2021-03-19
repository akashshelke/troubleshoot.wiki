Schema registry on CDP 

-------Database setup-----------

#ssh to SR host
#cd 
#wget https://downloads.mysql.com/archives/get/p/3/file/mysql-connector-java-5.1.46.tar.gz
#tar -zxvf mysql-connector-java-5.1.46.tar.gz 
#cp mysql-connector-java-5.1.46/mysql-connector-java-5.1.46-bin.jar /opt/cloudera/parcels/CDH-[VERSION_NUMBER]/jars/
#cd /opt/cloudera/parcels/CDH-[VERSION_NUMBER]/lib/schemaregistry/bootstrap/lib
#ln -s ../../../../jars/mysql-connector-java-5.1.46-bin.jar 
#cd /opt/cloudera/parcels/CDH-[VERSION_NUMBER]/lib/schemaregistry/libs
#ln -s ../../../jars/mysql-connector-java-5.1.46-bin.jar 

Run the following commands for Streams Messaging Manager:

#cd /opt/cloudera/parcels/CDH-[VERSION_NUMBER]/lib/streams_messaging_manager/bootstrap/lib
#ln -s ../../../../jars/mysql-connector-java-5.1.46-bin.jar 
#cd /opt/cloudera/parcels/CDH-[VERSION_NUMBER]/lib/streams_messaging_manager/libs
#ln -s ../../../jars/mysql-connector-java-5.1.46-bin.jar 


--------mysql server setup 
#wget https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm
#rpm -ivh mysql80-community-release-el7-3.noarch.rpm 
#yum install mysql-server -y 
#systemctl start mysqld
#grep 'temporary password' /var/log/mysqld.log
#mysql_secure_installation

------mysql access setup--
create database registry;
create database streamsmsgmgr;
CREATE USER 'registry'@'%' IDENTIFIED BY 'Centos';
CREATE USER 'streamsmsgmgr1'@'%' IDENTIFIED BY 'Centos';
GRANT ALL PRIVILEGES ON registry.* TO 'registry'@'<SR host>'  IDENTIFIED BY 'Centos' WITH GRANT OPTION ;
GRANT ALL PRIVILEGES ON streamsmsgmgr.* TO 'streamsmsgmgr'@'<SR host>'  IDENTIFIED BY 'Centos' WITH GRANT OPTION ;
>>Properties to specifiy while installation:
schema.registry.jar.storage.type=local (other option is hdfs)
Schema Registry Storage Connector URL 
Schema Registry Storage Connector User 
Schema Registry Storage Connector Password 


--------service installation------------
Steps to install SMM in CDP:
1) CDP cluster is ready 
2) Add CSD jars to CM server:
cd /opt/cloudera/csd/
wget http://s3.amazonaws.com/dev.hortonworks.com/CSP/centos7/3.x/BUILDS/3.0.0.0-123/tars/parcel/SCHEMAREGISTRY-0.8.1.jar
wget http://s3.amazonaws.com/dev.hortonworks.com/CSP/centos7/3.x/BUILDS/3.0.0.0-123/tars/parcel/STREAMS_MESSAGING_MANAGER-2.1.0.jar
chown cloudera-scm /opt/cloudera/csd/*.jar
3) Restart CM Server：
service cluodera-scm-server restart
check CM log and make sure CSDs are installed:
2020-04-09 03:20:23,083 INFO main:com.cloudera.csd.components.CsdRegistryImpl: Installed 1 handlers for CSD [SCHEMAREGISTRY-0.8.1]
2020-04-09 03:20:23,098 INFO main:com.cloudera.csd.components.CsdRegistryImpl: Installed 1 handlers for CSD [STREAMS_MESSAGING_MANAGER-2.1.0]
