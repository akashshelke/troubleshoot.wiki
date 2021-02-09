(a1)
jmap -dump,format=b,file=RM_heap_dump.hprof <Java process pid>

If you notice long gc pauses in JVM, you can take the histo as below (a2) and (a3) instead of (a1).

(a2)
jmap -histo:live <Active_RM_PID>

(a3)
jmap -histo <Active_RM_PID>


------------
#export PID=<Java process pid>
# for i in {1..5};jstack $PID >>threadump.jstack.$1;echo "Waiting 1 minutes for the next jstack command on RM PID: $PID This is run $i of 5 : $i/5";sleep 60; done;unset PID
