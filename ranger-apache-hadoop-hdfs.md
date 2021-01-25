Follow this and you will get config files
#https://docs.cloudera.com/HDPDocuments/HDP2/HDP-2.6.5/bk_command-line-installation/content/ch14s05s03s01.html

copy those configs files to /etc/hadoop/conf/

check if hdfs-site have below set 
 dfs.namenode.inode.attributes.provider.class= org.apache.ranger.authorization.hadoop.RangerHdfsAuthorizer 

- ranger-hdfs-plugin-shim-1.2.0.3.1.5.170-1.jar  ranger-plugin-classloader-1.2.0.3.1.5.170-1.jar
copy above jar to hadoop class path 

create a dir in hadoop class path with name ranger-hdfs-plugin-impl
you will find a ranger-hdfs-plugin-impl dir in ranger hdfs plugin dir as well.
Copy that dir to hadoop lib path

restart namenode