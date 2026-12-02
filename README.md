
sh-4.4$
sh-4.4$
sh-4.4$
sh-4.4$ F=/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
sh-4.4$ P12=/deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
sh-4.4$ KT=$(command -v keytool || ls /usr/lib/jvm/*/bin/keytool | head -1)
sh-4.4$
sh-4.4$ echo "SIPCS_KEYSTORE_MQ=$SIPCS_KEYSTORE_MQ"          # é só o path, não é segredo
SIPCS_KEYSTORE_MQ=/deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
sh-4.4$ echo "env senha: ${#SIPCS_KEYSTORE_MQ_PASSWORD} chars"
env senha: 28 chars
sh-4.4$ case "$SIPCS_KEYSTORE_MQ_PASSWORD" in *'$'*|*_ENV*|*'#{'*) echo ">> ENV PARECE PLACEHOLDER NAO SUBSTITUIDO";; esac
>> ENV PARECE PLACEHOLDER NAO SUBSTITUIDO
sh-4.4$ echo "arquivo cofre: $(wc -c < "$F") bytes"; tail -c 3 "$F" | od -c | head -1
arquivo cofre: 14 bytes
0000000   8   O   S
sh-4.4$
sh-4.4$ t(){ "$KT" -list -storetype PKCS12 -keystore "$P12" -storepass "$1" >/dev/null 2>&1 && echo "$2: OK" || echo "$2: FALHOU"; }
sh-4.4$ t "$SIPCS_KEYSTORE_MQ_PASSWORD"            "senha do ENV"
senha do ENV: FALHOU
sh-4.4$ t "$(cat "$F")"                            "senha do COFRE"
senha do COFRE: OK
sh-4.4$ t "$(tr -d ' \r\n' < "$F")"                "senha do COFRE (trim)"
senha do COFRE (trim): OK
sh-4.4$
sh-4.4$
sh-4.4$
sh-4.4$ oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml \
>  | grep -A4 'name: SIPCS_KEYSTORE_MQ_PASSWORD' | sed -E 's/(value: ).*/\1<oculto>/'
sh: oc: command not found
sh-4.4$
