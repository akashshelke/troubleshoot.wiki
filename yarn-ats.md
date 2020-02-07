ATSv1.5
please attach
-/var/log/hadoop-yarn/yarn/hadoop-yarn-timelineserver-<hostname>.out
-/etc/hadoop/conf/yarn-site.xml

1.Add the following line at the very end in Advanced yarn-env -> yarn-env template and restart the timeline server
export YARN_TIMELINESERVER_OPTS="$YARN_TIMELINESERVER_OPTS -Xms${YARN_TIMELINESERVER_HEAPSIZE}m"

Above configs will set minimum and max heap to same value (64 GB now).Please make sure that your server have 64 gb memory available. 

2. The high heap usage is due to size of cached data for jobs in memory of ats.
The heap size of ATS is depend on the number of jobs , tasks per job and cached data for big queries
We can reduce the number of cached jobs . which will reduce the heap usage.

Please change below value to 3 in Ambari>>yarn>>config>>advanced yarn-site.xml and restart required
yarn.timeline-service.entity-group-fs-store.app-cache-size=3
