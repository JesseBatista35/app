
-sh-4.2$
-sh-4.2$ oc logs $POD -n sipcs-des -c secrets-agent-sidecar | grep -E 'secret path|File saved|ERROR|"errors"' -A1
2026-12-02 18:00:41,428 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) **************** secret path: SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ *****************
2026-12-02 18:00:41,433 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Calling get_secret_by_path endpoint: /secrets-safe/secrets?path=SIPCS_DES&separator=%2F&version=3.1&title=SIPCS_KEYSTORE_ESTEIRA_MQ
--
2026-12-02 18:00:41,523 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) File saved succesfully: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ_Metadata
2026-12-02 18:00:41,524 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) File saved succesfully: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
2026-12-02 18:00:41,524 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Calling sign_app_out endpoint: https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/Signout
--
        "errors": []
    }
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs $POD -n sipcs-des -c secrets-check | tail -20

--- Resultados da Comparacao ---
Sucesso! O conteudo do diretorio corresponde a lista esperada.
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des -- ls -la /usr/src/app/secrets_files/SIPCS_DES/
Debugging with pod/sipcs-auditoria-produz-des-debug, original command: <image entrypoint>
Waiting for pod to start ...
total 8
drwxr-xr-x. 2 1337 root  80 Dec  2 16:21 .
drwxrwxrwt. 3 root root  60 Dec  2 16:21 ..
-rw-r--r--. 1 1337 root  14 Dec  2 16:21 SIPCS_KEYSTORE_ESTEIRA_MQ
-rw-r--r--. 1 1337 root 671 Dec  2 16:21 SIPCS_KEYSTORE_ESTEIRA_MQ_Metadata

Removing debug pod ...
-sh-4.2$
