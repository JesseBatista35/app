
-sh-4.2$
-sh-4.2$ oc get pod siavl-backend-des-86-b6w5b -n siavl-des -o jsonpath='{range .spec.volumes[*]}{.name}{" pvc="}{.persistentVolumeClaim.claimName}{" nfs="}{.nfs.server}{":"}{.nfs.path}{"\n"}{end}{range .spec.containers[*].volumeMounts[*]}{.name}{" -> "}{.mountPath}{"\n"}{end}'
caixa-truststore-acteste-nprd pvc= nfs=:
jboss-config-siavl-backend pvc= nfs=:
java-config-siavl-backend pvc= nfs=:
kube-api-access-jplrm pvc= nfs=:
caixa-truststore-acteste-nprd -> /deployments/caixa-truststore-acteste-nprd.jks
jboss-config-siavl-backend -> /tmp/standalone-okd.xml
java-config-siavl-backend -> /opt/jboss/bin/standalone.conf
kube-api-access-jplrm -> /var/run/secrets/kubernetes.io/serviceaccount
-sh-4.2$



ele nao usa, so usa o que esa na vm jboss legado  legadissico, foi desativado na crisse de segurança
