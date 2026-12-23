
-sh-4.2$ oc get route -n simcn-des
NAME                     HOST/PORT                                PATH      SERVICES                              PORT      TERMINATION     WILDCARD
simcn-backend-des        simcn-backend-des.apps.nprd.caixa                  shield-simcn-backend-des-1883832445   http      edge/Redirect   None
simcn-front-end-v3-des   simcn-front-end-v3-des.apps.nprd.caixa             simcn-front-end-v3-des                web       edge/Redirect   None
simcn-frontend-des       simcn-frontend-des.apps.nprd.caixa                 simcn-frontend-des                    web       edge/Redirect   None
simcn-v3-backend-des     simcn-v3-backend-des.apps.nprd.caixa               simcn-v3-backend-des                  web       edge/Redirect   None
-sh-4.2$ oc get route -n simcn-des -o yaml | grep -i timeout
      haproxy.router.openshift.io/timeout: 10m
            f:haproxy.router.openshift.io/timeout: {}
-sh-4.2$ oc get pods -n simcn-des -o wide
NAME                                                   READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
shield-simcn-backend-des-1883832445-5489787f96-shwqb   1/1       Running     0          8d        25.1.32.32    ceadecldlx067.nprd.caixa   <none>           <none>
shield-simcn-backend-des-1883832445-5489787f96-x2wpq   1/1       Running     0          8d        25.1.45.248   ceadecldlx062.nprd.caixa   <none>           <none>
simcn-backend-des-306-q7l8w                            1/1       Running     0          2d4h      25.1.16.254   ceadecldlx037.nprd.caixa   <none>           <none>
simcn-backend-des-313-deploy                           0/1       Error       0          2d        25.2.17.110   ceadecldlx038.nprd.caixa   <none>           <none>
simcn-front-end-v3-des-8-deploy                        0/1       Completed   0          7d20h     25.3.37.7     ceadecldlx079.nprd.caixa   <none>           <none>
simcn-front-end-v3-des-9-69zbn                         2/2       Running     0          5d2h      25.3.31.236   ceadecldlx064.nprd.caixa   <none>           <none>
simcn-front-end-v3-des-9-deploy                        0/1       Completed   0          5d2h      25.1.20.186   ceadecldlx046.nprd.caixa   <none>           <none>
simcn-frontend-des-96-5m55r                            2/2       Running     0          2d3h      25.2.32.59    ceadecldlx068.nprd.caixa   <none>           <none>
simcn-frontend-des-96-deploy                           0/1       Completed   0          2d3h      25.0.14.39    ceadecldlx078.nprd.caixa   <none>           <none>
simcn-v3-backend-des-23-p66sn                          1/1       Running     0          13d       25.0.41.27    ceadecldlx085.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
