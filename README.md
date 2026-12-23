O que verificar no OKD

bash
# Rotas, timeout atual e pods
oc get route -n simcn-des
oc get route -n simcn-des -o yaml | grep -i timeout
oc get pods -n simcn-des -o wide

# Log do backend enquanto o dev reproduz o erro
oc logs -f <pod-backend> -n simcn-des --timestamps

Para medir o tempo, use um token válido de um usuário de teste:

bash
curl -sk -o /dev/null -w "%{http_code} %{time_total}s\n" \
  -H "Authorization: Bearer $TOKEN" \
  "https://simcn-front-end-v3-des.apps.nprd.caixa/api/avisos/filtro?page=0&pageSize=50"

Repita direto no service do backend, de dentro do cluster, para tirar a rota do caminho.

Como interpretar

Resultado	Causa provável	Com quem fica
Cai em ~30s na rota, mas responde direto no service em 40s, por exemplo	Timeout da rota curto	Esteira
Não responde nem direto no service	Banco, integração ou thread presa	Dev, ou Redes se for firewall
Requisição não chega no log do backend	Proxy do front, service ou rota	Esteira

Se for o primeiro caso, o ajuste é este:

bash
oc annotate route <rota> -n simcn-des \
  haproxy.router.openshift.io/timeout=120s --overwrite

Se o front chama o backend por outra rota, ajuste as duas. Se houver nginx no front, veja também o proxy_read_timeout. Depois, leve a mudança para a release, senão o próximo deploy pode sobrescrever.

Próximo passo: a nota de hoje às 14:48 diz que o acesso ao OKD está restrito e sem previsão. Se você já tem acesso, chame o Igor Thiago (C159949) para uma sala: ele e a CESOB183 já pediram isso, e dá para reproduzir o erro com o log aberto. Sem acesso, a WO continua nossa, mas travada até normalizar.

Você está conseguindo acessar o OKD agora? Se sim, me manda a saída dos três primeiros comandos.
