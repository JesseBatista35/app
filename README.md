
-sh-4.2$ oc get dc sipcs-auditoria-produz-des -n sipcs-des -o jsonpath='{..image}{"\n"}'
default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2 default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552 default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261202.1629-1.0.0.2-SNAPSHOT
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des -- sh -c 'ls /d                                                                                        eployments/lib/main | grep smallrye-config'
Debugging with pod/sipcs-auditoria-produz-des-debug, original command: <image entrypoint>
Waiting for pod to start ...
io.smallrye.config.smallrye-config-3.3.2.jar
io.smallrye.config.smallrye-config-common-3.3.2.jar
io.smallrye.config.smallrye-config-core-3.3.2.jar
io.smallrye.config.smallrye-config-source-file-system-3.3.2.jar

Removing debug pod ...
-sh-4.2$
