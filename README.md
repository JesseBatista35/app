oc get dc sipcs-auditoria-produz-des -n sipcs-des -o jsonpath='{..image}{"\n"}'
oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des -- sh -c 'ls /deployments/lib/main | grep smallrye-config'
