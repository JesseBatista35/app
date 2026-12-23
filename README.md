-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for r in simcn-front-end-v3-des simcn-v3-backend-des; do
>   echo "== $r"
>   oc get route $r -n simcn-des -o yaml | grep 'openshift.io/timeout:' | grep -v 'f:'
> done
== simcn-front-end-v3-des
== simcn-v3-backend-des
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c simcn-front-end-v3-des -- \
>   curl -s -m 180 -o /dev/null -w "service: %{http_code} %{time_total}s\n" \
>   -H "Authorization: Bearer $TOKEN" \
>   "http://simcn-v3-backend-des:8080/avisos/filtro?page=0&pageSize=50"
service: 401 0.004968s
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -sk -m 180 -o /dev/null -w "front: %{http_code} %{time_total}s\n" \
>   -H "Authorization: Bearer $TOKEN" \
>   "https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50"
front: 401 0,150s
-sh-4.2$ Service responde 200 em mais de 30s e o front dá 504 em ~30s: o limite é a rota. Ajustamos rotas e nginx, e o dev avalia a lentidão.
-sh: Service: comando não encontrado
-sh-4.2$ Service também trava: o problema é backend ou banco, e aumentar o timeout não resolve.
-sh: Service: comando não encontrado
-sh-4.2$ Service rápido e front com 504: o problema está entre o nginx e o router, e fica conosco.
-sh: Service: comando não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec simcn-v3-backend-des-23-p66sn -n simcn-des -- sh -c \
>   'for i in $(seq 1 100); do getent hosts oracle-nprd-1000.caixa >/dev/null || echo "falhou $i"; sleep 1; done'
^C
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ -sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c simcn-front-end-v3-des -- \
>   curl -s -m 180 -o /dev/null -w "service: %{http_code} %{time_total}s\n" \
>   -H "Authorization: Bearer $TOKEN" \
>   "http://simcn-v3-backend-des:8080/avisos/filtro?page=0&pageSize=50"
service: 401 0.004968s
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -sk -m 180 -o /dev/null -w "front: %{http_code} %{time_total}s\n" \
>   -H "Authorization: Bearer $TOKEN" \
>   "https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50"
front: 401 0,150s
-sh-4.2$ Service responde 200 em mais de 30s e o front dá 504 em ~30s: o limite é a rota. Ajustamos rotas e nginx, e o dev avalia a lentidão.
-sh: Service: comando não encontrado
-sh-4.2$ Service também trava: o problema é backend ou banco, e aumentar o timeout não resolve.
-sh: Service: comando não encontrado
-sh-4.2$ Service rápido e front com 504: o problema está entre o nginx e o router, e fica conosco.
-sh: Service: comando não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec simcn-v3-backend-des-23-p66sn -n simcn-des -- sh -c \
>   'for i in $(seq 1 100); do getent hosts oracle-nprd-1000.caixa >/dev/null || echo "falhou $i"; sleep 1; done'

-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$ for r in simcn-front-end-v3-des simcn-v3-backend-des; do
-sh: erro de sintaxe próximo do `token' não esperado `do'
-sh-4.2$ >   echo "== $r"
-sh: == simcn-v3-backend-des: comando não encontrado
-sh-4.2$ >   oc get route $r -n simcn-des -o yaml | grep 'openshift.io/timeout:' | grep -v 'f:'
-sh: get: comando não encontrado
-sh-4.2$ > done
-sh-4.2$ == simcn-front-end-v3-des
-sh: ==: comando não encontrado
-sh-4.2$ == simcn-v3-backend-des
-sh: ==: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$ oc exec simcn-front-end-v3-des-9-69zbn -n simcn-des -c simcn-front-end-v3-des -- \
> >   curl -s -m 180 -o /dev/null -w "service: %{http_code} %{time_total}s\n" \
> >   -H "Authorization: Bearer $TOKEN" \
> >   "http://simcn-v3-backend-des:8080/avisos/filtro?page=0&pageSize=50"
-sh: http://simcn-v3-backend-des:8080/avisos/filtro?page=0&pageSize=50: Arquivo ou diretório não encontrado
-sh-4.2$ service: 401 0.004968s
-sh: service:: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$ curl -sk -m 180 -o /dev/null -w "front: %{http_code} %{time_total}s\n" \
> >   -H "Authorization: Bearer $TOKEN" \
> >   "https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50"
-sh: https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50: Arquivo ou diretório não encontrado
-sh-4.2$ front: 401 0,150s
-sh: front:: comando não encontrado
-sh-4.2$ -sh-4.2$ Service responde 200 em mais de 30s e o front dá 504 em ~30s: o limite é a rota. Ajustamos rotas e nginx, e o dev avalia a lentidão.
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh: Service: comando não encontrado
-sh: -sh:: comando não encontrado
-sh-4.2$ -sh-4.2$ Service também trava: o problema é backend ou banco, e aumentar o timeout não resolve.
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh: Service: comando não encontrado
-sh: -sh:: comando não encontrado
-sh-4.2$ -sh-4.2$ Service rápido e front com 504: o problema está entre o nginx e o router, e fica conosco.
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh: Service: comando não encontrado
-sh: -sh:: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$
-sh: -sh-4.2$: comando não encontrado
-sh-4.2$ -sh-4.2$ oc exec simcn-v3-backend-des-23-p66sn -n simcn-des -- sh -c \
> >   'for i in $(seq 1 100); do getent hosts oracle-nprd-1000.caixa >/dev/null || echo "falhou $i"; sleep 1; done'
-sh: for i in $(seq 1 100); do getent hosts oracle-nprd-1000.caixa >/dev/null || echo "falhou $i"; sleep 1; done: Arquivo ou diretório não encontrado
-sh-4.2$
-sh-4.2$
