 200  kafka-sentry -cr -r test
 201  kafka-sentry -lr
 203  kafka-sentry -gpr -r test -p "Cluster=kafka-cluster->action=create"
 211  kafka-sentry -gpr -r test -p "Host=*->Cluster=kafka-cluster->action=create"
 215  kafka-sentry -lp -r test
 216  kafka-sentry -lg
 232  kafka-sentry -gpr -r test -p "Host=*->Topic=testTopic->action=ALL"
 233  kafka-sentry -gpr -r test -p "Host=*->Topic=test->action=ALL"
