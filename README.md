oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des --sort-by=.metadata.creationTimestamp
POD=$(oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des --sort-by=.metadata.creationTimestamp -o name | tail -1)
oc logs $POD -n sipcs-des -c sipcs-auditoria-produz-des | grep -E 'SRCFG|Caused by|Listening|started in' | head
