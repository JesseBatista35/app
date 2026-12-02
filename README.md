Não restaure o backup. Ajuste as probes. O DC novo já está certo em todo o resto.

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
