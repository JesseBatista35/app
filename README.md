F=/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
P12=/deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
KT=$(command -v keytool || ls /usr/lib/jvm/*/bin/keytool | head -1)

echo "SIPCS_KEYSTORE_MQ=$SIPCS_KEYSTORE_MQ"          # é só o path, não é segredo
echo "env senha: ${#SIPCS_KEYSTORE_MQ_PASSWORD} chars"
case "$SIPCS_KEYSTORE_MQ_PASSWORD" in *'$'*|*_ENV*|*'#{'*) echo ">> ENV PARECE PLACEHOLDER NAO SUBSTITUIDO";; esac
echo "arquivo cofre: $(wc -c < "$F") bytes"; tail -c 3 "$F" | od -c | head -1

t(){ "$KT" -list -storetype PKCS12 -keystore "$P12" -storepass "$1" >/dev/null 2>&1 && echo "$2: OK" || echo "$2: FALHOU"; }
t "$SIPCS_KEYSTORE_MQ_PASSWORD"            "senha do ENV"
t "$(cat "$F")"                            "senha do COFRE"
t "$(tr -d ' \r\n' < "$F")"                "senha do COFRE (trim)"


oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml \
 | grep -A4 'name: SIPCS_KEYSTORE_MQ_PASSWORD' | sed -E 's/(value: ).*/\1<oculto>/'
