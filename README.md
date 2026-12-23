
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc annotate route simcn-front-end-v3-des simcn-v3-backend-des -n simcn-des haproxy.router.openshift.io/timeout=120s --overwrite
route.route.openshift.io/simcn-front-end-v3-des annotated
route.route.openshift.io/simcn-v3-backend-des annotated
-sh-4.2$ oc get route simcn-front-end-v3-des simcn-v3-backend-des -n simcn-des -o yaml | grep 'openshift.io/timeout: '
      haproxy.router.openshift.io/timeout: 120s
            f:haproxy.router.openshift.io/timeout: {}
      haproxy.router.openshift.io/timeout: 120s
            f:haproxy.router.openshift.io/timeout: {}
-sh-4.2$
