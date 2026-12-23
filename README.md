Dá para fazer agora, sem falar com ninguém. É DES, não reinicia pod e é reversível:

bash
oc annotate route simcn-front-end-v3-des simcn-v3-backend-des -n simcn-des haproxy.router.openshift.io/timeout=120s --overwrite

Confira se aplicou:

bash
oc get route simcn-front-end-v3-des simcn-v3-backend-des -n simcn-des -o yaml | grep 'openshift.io/timeout: '

Tem que aparecer 120s duas vezes.

Depois disso, a validação fica com o solicitante, pela própria WO:

Funcionou: a nossa parte está resolvida. Só falta colocar o timeout na release, para o próximo deploy não sobrescrever.
Continuou o 504: a chamada está passando dos 60s, que deve ser o limite do nginx do front, ou o backend está travando. Aí a WO vai para o time do SIMCN, com o que já levantamos.

Só não dá para considerar corrigido ainda, porque o erro não foi reproduzido com usuário logado. Aplica e me manda a saída da conferência.
