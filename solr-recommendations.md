>>Retention period
:The retention period can be configure in ranger>>configs>>Advanced"search for retention"
Its by default 90
This time decided how much days a audit will stay in solr.
Setting this to large value will cause high load on solr which will cause high memory usage.
This can be reduced to 10 days depending on your use case.

>>Memory
Solr is a search engine and a memory bound component , hence it need heavy memory 
Hence please increase solr memory to 24GB if system permits. (minimum and max memory should be same)

>> As discussed please enable summary for all the HDP services which having ranger audit enabled.
This can be found at in Ambari>><any service>>>configs>> search for "xasecure.audit.provider.summary.enabled"

>>As a long term recommendations ,for a production cluster we recommend multiple (two or threet start with) nodes of solr.As per screenshot attached you have only one solr node.
I will recommend to add more solr nodes to cluster so that the load can be distributed across the nodes.