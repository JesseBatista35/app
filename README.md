Parece que você colou as minhas instruções, e não a saída dos comandos. Roda isto no sbrdeapllx0001 (já como jboss) e cola aqui o que aparecer no terminal:

bash
cd /opt/jboss/jboss-eap/dc/configuration
ls host*.xml
grep -A2 '<domain-controller>' host*.xml
awk '/<server-group name=/{sg=$0} /SICCR_PJ_(TESTE_MOCK_RETORNO_SICLI|IS_SICLI_REST_MOCK)/{print NR": "sg; print "    "$0}' domain.xml
grep -n '<server-group name=' domain.xml

Se a lista de server-groups vier muito grande, filtra só pelo SIFEC/SICCR:

bash
grep -n '<server-group name=' domain.xml | grep -i 'sifec\|siccr'
