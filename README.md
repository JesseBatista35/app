NS=siavl-des
POD=siavl-backend-tradicional-des-2-ppbxl

echo "== Motivo da queda"
oc get pod $POD -n $NS -o jsonpath='{range .status.containerStatuses[*]}{.name}{" exit="}{.lastState.terminated.exitCode}{" motivo="}{.lastState.terminated.reason}{" inicio="}{.lastState.terminated.startedAt}{" fim="}{.lastState.terminated.finishedAt}{"\n"}{end}'

echo "== Eventos"
oc get events -n $NS | grep $POD | tail -15

echo "== JAVA_OPTIONS_APPEND"
oc set env dc/siavl-backend-tradicional-des -n $NS --list | grep '^JAVA_OPTIONS_APPEND'

echo "== Log da ultima queda"
oc logs $POD -n $NS --previous --tail=80

Sobre o NFS: não é a esteira que consulta o servidor. O OKD monta o disco no pod e a aplicação enxerga uma pasta normal. E pelo que vi o nosso OKD também é on-premise, então o NFS fica perto dele; o Blob é que ficaria fora, no Azure. Mas se vocês querem sair desse modelo, faz sentido avaliar: leva pro arquiteto e pro time de Nuvem.
