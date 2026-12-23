
-sh-4.2$
-sh-4.2$ oc get netnamespace siacc-des
NAME        NETID      EGRESS IPS
siacc-des   16712178   ["10.116.220.161"]
-sh-4.2$ oc get egressip 2>/dev/null | grep -i siacc
-sh-4.2$
-sh-4.2$ # testa se a app alcança a porta nova
-sh-4.2$ oc rsh -n siacc-des dc/siacc-api-pix-des \
>   timeout 5 bash -c '</dev/tcp/10.192.225.76/1457' && echo ABERTA || echo FALHOU
ABERTA
-sh-4.2$
