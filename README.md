**
-sh-4.2$ oc login --token=sha256~gEfSpv0ARHWXndCMOqY04X3FDlVf3dK-QhJSRSb6yMA --server=https://api.nprd.caixa:6443
Logged into "https://api.nprd.caixa:6443" as "p585600@corp.caixa.gov.br" using the token provided.

You have access to 1024 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "siico-des".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n siavl-des | grep atddigital
siavl-atddigital-backend-des-172-deploy         0/1       Completed   0             10d
siavl-atddigital-backend-des-173-deploy         0/1       Completed   0             7d
siavl-atddigital-backend-des-173-j74t6          1/1       Running     0             7d
siavl-atddigital-backend-des-182-deploy         1/1       Running     0             3m12s
siavl-atddigital-backend-des-182-gh57b          0/1       Error       3 (73s ago)   3m9s
siavl-atddigital-frontend-des-100-deploy        0/1       Completed   0             27d
siavl-atddigital-frontend-des-101-deploy        0/1       Completed   0             7d
siavl-atddigital-frontend-des-101-nplps         2/2       Running     0             7d
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pod siavl-atddigital-backend-des-182-gh57b -n siavl-des -o jsonpath='{.spec.initContainers[*].name}{"\n"}{.spec.containers[*].name}{"\n"}'
secrets-agent-sidecar
siavl-atddigital-backend-des
-sh-4.2$
-sh-4.2$
-sh-4.2$ ^C
-sh-4.2$ oc exec siavl-atddigital-backend-des-182-gh57b -n siavl-des -c <CONTAINER_DA_APP> -- ls -lR /usr/src/app/secrets_files/
-sh: CONTAINER_DA_APP: Arquivo ou diretório não encontrado
-sh-4.2$
