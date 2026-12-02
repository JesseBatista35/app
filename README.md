OKD


Jesse Mouta Pereira Batista

Administrator
Home
Operators
Workloads
Pods
DeploymentsNão restaure o backup. Ajuste as probes. O DC novo já está certo em todo o resto.

1. Confira no backup os paths das duas probes:

bash
grep -h -A8 -E 'livenessProbe|readinessProbe' ~/bkp-sipcs-auditoria-*/deploymentconfig*.yaml ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml 2>/dev/null | grep -E 'Probe|path|port|initialDelay'

2. Aplique os paths no DC novo. Ajuste o da readiness se o backup mostrar outro:

bash
oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --liveness  --get-url=http://:8080/cartoes/cartao-credito/auditoria/produz/health/live
oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --readiness --get-url=http://:8080/cartoes/cartao-credito/auditoria/produz/health/ready
oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -w

O oc set probe dispara um rollout novo. O pod deve chegar a 1/1 Running.

3. Para não perder isso na próxima recriação: veja se a Library tem alguma variável de path de health ou de probe. Se tiver, aponte para esse caminho. Se não tiver, o ajuste manual fica valendo, porque a release só cria as probes quando cria a app. Foi por isso que o DC antigo tinha o path certo.
DeploymentConfigs
StatefulSets
Secrets
ConfigMaps
CronJobs
Jobs
DaemonSets
ReplicaSets
ReplicationControllers
HorizontalPodAutoscalers
PodDisruptionBudgets
Networking
Storage
Builds
Observe
Compute
User Management
Administration

Project: sipcs-des
Pods
Pod details
Pod
P
sipcs-auditoria-produz-des-2-6qcnb
Running

Actions
Details
Metrics
YAML
Environment
Logs
Events
Terminal
Streaming events...
Showing 17 events
Older events are not stored.
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
Successfully pulled image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261202.1629-1.0.0.2-SNAPSHOT" in 62.055094ms (62.062561ms including waiting)
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
Readiness probe failed: Get "http://25.1.22.154:8080/q/health/ready": dial tcp 25.1.22.154:8080: connect: connection refused
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
6 times in the last 0 minutes
Readiness probe failed: HTTP probe failed with statuscode: 404
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
2 times in the last 1 minute
Started container sipcs-auditoria-produz-des
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
2 times in the last 1 minute
Pulling image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261202.1629-1.0.0.2-SNAPSHOT"
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
2 times in the last 1 minute
Created container sipcs-auditoria-produz-des
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
Container sipcs-auditoria-produz-des failed liveness probe, will be restarted
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:07
Generated from kubelet on ceadecldlx049.nprd.caixa
3 times in the last 1 minute
Liveness probe failed: HTTP probe failed with statuscode: 404
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Successfully pulled image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261202.1629-1.0.0.2-SNAPSHOT" in 82.486174ms (82.493427ms including waiting)
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Container image "default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552" already present on machine
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Created container secrets-check
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Started container secrets-check
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from multus
Add eth0 [25.1.22.154/23] from openshift-sdn
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Container image "default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2" already present on machine
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Created container secrets-agent-sidecar
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from kubelet on ceadecldlx049.nprd.caixa
Started container secrets-agent-sidecar
PodPsipcs-auditoria-produz-des-2-6qcnb
NamespaceNSsipcs-des
2 de dez. de 2026, 17:06
Generated from default-scheduler
Successfully assigned sipcs-des/sipcs-auditoria-produz-des-2-6qcnb to ceadecldlx049.nprd.caixa



queboru coloquie o stati-init novamente

so que ta quebrando nas probles agente restrua o backup ou ajusta?
