

Removing debug pod ...
-sh-4.2$ oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des --sort-by=.metadata.creationTimestamp
NAME                                  READY     STATUS             RESTARTS   AGE
sipcs-auditoria-produz-des-72-dbkt8   0/1       CrashLoopBackOff   2          1m
sipcs-auditoria-produz-des-62-gxt96   0/1       Running            1          17s
-sh-4.2$ POD=$(oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des --sort-by=.metadata.creationTimestamp -o name | tail -1)
-sh-4.2$ oc logs $POD -n sipcs-des -c sipcs-auditoria-produz-des | grep -E 'SRCFG|Caused by|Listening|started in' | head
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
