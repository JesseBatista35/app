Confirmar (o valor é só o placeholder, pode listar)
bash
oc set env dc/sipcs-auditoria-produz-des -n sipcs-des --list | grep KEYSTORE_MQ_PASSWORD

Se aparecer SIPCS_KEYSTORE_MQ_PASSWORD= vazio, está confirmado.

Correção na Library (SIPCS-AUDITORIA-PRODUZ-DES)
_ENV.SIPCS_KEYSTORE_MQ_PASSWORD = '${SIPCS_KEYSTORE_ESTEIRA_MQ}'

Mantenha as aspas simples e o nome do secret do cofre. Depois, rode a release de novo.

No DC, deve aparecer SIPCS_KEYSTORE_MQ_PASSWORD=${SIPCS_KEYSTORE_ESTEIRA_MQ}, sem as aspas, porque o shell as remove. O SmallRye então busca o valor no arquivo /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ, e esse a gente já testou: abre o .p12.
