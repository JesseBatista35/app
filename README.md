1. Veja os certificados que o ambiente entrega

Confirme os hosts (supondo que o namespace de TQS seja siepr-tqs):

bash
oc get route -n siepr-des
oc get route -n siepr-tqs

Rode para o front e o back de cada ambiente:

bash
HOST=siepr-frontend-intranet-tqs.apps.nprd.caixa
openssl s_client -connect $HOST:443 -servername $HOST -showcerts </dev/null 2>/dev/null | grep -E "s:|i:|Verify"
openssl s_client -connect $HOST:443 -servername $HOST </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

2. Interprete o resultado

Resultado	Onde tratar
Emissor Icptestes, dentro da validade, SAN correto e Sub enviada	Estação: instalar a cadeia
Vencido, SAN errado ou sem a Sub	Rota/ingress no OKD: corrigir no ambiente
Abre normal em outra máquina da Caixa	Reforça que é a estação
