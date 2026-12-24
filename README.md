1. Por que a revisão 14 falhou

bash
oc project siico-des
oc logs siico-infocorp-privadas-unidades-des-14-deploy
oc rollout history dc/siico-infocorp-privadas-unidades-des
oc describe dc siico-infocorp-privadas-unidades-des

2. Por que o pod atual dá 500

bash
oc logs siico-infocorp-privadas-unidades-des-13-htb26 --tail=300
oc logs siico-infocorp-privadas-unidades-des-13-htb26 --since=24h \
  | grep -iE "error|exception|timeout|refused|ORA-|SQL|password|login" | tail -50

Se não aparecer nada, peça ao solicitante para repetir a chamada no Postman com oc logs -f aberto nesse pod. Se a chamada não chegar ao log, o gateway aponta para outro backend.

3. O que mudou da 13 para a 14

bash
D=siico-infocorp-privadas-unidades-des
diff <(oc get rc $D-13 -o yaml) <(oc get rc $D-14 -o yaml)

O diff pode expor senhas em variáveis, então mascare antes de colar aqui. Mudança feita dentro de um Secret ou ConfigMap não aparece nele.

4. Só depois de entender a falha, refazer o deploy

bash
oc rollout latest dc/siico-infocorp-privadas-unidades-des
oc rollout status dc/siico-infocorp-privadas-unidades-des
oc get pods -w | grep privadas-unidades

Não apague o pod da revisão 13 antes disso. Se a causa for configuração, ele pode não voltar, e a API passa de 500 para fora do ar. Confira também a Strategy no describe: com Recreate, o pod antigo cai antes de o novo subir.

Outro ponto a verificar: o siico-backend-des-153-9psdc tem 24 restarts, o último há 40h. Pode explicar parte dos timeouts relatados:

bash
oc logs siico-backend-des-153-9psdc --previous --tail=200
oc describe pod siico-backend-des-153-9psdc | grep -A8 "Last State"

Me mande primeiro a saída dos passos 1 e 2, que devem mostrar a causa.
