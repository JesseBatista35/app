

You have access to 1012 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "sipcs-des".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -h -A8 -E 'livenessProbe|readinessProbe' ~/bkp-sipcs-auditoria-*/deploymentconfig*.yaml ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml 2>/dev/null | grep -E 'Probe|path|port|initialDelay'
        livenessProbe:
            path: /cartoes/cartao-credito/auditoria/produz/health/live
            port: 8080
          initialDelaySeconds: 180
        readinessProbe:
            path: /cartoes/cartao-credito/auditoria/produz/health/ready
            port: 8080
          initialDelaySeconds: 180
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --liveness  --get-url=http://:8080/cartoes/cartao-credito/auditoria/produz/health/live
deploymentconfig.apps.openshift.io/sipcs-auditoria-produz-des probes updated
-sh-4.2$ oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --readiness --get-url=http://:8080/cartoes/cartao-credito/auditoria/produz/health/ready
deploymentconfig.apps.openshift.io/sipcs-auditoria-produz-des probes updated
-sh-4.2$ oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -w
NAME                                 READY     STATUS    RESTARTS   AGE
sipcs-auditoria-produz-des-2-6qcnb   0/1       Running   3          4m



sipcs-auditoria-produz-des-2-6qcnb   0/1       Running   4         4m

