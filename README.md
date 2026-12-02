
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc project sipcs-des
Now using project "sipcs-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$ oc get pods -l name=sipcs-auditoria-produz-des
NAME                                  READY     STATUS             RESTARTS         AGE
sipcs-auditoria-produz-des-62-tw667   0/1       CrashLoopBackOff   13 (4m41s ago)   48m
-sh-4.2$ oc get dc sipcs-auditoria-produz-des -o yaml | grep -B2 -A6 -E 'initContainers|volumeMounts|mountPath'
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /deployments/caixa-truststore-azure.jks
          name: caixa-truststore-azure
          subPath: caixa-truststore-azure.jks
        - mountPath: /usr/src/app/secrets_files
          name: secrets
        - mountPath: /deployments/caixa-truststore-acteste-nprd.jks
          name: caixa-truststore-acteste-nprd
          subPath: caixa-truststore-acteste-nprd.jks
        - mountPath: /deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
          name: mtls
          subPath: mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
        - mountPath: /deployments/caixa-truststore-azure_v12.jks
          name: caixa-truststore-azure-v12
          subPath: caixa-truststore-azure_v12.jks
      dnsPolicy: ClusterFirst
      imagePullSecrets:
      - name: registry-secret
      initContainers:
      - env:
        - name: SECRETS_PATH
          value: /usr/src/app/secrets_files
        - name: BT_API_URL
          value: https://sicsn.caixa/BeyondTrust/api/public/v3
        - name: CLIENT_ID
--
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /usr/src/app/secrets_files
          name: secrets
      - command:
        - /bin/bash
        - /script/bt-check.sh
        env:
        - name: SECRETS_PATH
--
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /usr/src/app/secrets_files
          name: secrets
        - mountPath: /script
          name: script-bt-volume
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug dc/sipcs-auditoria-produz-des -c sipcs-auditoria-produz-des
Debugging with pod/sipcs-auditoria-produz-des-debug, original command: <image entrypoint>
Waiting for pod to start ...
If you don't see a command prompt, try pressing enter.
sh-4.4$ find / -path /proc -prune -o \( -name 'SIPCS_KEYSTORE*' -o -name '*.p12' -o -name '*.pfx' \) -print 2>/dev/null
/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
/usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ_Metadata
/deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
sh-4.4$ env | grep -i -E 'KEYSTORE|MQ|SSL' | cut -d= -f1
SIPCS_MQ_AUDITORIA_NOME_FILA
SSO_INTERNET_LOGIN_PUBLICKEY
SIPCS_MQ_AUDI_CHANNEL
JAVA_OPTIONS_APPEND
SIPCS_SAT_WEBSERVICE_DES_SERVICE_PORT_WEB_SSL
SIPCS_MQ_AUDI_POOL_MAX_CONEXAO
SIPCS_MQ_AUDI_QMGR
SSO_INTERNET_LOGINX_PUBLICKEY
SIPCS_KEYSTORE_MQ
SIPCS_KEYSTORE_MQ_PASSWORD
SIPCS_MQ_AUDITORIA_NOME_FILA_DESTINATION
SSO_INTRANET_PUBLICKEY
SIPCS_MQ_AUDI_USER
SIPCS_MQ_AUDI_PORT
SSO_INTERNET_LOGIN2_PUBLICKEY
SIPCS_MQ_AUDI_POOL_MAX_SESSAO_CONEXAO
SIPCS_MQ_AUDI_HOST
sh-4.4$
sh-4.4$
sh-4.4$
sh-4.4$
