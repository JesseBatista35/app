
-sh-4.2$ oc debug sipcs-auditoria-produz-des-66-4g4v8 -n sipcs-des -c sipcs-auditoria-produz-des
Error from server (NotFound): pods "sipcs-auditoria-produz-des-66-4g4v8" not found
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc login --token=sha256~rQgUnEJXzJQcE1xt_96ElvpF2RAU02Od-gOhtxakyIk --server=https://api.nprd.caixa:6443
Logged into "https://api.nprd.caixa:6443" as "p585600@corp.caixa.gov.br" using the token provided.

You have access to 1012 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "simov-tqs".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug sipcs-auditoria-produz-des-66-4g4v8 -n sipcs-des -c sipcs-auditoria-produz-des
Error from server (NotFound): pods "sipcs-auditoria-produz-des-66-4g4v8" not found
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ls -la /usr/src/app/secrets_files/SIPCS_DES/
ls: não é possível acessar /usr/src/app/secrets_files/SIPCS_DES/: Arquivo ou diretório não encontrado
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ F=/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
-sh-4.2$
-sh-4.2$
-sh-4.2$ wc -c "$F"
wc: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ: Arquivo ou diretório não encontrado
-sh-4.2$ tail -c 3 "$F" | od -c | head -2 # espaço / \n / \r no fim?
tail: não foi possível abrir “/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ” para leitura: Arquivo ou diretório não encontrado
0000000
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ keytool -list -storetype PKCS12 -keystore /caminho/keystore-mq.p12 \
>   -storepass "$(cat "$F")" >/dev/null && echo OK || echo FALHOU
cat: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ: Arquivo ou diretório não encontrado
FALHOU
-sh-4.2$ env | grep -i KEYSTORE | cut -d= -f1
-sh-4.2$
