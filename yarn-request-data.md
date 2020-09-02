-For AM logs
#yarn logs  --applicationId <application ID> -am ALL
-For full logs
#yarn logs  --applicationId <application ID> >> /tmp/appid_logs.txt
-List apps
yarn application  -list 
yarn application  -list -appStates  RUNNING
yarn application  -list -appStates  FAILED

HDP:
#ls -ltr /var/log/hadoop-yarn/yarn/ |grep resourcemanager
#ls -ltr /var/log/hadoop-yarn/yarn/ |grep nodemanager

ATSv2
Please let me know
-How many nodemanagers and total yarn memory you have?

- In Ambari > YARN > Config search for "hbase" Let me know if either of the two check boxes below are marked.
is_hbase_system_service_launch
use_external_hbase

-Are you seeing any alter on Ambari > YARN >ATS ? if yes what is it?

Please attach
-capacity-scheduler.xml
-yarn ats v2 logs 
If is_hbase_system_service_launch is checked those log files  can be found on ATS v2 node with below command
#ls -ltr /var/log/hadoop-yarn/yarn/ |grep -i timeline |tail -n 4 

If is_hbase_system_service_launch and use_external_hbase are not checked then this logs can be found on ATS v2 node with command.
#ls -ltr /var/log/hadoop-yarn/embedded-yarn-ats-hbase/ |tail -n 2

CDH 

logs path 
ls -ltr /var/log/hadoop-yarn/  |grep NODEMANAGER
ls -ltr /var/log/hadoop-yarn/  |grep RESOURCEMANAGER

latest conf dir name in (/run/cloudera-scm-agent/process/ ) can be found with below command
ls -ltr /run/cloudera-scm-agent/process/ |grep RESOURCEMANAGER|tail -n 1 


