1. Pegue o log do init agora

O deploy costuma expirar em cerca de 10 minutos e remover o pod. Se ele já tiver sumido, rode oc rollout latest de novo; com a estratégia Rolling, o pod 13 é mantido.

bash
P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Init/{print $1}')
oc logs $P -c secrets-agent-sidecar
oc logs $P -c secrets-check
oc describe pod $P | grep -A12 "Last State"

Se o log mostrar algum valor de segredo, mascare antes de colar.

2. Compare com um módulo que subiu há 7 dias

bash
for m in unidades basicas empregados produtos; do
  D=siico-infocorp-privadas-$m-des
  echo "== $m"
  oc get secret bt-client-secret-$D -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
  oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_ID}' | md5sum
  oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_SECRET}' | md5sum
  oc describe dc $D | grep -E "SECRETS_LIST|BT_API_URL" | sort -u
done

Ele mostra só o hash, não a credencial. Se o client ID for igual e o secret diferente, o unidades provavelmente está com credencial antiga.

Log do init	Causa provável	Ação
400/401, invalid_client	Client secret expirado ou trocado, como no SIDIS	Atualizar o secret na Library e refazer a release; se não houver um válido, pedir à Segurança
403/404 ou segredo não encontrado	Falta permissão ou o nome no SECRETS_LIST está errado	Time do cofre
Timeout ou conexão recusada	Rede ou nó do sicsn.caixa, como no SIIFX
