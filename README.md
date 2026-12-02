oc logs $POD -n sipcs-des -c secrets-agent-sidecar | grep -E 'secret path|File saved|ERROR|"errors"' -A1
oc logs $POD -n sipcs-des -c secrets-check | tail -20
oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des -- ls -la /usr/src/app/secrets_files/SIPCS_DES/
