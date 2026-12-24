4.2$
-sh-4.2$
-sh-4.2$ NS=siavl-des
-sh-4.2$ DC=siavl-atddigital-backend-des
-sh-4.2$ POD=siavl-atddigital-backend-des-182-gh57b
-sh-4.2$
-sh-4.2$ echo "=== 1. arquivos do cofre"
=== 1. arquivos do cofre
-sh-4.2$ oc debug dc/$DC -n $NS -c $DC -- ls -lR /usr/src/app/secrets_files/
Debugging with pod/siavl-atddigital-backend-des-debug, original command: <image entrypoint>
Waiting for pod to start ...
/usr/src/app/secrets_files/:
total 0
drwxr-xr-x. 2 1337 root 160 Dec 24 17:18 SIAVL_DES

/usr/src/app/secrets_files/SIAVL_DES:
total 24
-rw-r--r--. 1 1337 root  36 Dec 24 17:18 CLISERAVL_SSO_INTRA
-rw-r--r--. 1 1337 root 657 Dec 24 17:18 CLISERAVL_SSO_INTRA_Metadata
-rw-r--r--. 1 1337 root  10 Dec 24 17:18 SAVLSD01_ORACLE
-rw-r--r--. 1 1337 root 652 Dec 24 17:18 SAVLSD01_ORACLE_Metadata
-rw-r--r--. 1 1337 root  36 Dec 24 17:18 SIAVL_BT_APIKEY
-rw-r--r--. 1 1337 root 658 Dec 24 17:18 SIAVL_BT_APIKEY_Metadata

