D=siavl-backend-tradicional-des
T=caixa-truststore-acteste-nprd

oc set volume dc/$D -n siavl-des --add --name=$T -t secret --secret-name=$T \
  -m /deployments/$T.jks --sub-path=$T.jks -c $D

oc rollout latest dc/$D -n siavl-des
oc rollout status dc/$D -n siavl-des



oc get pods -n siavl-des | grep tradicional
P=$(oc get pods -n siavl-des -l deploymentconfig=$D --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')
oc exec -n siavl-des $P -- ls -l /deployments/$T.jks
oc logs $P -n siavl-des | grep -c trustAnchors
