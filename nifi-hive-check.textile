1. run processors on single node
2. check if hive-site.xml is present on that node
check md5sum from hdp cluster
3.check if hive-site.xml is readable by nifi.
4.try using keytab service
Reference : https://bryanbende.com/development/2018/04/09/apache-nifi-secure-keytab-access
4.disable and enable service and check for below message
#grep "Login successful for user" /var/log/nifi/nifi-app.log
4.su nifi and then try to kinit with given keytab and princ.
5. ping to zookeeper node and ports.