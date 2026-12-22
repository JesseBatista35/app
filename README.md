1. Veja o estado agora
bash
NS=siacc-des
APP=dc/siacc-api-pix-des

oc get pods -n $NS | grep siacc-api-pix-des
oc get rc -n $NS | grep siacc-api-pix-des
oc get events -n $NS --sort-by=.lastTimestamp | grep -i siacc-api-pix | tail -15
ls -l *.p12 *.pfx 2>/dev/null
2A. Se você ainda não tem o .p12: desfaça

Isso remove só o volume que acabamos de adicionar e pode reiniciar o pod:

bash
oc set volume $APP -n $NS --remove --name=siacc-api-pix-mq-keystore
oc rollout status $APP -n $NS
oc set volume $APP -n $NS

O siacc-api-pix-mq-keystore não deve mais aparecer na lista. Depois, peça o arquivo na sala do CESET.
