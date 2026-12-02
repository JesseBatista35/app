
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -w
NAME                                 READY     STATUS    RESTARTS   AGE
sipcs-auditoria-produz-des-2-6qcnb   0/1       Running   4          5m
sipcs-auditoria-produz-des-2-6qcnb   0/1       Running   5         5m
^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --liveness --readiness --initial-delay-seconds=180
deploymentconfig.apps.openshift.io/sipcs-auditoria-produz-des probes updated
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout latest dc/sipcs-auditoria-produz-des -n sipcs-des                                     error: #2 is already in progress (Running).
-sh-4.2$

