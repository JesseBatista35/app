
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc login --token=sha256~NlO_st--0uCXISpN8Jin3o6WjQnLi7LAhI5ET3am6rg --server=https://api.nprd.caixa:6443
Logged into "https://api.nprd.caixa:6443" as "p585600@corp.caixa.gov.br" using the token provided.

You have access to 1012 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "sipcs-des".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des
Debugging with pod/sipcs-auditoria-produz-des-debug, original command: <image entrypoint>
Waiting for pod to start ...
If you don't see a command prompt, try pressing enter.
sh-4.4$ env | grep -i -E 'SMALLRYE|VAULT'
SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS=/usr/src/app/secrets_files/SIPCS_DES/
sh-4.4$ ls -la /usr/src/app/secrets_files/SIPCS_DES/
total 8
drwxr-xr-x. 2 1337 root  80 Dec  2 16:07 .
drwxrwxrwt. 3 root root  60 Dec  2 16:07 ..
-rw-r--r--. 1 1337 root   7 Dec  2 16:07 spcsrb01_db2_rel
-rw-r--r--. 1 1337 root 729 Dec  2 16:07 spcsrb01_db2_rel_Metadata
sh-4.4$ ls /deployments/lib/main | grep -i smallrye-config
io.smallrye.config.smallrye-config-3.3.2.jar
io.smallrye.config.smallrye-config-common-3.3.2.jar
io.smallrye.config.smallrye-config-core-3.3.2.jar
io.smallrye.config.smallrye-config-source-file-system-3.13.2.jar
sh-4.4$
sh-4.4$ exit
exit

Removing debug pod ...
-sh-4.2$ oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml | grep -i -A8 -E 'envFrom|SMALLRYE'
        - name: SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS
          valueFrom:
            secretKeyRef:
              key: SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS
              name: sipcs-auditoria-produz-des
        image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261201.2255-1.0.0.2-SNAPSHOT
        imagePullPolicy: Always
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /cartoes/cartao-credito/auditoria/produz/health/live
            port: 8080
-sh-4.2$
