spark-shell  --master yarn --jars /usr/hdp/current/hive_warehouse_connector/hive-warehouse-connector-assembly-1.0.0.3.1.4.0-315.jar --conf spark.security.credentials.hiveserver2.enabled=false --conf spark.hadoop.hive.llap.daemon.service.hosts=@llap0 --conf spark.sql.hive.hiveserver2.jdbc.url="<copy it from ambari>>hive>>configs" --conf spark.datasource.hive.warehouse.load.staging.dir=/tmp --conf spark.datasource.hive.warehouse.metastoreUri=thrift://<metastore host>:9083

>>then you can continue on Step3 from my last comment

If above command work then please add below parameters in Ambari>>spark2>>configs>>Custom spark2-defaults

spark.sql.hive.hiveserver2.jdbc.url="<hive interactive connection string (found in Ambari>>hive>>sumary>>HIVESERVER2 INTERACTIVE JDBC URL)" 

spark.datasource.hive.warehouse.load.staging.dir=/tmp 

spark.datasource.hive.warehouse.metastoreUri=thrift://<hive metastore url (can be found in ambari>>hive>>config>>hive.metastore.uris)>


Then you can launch spark-shell with below command
#spark-shell  --master yarn --jars /usr/hdp/current/hive_warehouse_connector/hive-warehouse-connector-assembly-1.0.0.3.1.4.0-315.jar --conf spark.security.credentials.hiveserver2.enabled=false

Step3: use below queries
 
import com.hortonworks.hwc.HiveWarehouseSession
import com.hortonworks.hwc.HiveWarehouseSession._
val hive = HiveWarehouseSession.session(spark).build()
hive.showDatabases.show
hive.setDatabase("<db-name>")
hive.showTables.show
hive.execute("SELECT * FROM unencrypted.unencrypted").show(10000) //return only 1000 rows by default
hive.executeQuery("SELECT * FROM unencrypted.unencrypted").show(10000) //returns all possible
