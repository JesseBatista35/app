1. Timeout por rota e config do nginx

bash
for r in simcn-front-end-v3-des simcn-v3-backend-des; do
  echo "== $r"
  oc get route $r -n simcn-des -o yaml | grep 'openshift.io/timeout:' | grep -v 'f:'
done

oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c simcn-front-end-v3-des -- cat /opt/app-root/etc/nginx.default.d/simcn-nginx.conf
oc get svc simcn-v3-backend-des -n simcn-des

2. Teste decisivo: medir direto no service e pela URL

Use o token de um usuário de teste. No backend, o caminho é sem /api, porque o nginx remove esse trecho. Se o service não usar a porta 8080, ajuste.

bash
TOKEN='<token>'

# Direto no service
oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c simcn-front-end-v3-des -- \
  curl -s -m 180 -o /dev/null -w "service: %{http_code} %{time_total}s\n" \
  -H "Authorization: Bearer $TOKEN" \
  "http://simcn-v3-backend-des:8080/avisos/filtro?page=0&pageSize=50"

# Caminho completo
curl -sk -m 180 -o /dev/null -w "front: %{http_code} %{time_total}s\n" \
  -H "Authorization: Bearer $TOKEN" \
  "https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50"
Service responde 200 em mais de 30s e o front dá 504 em ~30s: o limite é a rota. Ajustamos rotas e nginx, e o dev avalia a lentidão.
Service também trava: o problema é backend ou banco, e aumentar o timeout não resolve.
Service rápido e front com 504: o problema está entre o nginx e o router, e fica conosco.

3. Confirmar o DNS

bash
oc exec simcn-v3-backend-des-23-p66sn -n simcn-des -- sh -c \
  'for i in $(seq 1 100); do getent hosts oracle-nprd-1000.caixa >/dev/null || echo "falhou $i"; sleep 1; done'

Se falhar, encaminhe à equipe de infra do OKD/DNS, citando o nó ceadecldlx085.

Deploy 313 (fora desta WO): falhou porque pede 30m de CPU e o mínimo do namespace é 200m. A correção é subir o request para 200m na release.

Não reinicie o backend v3 antes de conferir isso nele também. Se o request estiver abaixo de 200m, o pod novo não sobe:

bash
oc get pod simcn-v3-backend-des-23-p66sn -n simcn-des -o jsonpath='{.spec.containers[*].resources}{"\n"}'

Me manda primeiro os passos 1 e 2, sem o token.
