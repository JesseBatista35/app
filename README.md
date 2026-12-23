oc get netnamespace siacc-des
oc get egressip 2>/dev/null | grep -i siacc

# testa se a app alcança a porta nova
oc rsh -n siacc-des dc/siacc-api-pix-des \
  timeout 5 bash -c '</dev/tcp/10.192.225.76/1457' && echo ABERTA || echo FALHOU
