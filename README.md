sh-4.2$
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
-sh-4.2$ oc rollout history dc/sisko-frontend-portal-des -n sisko-des
deploymentconfigs "sisko-frontend-portal-des"
REVISION        STATUS          CAUSE
258             Complete        manual change
259             Complete        manual change

-sh-4.2$ oc describe rc sisko-frontend-portal-des-259 -n sisko-des | grep -iE "cause|created|image"
              openshift.io/deployer-pod.created-at=2026-12-02 16:01:45 +0000 UTC
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sisko-frontend-portal:1.16.2.3
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/nginx-prometheus-exporter
-sh-4.2$ oc logs sisko-frontend-portal-des-259-zh22g -c sisko-frontend-portal-des -n sisko-des --tail=50
[03/Dec/2026:15:14:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321649.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321659.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321659.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321669.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321669.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321679.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321679.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321689.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321689.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321699.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:14:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321699.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321709.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321709.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321719.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321719.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321729.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321729.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321739.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321739.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321749.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321749.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321759.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:15:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321759.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321769.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321769.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321779.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321779.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321789.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321789.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321799.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321799.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321809.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321809.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321819.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321819.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:16:59 -0300] 25.3.0.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321819.721 request_time 0.000 200 45730 - curl/7.29.0 10.116.4.156
[03/Dec/2026:15:17:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321829.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321829.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321839.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:19 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321839.464 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321849.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:29 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321849.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321859.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:39 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321859.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321869.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:49 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321869.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321879.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:17:59 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321879.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:18:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321889.463 request_time 0.000 200 45730 - kube-probe/1.25 -
[03/Dec/2026:15:18:09 -0300] 25.1.22.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1796321889.463 request_time 0.000 200 45730 - kube-probe/1.25 -
-sh-4.2$
