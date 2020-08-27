HDP:
#ls -ltr /var/log/hadoop-yarn/yarn/ |grep resourcemanager
#ls -ltr /var/log/hadoop-yarn/yarn/ |grep nodemanager

CDH 

logs path 
ls -ltr /var/log/hadoop-yarn/  |grep NODEMANAGER
ls -ltr /var/log/hadoop-yarn/  |grep RESOURCEMANAGER

latest conf dir name in (/run/cloudera-scm-agent/process/ ) can be found with below command
ls -l /run/cloudera-scm-agent/process/ |grep RESOURCEMANAGER|tail -n 1 