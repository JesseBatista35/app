Estado correto da Library (DES)

SIPCS-AUDITORIA-PRODUZ-BT-VAULT-DES

BT_SECRETS_LIST = SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ

Se a app também precisa da credencial de DB2, liste os dois com o delimitador , que o init usa:

SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ,SIPCS_DES/spcsrb01_db2_rel

SIPCS-AUDITORIA-PRODUZ-DES

_ENV.SIPCS_KEYSTORE_MQ_PASSWORD = '${SIPCS_KEYSTORE_ESTEIRA_MQ}'

Rode a release de novo e confira no debug com ls -la
