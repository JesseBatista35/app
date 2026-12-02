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
