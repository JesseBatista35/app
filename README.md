oc get route,svc,pods -n sisko-des | grep -i portal
oc logs -l name=sisko-frontend-portal-des -n sisko-des --tail=50
curl -vk https://sisko-frontend-portal-des.apps.nprd.caixa/ 2>&1 | grep -E "HTTP/|issuer|expire"
