1. Ver qual rota tem os 10m

bash
oc get route -n simcn-des -o custom-columns='NOME:.metadata.name,TIMEOUT:.metadata.annotations.haproxy\.router\.openshift\.io/timeout'

2. Ver para onde o front v3 manda o /api

bash
oc get pod simcn-front-end-v3-des-9-69zbn -n simcn-des -o jsonpath='{.spec.containers[*].name}{"\n"}'

for c in $(oc get pod simcn-front-end-v3-des-9-69zbn -n simcn-des -o jsonpath='{.spec.containers[*].name}'); do
  echo "=== $c"
  oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c $c -- sh -c 'grep -rnE "proxy_pass|proxy_read_timeout|location" /etc/nginx /opt/app-root/etc 2>/dev/null'
done

O pod tem 2 containers, então o proxy pode estar no segundo.

3. Ver o log do backend v3

bash
oc logs simcn-v3-backend-des-23-p66sn -n simcn-des --timestamps --tail=300 | grep -iE "error|exception|timeout|timed out|connection|pool|avisos|funcionalidades"

Esse pod está no ar há 13 dias, sem restart. O 504 foi registrado em 16/12, com ele já rodando, então pode haver conexão de banco presa ou pool esgotado.

Não aumente o timeout nem reinicie o pod ainda. Se a chamada estiver travada, o timeout maior só faz o usuário esperar mais, e o restart apaga a evidência.

À parte: o deploy 313 do simcn-backend-des falhou há 2 dias, e o que está no ar é o 306. Isso só importa para esta WO se o passo 2 mostrar que o v3 usa esse backend. Se for o caso, veja o motivo:

bash
oc logs simcn-backend-des-313-deploy -n simcn-des

Me manda a saída dos passos 1 a 3.
