getent hosts cadsvitrlx273.intra.caixa.gov.br     # é o mesmo 10.122.162.58?
curl -k -sI https://cadsvitrlx273.intra.caixa.gov.br/pub/QualysCloudAgent.rpm | head -1
curl -k -sI https://cadsvitrlx273.intra.caixa.gov.br/pub/RegistraSatellite-v5.sh | head -1
curl -k -sI https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/RegistraSatellite-v5.sh | head -1
