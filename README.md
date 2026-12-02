oc rollout cancel dc/sipcs-auditoria-produz-des -n sipcs-des
sleep 15
oc rollout latest dc/sipcs-auditoria-produz-des -n sipcs-des
oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -w
