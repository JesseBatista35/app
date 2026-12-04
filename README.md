# no 1790: o agente já está instalado?
rpm -qa | grep -i qualys

# o arquivo existe com outro nome?
curl -k -s https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/ | grep -i qualys
curl -k -sI https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/QualysCloudAgent.rpm | head -1
