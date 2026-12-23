L=/infra_app/logs/sicnl
ls -lht $L | head -15
grep -c "Token is not active" $L/*.log*
grep -h "Token is not active" $L/*.log* | sort | tail -10
grep -hE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token" $L/*.log* | sort | tail -20


date -u; curl -skI --noproxy '*' https://logindes.caixa.gov.br/auth/ | grep -i '^date'

sed -n '2288,2305p' $J/domain/configuration/domain.xml | sed -E 's#(<credential[^>]*>)[^<]*#\1***#'

echo | openssl s_client -connect logindes.caixa.gov.br:443 -servername logindes.caixa.gov.br 2>/dev/null | openssl x509 -noout -subject -issuer -dates

/opt/open/java/jdk1.8.0_261/bin/keytool -list -v -keystore /infra_app/config/sicnl/cacerts -storepass changeit 2>/dev/null | grep -E 'Alias name|Owner:|Valid from'

