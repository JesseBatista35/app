
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get route,svc,pods -n sisko-des | grep -i portal

route.route.openshift.io/sisko-frontend-portal-des   sisko-frontend-portal-des.apps.nprd.caixa             sisko-frontend-portal-des   web       edge/Redirect   None

service/sisko-frontend-portal-des   ClusterIP   25.128.219.162   <none>        8080/TCP,9113/TCP            560d
pod/sisko-frontend-portal-des-258-deploy   0/1       Completed   0          5d22h
pod/sisko-frontend-portal-des-259-deploy   0/1       Completed   0          26h
pod/sisko-frontend-portal-des-259-zh22g    2/2       Running     0          26h
-sh-4.2$ oc logs -l name=sisko-frontend-portal-des -n sisko-des --tail=50
error: You must provide one or more resources by argument or filename.
Example resource specifications include:
   '-f rsrc.yaml'
   '--filename=rsrc.json'
   '<resource> <name>'
   '<resource>'
-sh-4.2$ curl -vk https://sisko-frontend-portal-des.apps.nprd.caixa/ 2>&1 | grep -E "HTTP/|issuer|expire"
*       expire date: Jul 18 15:17:38 2029 GMT
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET / HTTP/1.1
< HTTP/1.1 200 OK
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
