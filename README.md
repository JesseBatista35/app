
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ D=siico-infocorp-privadas-unidades-des
-sh-4.2$ oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_ID}' | md5sum
cd746432931afa7ddac77f6ae2e7ab22  -
-sh-4.2$ oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_SECRET}' | md5sum
27deec120a88f14b446acc23b26fe094  -
-sh-4.2$ oc get pods -l name=$D
NAME                                            READY     STATUS    RESTARTS   AGE
siico-infocorp-privadas-unidades-des-16-lsspf   1/1       Running   0          66s
-sh-4.2$ oc rollout history dc/$D
deploymentconfigs "siico-infocorp-privadas-unidades-des"
REVISION        STATUS          CAUSE
15              Failed          manual change
16              Complete        manual change

-sh-4.2$ ItemEsperado
-sh: ItemEsperado: comando não encontrado
-sh-4.2$ Client IDcd746432931afa7ddac77f6ae2e7ab22
-sh: Client: comando não encontrado
-sh-4.2$ Client secret27deec120a88f14b446acc23b26fe094
-sh: Client: comando não encontrado
-sh-4.2$

P
siico-infocorp-privadas-unidades-des-16-lsspf
Running
