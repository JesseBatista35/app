
-sh-4.2$
-sh-4.2$
-sh-4.2$ for d in siavl-backend-des siavl-backend-tradicional-des; do
>   echo "=== $d"
>   oc get dc $d -n siavl-des -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\nLIVE:  "}{.livenessProbe}{"\nREADY: "}{.readinessProbe}{"\nRES:   "}{.resources}{"\nMOUNT: "}{.volumeMounts}{"\n"}{end}'
> done
=== siavl-backend-des
siavl-backend-des
LIVE:  map[failureThreshold:3 exec:map[command:[/bin/bash -c /opt/jboss/bin/livenessProbe.sh]] initialDelaySeconds:60 timeoutSeconds:10 periodSeconds:15 successThreshold:1]
READY: map[timeoutSeconds:10 periodSeconds:15 successThreshold:1 failureThreshold:3 exec:map[command:[/bin/bash -c /opt/jboss/bin/readinessProbe.sh]] initialDelaySeconds:60]
RES:   map[limits:map[cpu:1 memory:2Gi] requests:map[cpu:30m memory:256Mi]]
MOUNT: [map[name:caixa-truststore-acteste-nprd mountPath:/deployments/caixa-truststore-acteste-nprd.jks subPath:caixa-truststore-acteste-nprd.jks] map[name:jboss-config-siavl-backend mountPath:/tmp/standalone-okd.xml subPath:standalone-okd.xml] map[name:java-config-siavl-backend mountPath:/opt/jboss/bin/standalone.conf subPath:standalone.conf]]
=== siavl-backend-tradicional-des
siavl-backend-tradicional-des
LIVE:  map[initialDelaySeconds:60 timeoutSeconds:1 periodSeconds:10 successThreshold:1 failureThreshold:3 exec:map[command:[/bin/bash -c /opt/jboss/bin/livenessProbe.sh]]]
READY: map[successThreshold:1 failureThreshold:3 exec:map[command:[/bin/bash -c /opt/jboss/bin/readinessProbe.sh]] initialDelaySeconds:60 timeoutSeconds:1 periodSeconds:10]
RES:   map[limits:map[cpu:1 memory:2Gi] requests:map[cpu:10m memory:2Gi]]
MOUNT: [map[name:secrets mountPath:/usr/src/app/secrets_files] map[name:jboss-config-siavl-backend-tradicional mountPath:/tmp/standalone-okd.xml subPath:standalone-okd.xml] map[name:java-config-siavl-backend-tradicional mountPath:/opt/jboss/bin/standalone.conf subPath:standalone.conf]]
-sh-4.2$
-sh-4.2$
-sh-4.2$ D=siavl-backend-tradicional-des
-sh-4.2$ oc set probe dc/$D -n siavl-des -c $D --liveness --initial-delay-seconds=180 --timeout-seconds=15 --period-seconds=30 --failure-threshold=5
deploymentconfig.apps.openshift.io/siavl-backend-tradicional-des probes updated
-sh-4.2$ oc set probe dc/$D -n siavl-des -c $D --readiness --initial-delay-seconds=90 --timeout-seconds=15 --period-seconds=20 --failure-threshold=5
deploymentconfig.apps.openshift.io/siavl-backend-tradicional-des probes updated
-sh-4.2$ oc get pods -n siavl-des -w | grep tradicional
siavl-backend-tradicional-des-1-deploy          0/1       Completed   0          1h
siavl-backend-tradicional-des-2-deploy          0/1       Completed   0          1h
siavl-backend-tradicional-des-2-ppbxl           0/1       Running     16         1h
^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for c in java-config-siavl-backend java-config-siavl-backend-tradicional; do
>   echo "== $c"; oc get cm $c -n siavl-des -o yaml | grep -oE 'trustStore=[^" ]*'
> done
== java-config-siavl-backend
trustStore=/deployments/caixa-truststore-acteste-nprd.jks
== java-config-siavl-backend-tradicional
trustStore=/deployments/caixa-truststore-acteste-nprd.jks
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n siavl-des -w | grep tradicional
siavl-backend-tradicional-des-1-deploy          0/1       Completed   0          1h
siavl-backend-tradicional-des-2-deploy          0/1       Completed   0          1h
siavl-backend-tradicional-des-2-ppbxl           1/1       Running     16         1h

