1. Remova o pod de debug esquecido. É o -71-bpc8x-debug, de 38 minutos atrás, aberto por alguém em outra sessão:

bash
oc delete pod sipcs-auditoria-produz-des-71-bpc8x-debug-758fb -n sipcs-des

2. Me manda o log da task que falhou. Não dá para dizer a causa sem ele. No Azure DevOps, abra a release, clique na task em vermelho e copie as últimas 40 a 50 linhas, até o ##[error].

3. Se precisar devolver o módulo ao ar agora, o DC antigo pode ser restaurado com segurança, porque não há nada da release nova que gere conflito:

bash
oc apply -f ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml

Esse DC já tem as variáveis certas, então deve subir no mesmo estado de antes de apagar. Mesmo restaurando, ainda preciso do log, para entender por que a esteira não consegue criar o módulo do zero.






1. Listar o que sobrou do módulo:

bash
oc get all,route,cm,secret,pvc,hpa -n sipcs-des -o name | grep auditoria-produz

2. Backup de tudo que apareceu:

bash
mkdir -p ~/bkp-sipcs-auditoria-$(date +%H%M) && cd $_
for o in $(oc get all,route,cm,secret,pvc,hpa -n sipcs-des -o name | grep auditoria-produz); do
  oc get $o -n sipcs-des -o yaml > $(echo $o | tr '/' '_').yaml
done
ls -l

3. Apagar os objetos, exceto secrets e PVCs:

bash
oc get all,route,cm,hpa -n sipcs-des -o name | grep auditoria-produz
# confira a lista acima antes de apagar
oc get all,route,cm,hpa -n sipcs-des -o name | grep auditoria-produz | xargs oc delete -n sipcs-des
oc get all,route -n sipcs-des -o name | grep auditoria-produz   # deve voltar vazio

Manter os dois secrets (sipcs-auditoria-produz-des e bt-client-secret-...) é seguro: eles já existiam nas releases anteriores e a esteira os atualiza. Se aparecer algum PVC, não apague, porque é dado.

4. Rode a release de DES. Agora ela deve entrar na criação da app.

Se a "Criando nova APP" ainda disser "Essa aplicação já está criada", me manda o resultado do comando do passo 1. Vai ter sobrado algum objeto, e ele é o que o script usa na checagem.



ano teria que apgar essa secret tbm
