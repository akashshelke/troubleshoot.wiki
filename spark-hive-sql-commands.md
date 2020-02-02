
HIVE:
     use testdbb;
     drop table if exists testtable1;
     create table testtable1 (a timestamp) location '/user/akash/ts1';
     insert into testtable1 values ('0001-01-01 00:00:00');
     select * from testtable1;
     select * from testtable11 where a = '0001-01-01 00:00:00.0';


SPARK:

   val hive = com.hortonworks.spark.sql.hive.llap.HiveWarehouseBuilder.session(spark).build()
   hive.setDatabase("testdb")
   val all = hive.executeQuery("select * from testtable1")
   all.show()
   val few = hive.executeQuery("select * from testtable1 where a = '0001-01-01 00:00:00.0'")
   few.show()