# sobe cópia do pod com shell, mantendo os init containers (BeyondTrust)
oc debug sipcs-auditoria-produz-des-66-4g4v8 -n sipcs-des -c sipcs-auditoria-produz-des

# dentro do debug:
ls -la /usr/src/app/secrets_files/SIPCS_DES/
F=/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
wc -c "$F"                       # tamanho esperado da senha?
tail -c 3 "$F" | od -c | head -2 # espaço / \n / \r no fim?

# testa a senha contra o keystore que a app usa (ajuste o path)
keytool -list -storetype PKCS12 -keystore /caminho/keystore-mq.p12 \
  -storepass "$(cat "$F")" >/dev/null && echo OK || echo FALHOU

env | grep -i KEYSTORE | cut -d= -f1   # só os nomes, sem valores