Removing debug pod ...
-sh-4.2$
-sh-4.2$ echo "=== 2. variavel do Spring"
=== 2. variavel do Spring
-sh-4.2$ oc set env dc/$DC -n $NS --list | grep SPRING_CONFIG_IMPORT
SPRING_CONFIG_IMPORT=configtree:/usr/src/app/secrets_files/
-sh-4.2$
-sh-4.2$ echo "=== 3. onde cada container monta os volumes"
=== 3. onde cada container monta os volumes
-sh-4.2$ oc get dc $DC -n $NS -o jsonpath='{range .spec.template.spec.initContainers[*]}{.name}{" -> "}{.volumeMounts[*].mountPath}{"\n"}{end}{range .spec.template.spec.containers[*]}{.name}{" -> "}{.volumeMounts[*].mountPath}{"\n"}{end}'
secrets-agent-sidecar -> /usr/src/app/secrets_files
siavl-atddigital-backend-des -> /usr/src/app/secrets_files /deployments/caixa-truststore-acteste-nprd.jks
-sh-4.2$
-sh-4.2$ echo "=== 4. log do init do cofre"
=== 4. log do init do cofre
-sh-4.2$ oc logs $POD -n $NS -c secrets-agent-sidecar --tail=40
            "Name": "SAVLDS02"
        }
    },
    "output": {
        "secrets": [
            {
                "path": "SIAVL_DES/CLISERAVL_SSO_INTRA_Metadata",
                "content": "{\"Username\": null, \"Group\": null, \"FileName\": null, \"FileHash\": null, \"Text\": null, \"SecretType\": \"Text\", \"Id\": \"c16ea09a-29cb-4959-ff58-08dee692d6d1\", \"Title\": \"CLISERAVL_SSO_INTRA\", \"Description\": \"\", \"OwnerId\": null, \"GroupId\": null, \"FolderId\": \"6ca7876c-f811-4202-98b4-08dee77eb360\", \"CreatedOn\": \"2026-07-21T23:22:05.95Z\", \"CreatedBy\": \"Lucas Santos\", \"ModifiedOn\": \"2026-08-11T13:23:46.5509959Z\", \"ModifiedBy\": \"Joao Oliveira\", \"Owner\": null, \"Folder\": \"SIAVL_DES\", \"FolderPath\": \"SIAVL_DES\", \"Owners\": [{\"OwnerId\": null, \"GroupId\": null, \"UserId\": 1924, \"Owner\": null, \"Name\": \"SAVLDS02\", \"Email\": null}], \"OwnerType\": null, \"Notes\": \"\", \"Urls\": []}"
            },
            {
                "path": "SIAVL_DES/CLISERAVL_SSO_INTRA",
                "content": "***************"
            },
            {
                "path": "SIAVL_DES/SAVLSD01_ORACLE_Metadata",
                "content": "{\"Username\": null, \"Group\": null, \"FileName\": null, \"FileHash\": null, \"Text\": null, \"SecretType\": \"Text\", \"Id\": \"833b5364-8f06-4aa0-ff59-08dee692d6d1\", \"Title\": \"SAVLSD01_ORACLE\", \"Description\": \"\", \"OwnerId\": null, \"GroupId\": null, \"FolderId\": \"6ca7876c-f811-4202-98b4-08dee77eb360\", \"CreatedOn\": \"2026-07-21T23:22:49.12Z\", \"CreatedBy\": \"Lucas Santos\", \"ModifiedOn\": \"2026-08-11T13:23:59.431448Z\", \"ModifiedBy\": \"Joao Oliveira\", \"Owner\": null, \"Folder\": \"SIAVL_DES\", \"FolderPath\": \"SIAVL_DES\", \"Owners\": [{\"OwnerId\": null, \"GroupId\": null, \"UserId\": 1924, \"Owner\": null, \"Name\": \"SAVLDS02\", \"Email\": null}], \"OwnerType\": null, \"Notes\": \"\", \"Urls\": []}"
            },
            {
                "path": "SIAVL_DES/SAVLSD01_ORACLE",
                "content": "***************"
            },
            {
                "path": "SIAVL_DES/SIAVL_BT_APIKEY_Metadata",
                "content": "{\"Username\": null, \"Group\": null, \"FileName\": null, \"FileHash\": null, \"Text\": null, \"SecretType\": \"Text\", \"Id\": \"e7ab06e8-a5eb-47b2-ff5a-08dee692d6d1\", \"Title\": \"SIAVL_BT_APIKEY\", \"Description\": \"\", \"OwnerId\": null, \"GroupId\": null, \"FolderId\": \"6ca7876c-f811-4202-98b4-08dee77eb360\", \"CreatedOn\": \"2026-07-21T23:23:13.9233333Z\", \"CreatedBy\": \"Lucas Santos\", \"ModifiedOn\": \"2026-08-11T14:16:42.2785159Z\", \"ModifiedBy\": \"Joao Oliveira\", \"Owner\": null, \"Folder\": \"SIAVL_DES\", \"FolderPath\": \"SIAVL_DES\", \"Owners\": [{\"OwnerId\": null, \"GroupId\": null, \"UserId\": 1924, \"Owner\": null, \"Name\": \"SAVLDS02\", \"Email\": null}], \"OwnerType\": null, \"Notes\": \"\", \"Urls\": []}"
            },
            {
                "path": "SIAVL_DES/SIAVL_BT_APIKEY",
                "content": "***************"
            }
        ],
        "messages": [
            {
                "message": "Creating files with the secrets as content, number of files 6",
                "type": "INFO"
            }
        ],
        "errors": []
    }
}
2026-12-24 20:13:31,385 INFO (7cf4731a-ffd6-11f1-88f9-0a5819020666) Ending Execution...7cf4731a-ffd6-11f1-88f9-0a5819020666
-sh-4.2$
-sh-4.2$ echo "=== 5. erro atual da aplicacao"
=== 5. erro atual da aplicacao
-sh-4.2$ oc logs $POD -n $NS -c $DC | grep -iE 'config data|does not exist|cannot be found|Could not resolve|ORA-' | sort -u
2026-12-24 17:17:50.208  WARN 8 --- [           main] ConfigServletWebServerApplicationContext : Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'siecmGateway': Injection of autowired dependencies failed; nested exception is java.lang.IllegalArgumentException: Could not resolve placeholder 'SIAVL_BT_APIKEY' in value "${SIAVL_BT_APIKEY}"
Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'SIAVL_BT_APIKEY' in value "${SIAVL_BT_APIKEY}"
java.sql.SQLException: ORA-01017: invalid username/password; logon denied
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'siecmGateway': Injection of autowired dependencies failed; nested exception is java.lang.IllegalArgumentException: Could not resolve placeholder 'SIAVL_BT_APIKEY' in value "${SIAVL_BT_APIKEY}"
-sh-4.2$
