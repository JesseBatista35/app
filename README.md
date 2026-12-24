

Using project "siavl-des".
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -vk -w '\nHTTP %{http_code} total %{time_total}s\n' \
>   -H "Authorization: Bearer $TOKEN" \
>   https://api.des.caixa:8443/informacoes-corporativas-privadas/v2/unidades/5554
* About to connect() to api.des.caixa port 8443 (#0)
*   Trying 10.116.80.221...
* Connected to api.des.caixa (10.116.80.221) port 8443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* skipping SSL peer certificate verification
* NSS: client certificate not found (nickname not specified)
* SSL connection using TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
* Server certificate:
*       subject: CN=api.des.caixa,O=Caixa Economica Federal,C=BR
*       start date: Fev 06 14:45:35 2026 GMT
*       expire date: Fev 06 14:55:35 2031 GMT
*       common name: api.des.caixa
*       issuer: CN=AC Icptestes Sub,O=Caixa Economica Federal,C=BR
> GET /informacoes-corporativas-privadas/v2/unidades/5554 HTTP/1.1
> User-Agent: curl/7.29.0
> Host: api.des.caixa:8443
> Accept: */*
> Authorization: Bearer
>
< HTTP/1.1 400
< Content-Type: application/json;charset=UTF-8
< Content-Length: 51
< Date: Thu, 24 Dec 2026 13:42:35 GMT
< Connection: close
< Server: API Gateway
<
* Closing connection 0
{"erro":"400","mensagem":"API Key não encontrada"}
HTTP 400 total 0,146s
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods,dc,deploy,svc,endpoints,route -n siico-des
NAME                                                       READY     STATUS      RESTARTS       AGE
pod/siico-api-cbo-des-105-deploy                           0/1       Completed   0              57d
pod/siico-api-cbo-des-106-deploy                           0/1       Completed   0              7d12h
pod/siico-api-cbo-des-106-kg7m4                            1/1       Running     0              7d12h
pod/siico-api-entidade-contabil-des-17-deploy              0/1       Completed   0              56d
pod/siico-api-entidade-contabil-des-18-deploy              0/1       Completed   0              7d12h
pod/siico-api-entidade-contabil-des-18-k5lb9               1/1       Running     0              7d12h
pod/siico-api-fonte-recurso-des-17-deploy                  0/1       Completed   0              13d
pod/siico-api-fonte-recurso-des-18-deploy                  0/1       Completed   0              7d12h
pod/siico-api-fonte-recurso-des-18-mvx2p                   1/1       Running     0              7d12h
pod/siico-api-operacao-des-35-deploy                       0/1       Completed   0              30d
pod/siico-api-operacao-des-36-bcl8d                        1/1       Running     0              7d12h
pod/siico-api-operacao-des-36-deploy                       0/1       Completed   0              7d12h
pod/siico-api-produto-des-123-deploy                       0/1       Completed   0              35d
pod/siico-api-produto-des-124-8wc9w                        1/1       Running     0              7d12h
pod/siico-api-produto-des-124-deploy                       0/1       Completed   0              7d12h
pod/siico-api-propriedade-des-28-deploy                    0/1       Completed   0              34d
pod/siico-api-propriedade-des-29-deploy                    0/1       Completed   0              7d12h
pod/siico-api-propriedade-des-29-sz9rn                     1/1       Running     0              7d12h
pod/siico-api-segmento-atendimento-des-14-deploy           0/1       Completed   0              29d
pod/siico-api-segmento-atendimento-des-15-deploy           0/1       Completed   0              7d12h
pod/siico-api-segmento-atendimento-des-15-jbp9m            1/1       Running     0              7d12h
pod/siico-api-segmento-operacional-des-22-deploy           0/1       Completed   0              57d
pod/siico-api-segmento-operacional-des-23-deploy           0/1       Completed   0              7d12h
pod/siico-api-segmento-operacional-des-23-pd7kt            1/1       Running     0              7d12h
pod/siico-api-tipo-canal-des-20-deploy                     0/1       Completed   0              29d
pod/siico-api-tipo-canal-des-21-deploy                     0/1       Completed   0              7d12h
pod/siico-api-tipo-canal-des-21-jpgjd                      1/1       Running     0              7d12h
pod/siico-api-tipo-publico-alvo-des-25-deploy              0/1       Completed   0              34d
pod/siico-api-tipo-publico-alvo-des-26-deploy              0/1       Completed   0              7d12h
pod/siico-api-tipo-publico-alvo-des-26-ngtgn               1/1       Running     0              7d12h
pod/siico-api-tipo-situacao-des-6-deploy                   0/1       Completed   0              7d12h
pod/siico-api-tipo-situacao-des-6-q6mc4                    1/1       Running     0              7d12h
pod/siico-api-unidade-des-21-deploy                        0/1       Completed   0              41h
pod/siico-api-unidade-des-22-c2gs7                         1/1       Running     0              20h
pod/siico-api-unidade-des-22-deploy                        0/1       Completed   0              20h
pod/siico-backend-des-152-deploy                           0/1       Completed   0              209d
pod/siico-backend-des-153-9psdc                            1/1       Running     24 (40h ago)   208d
pod/siico-backend-des-153-deploy                           0/1       Completed   0              208d
pod/siico-bff-cbo-des-47-deploy                            0/1       Completed   0              68d
pod/siico-bff-cbo-des-48-deploy                            0/1       Completed   0              7d12h
pod/siico-bff-cbo-des-48-zw267                             1/1       Running     0              7d12h
pod/siico-bff-entidade-contabil-des-13-deploy              0/1       Completed   0              56d
pod/siico-bff-entidade-contabil-des-14-deploy              0/1       Completed   0              7d12h
pod/siico-bff-entidade-contabil-des-14-hh5wj               1/1       Running     0              7d12h
pod/siico-bff-fonte-recurso-des-15-deploy                  0/1       Completed   0              30d
pod/siico-bff-fonte-recurso-des-16-deploy                  0/1       Completed   0              7d12h
pod/siico-bff-fonte-recurso-des-16-xc7m9                   1/1       Running     0              7d12h
pod/siico-bff-operacao-des-39-deploy                       0/1       Completed   0              29d
pod/siico-bff-operacao-des-40-deploy                       0/1       Completed   0              7d12h
pod/siico-bff-operacao-des-40-kt4mq                        1/1       Running     0              7d12h
pod/siico-bff-produto-des-166-deploy                       0/1       Completed   0              34d
pod/siico-bff-produto-des-167-deploy                       0/1       Completed   0              7d12h
pod/siico-bff-produto-des-167-mkxmk                        1/1       Running     0              7d12h
pod/siico-bff-propriedade-des-36-deploy                    0/1       Completed   0              34d
pod/siico-bff-propriedade-des-37-cpg77                     1/1       Running     0              7d12h
pod/siico-bff-propriedade-des-37-deploy                    0/1       Completed   0              7d12h
pod/siico-bff-segmento-atendimento-des-12-deploy           0/1       Completed   0              29d
pod/siico-bff-segmento-atendimento-des-13-2s68j            1/1       Running     0              7d12h
pod/siico-bff-segmento-atendimento-des-13-deploy           0/1       Completed   0              7d12h
pod/siico-bff-segmento-operacional-des-21-deploy           0/1       Completed   0              63d
pod/siico-bff-segmento-operacional-des-22-6p99h            1/1       Running     0              7d12h
pod/siico-bff-segmento-operacional-des-22-deploy           0/1       Completed   0              7d12h
pod/siico-bff-solicitacao-des-10-deploy                    0/1       Completed   0              13d
pod/siico-bff-solicitacao-des-11-deploy                    0/1       Completed   0              7d12h
pod/siico-bff-solicitacao-des-11-qd5zx                     1/1       Running     0              7d12h
pod/siico-bff-tipo-canal-des-18-deploy                     0/1       Completed   0              29d
pod/siico-bff-tipo-canal-des-19-bt2zb                      1/1       Running     0              7d12h
pod/siico-bff-tipo-canal-des-19-deploy                     0/1       Completed   0              7d12h
pod/siico-bff-tipo-publico-alvo-des-32-deploy              0/1       Completed   0              34d
pod/siico-bff-tipo-publico-alvo-des-33-deploy              0/1       Completed   0              7d12h
pod/siico-bff-tipo-publico-alvo-des-33-jnzcw               1/1       Running     0              7d12h
pod/siico-bff-tipo-situacao-des-13-deploy                  0/1       Completed   0              20d
pod/siico-bff-tipo-situacao-des-14-deploy                  0/1       Completed   0              7d12h
pod/siico-bff-tipo-situacao-des-14-l6qxt                   1/1       Running     0              7d12h
pod/siico-bff-unidade-des-108-deploy                       0/1       Completed   0              17h
pod/siico-bff-unidade-des-109-deploy                       0/1       Completed   0              16h
pod/siico-bff-unidade-des-109-jwd2b                        1/1       Running     0              16h
pod/siico-frontend-des-117-deploy                          0/1       Completed   0              208d
pod/siico-frontend-des-118-deploy                          0/1       Completed   0              22d
pod/siico-frontend-des-118-hr2jt                           2/2       Running     0              22d
pod/siico-infocorp-privadas-basicas-des-16-deploy          0/1       Completed   0              7d12h
pod/siico-infocorp-privadas-basicas-des-16-vjw8p           1/1       Running     0              7d12h
pod/siico-infocorp-privadas-empregados-des-16-deploy       0/1       Completed   0              93d
pod/siico-infocorp-privadas-empregados-des-17-deploy       0/1       Completed   0              7d12h
pod/siico-infocorp-privadas-empregados-des-17-ghcbr        1/1       Running     0              7d12h
pod/siico-infocorp-privadas-produtos-des-13-deploy         0/1       Completed   0              239d
pod/siico-infocorp-privadas-produtos-des-14-deploy         0/1       Completed   0              7d12h
pod/siico-infocorp-privadas-produtos-des-14-mrljj          1/1       Running     0              7d12h
pod/siico-infocorp-privadas-unidades-des-12-deploy         0/1       Completed   0              292d
pod/siico-infocorp-privadas-unidades-des-13-deploy         0/1       Completed   0              239d
pod/siico-infocorp-privadas-unidades-des-13-htb26          1/1       Running     0              239d
pod/siico-infocorp-privadas-unidades-des-14-deploy         0/1       Error       0              7d12h
pod/siico-infocorp-publicas-basicas-des-263-deploy         0/1       Completed   0              280d
pod/siico-infocorp-publicas-basicas-des-264-975rq          1/1       Running     0              279d
pod/siico-infocorp-publicas-basicas-des-264-deploy         0/1       Completed   0              279d
pod/siico-infocorp-publicas-correspondentes-des-7-deploy   0/1       Completed   0              279d
pod/siico-infocorp-publicas-correspondentes-des-8-deploy   0/1       Completed   0              7d12h
pod/siico-infocorp-publicas-correspondentes-des-8-rjksh    1/1       Running     0              7d12h
pod/siico-infocorp-publicas-feriados-des-13-deploy         0/1       Completed   0              7d12h
pod/siico-infocorp-publicas-feriados-des-14-deploy         0/1       Completed   0              22h
pod/siico-infocorp-publicas-feriados-des-14-rtgmg          1/1       Running     0              22h
pod/siico-infocorp-publicas-localidades-des-13-deploy      0/1       Completed   0              279d
pod/siico-infocorp-publicas-localidades-des-14-deploy      0/1       Completed   0              7d12h
pod/siico-infocorp-publicas-localidades-des-14-hdmhp       1/1       Running     0              7d12h
pod/siico-infocorp-publicas-unidades-des-19-deploy         0/1       Completed   0              279d
pod/siico-infocorp-publicas-unidades-des-20-deploy         0/1       Completed   0              7d12h
pod/siico-infocorp-publicas-unidades-des-20-vswfx          1/1       Running     0              7d12h
pod/siico-infopublicas-unidades-des-27-deploy              0/1       Completed   0              140d
pod/siico-infopublicas-unidades-des-28-deploy              0/1       Completed   0              140d
pod/siico-infopublicas-unidades-des-28-n55rc               1/1       Running     0              140d
pod/siico-mfe-cbo-des-22-deploy                            0/1       Completed   0              132d
pod/siico-mfe-cbo-des-23-6788f                             2/2       Running     0              7d12h
pod/siico-mfe-cbo-des-23-deploy                            0/1       Completed   0              7d12h
pod/siico-mfe-entidade-contabil-des-4-deploy               0/1       Completed   0              37d
pod/siico-mfe-entidade-contabil-des-5-deploy               0/1       Completed   0              7d11h
pod/siico-mfe-entidade-contabil-des-5-ktz9k                2/2       Running     0              7d11h
pod/siico-mfe-fonte-recurso-des-2-deploy                   0/1       Completed   0              28d
pod/siico-mfe-fonte-recurso-des-3-deploy                   0/1       Completed   0              7d11h
pod/siico-mfe-fonte-recurso-des-3-x7zpm                    2/2       Running     0              7d11h
pod/siico-mfe-operacao-des-4-deploy                        0/1       Completed   0              57d
pod/siico-mfe-operacao-des-5-c928x                         2/2       Running     0              7d11h
pod/siico-mfe-operacao-des-5-deploy                        0/1       Completed   0              7d11h
pod/siico-mfe-produto-des-38-deploy                        0/1       Completed   0              27d
pod/siico-mfe-produto-des-39-deploy                        0/1       Completed   0              7d11h
pod/siico-mfe-produto-des-39-xbz95                         2/2       Running     0              7d11h
pod/siico-mfe-propriedade-des-29-deploy                    0/1       Completed   0              7d11h
pod/siico-mfe-propriedade-des-29-zps7h                     2/2       Running     0              7d11h
pod/siico-mfe-segmento-atendimento-des-3-deploy            0/1       Completed   0              34d
pod/siico-mfe-segmento-atendimento-des-4-4f4sg             2/2       Running     0              7d11h
pod/siico-mfe-segmento-atendimento-des-4-deploy            0/1       Completed   0              7d11h
pod/siico-mfe-tipo-canal-des-12-deploy                     0/1       Completed   0              29d
pod/siico-mfe-tipo-canal-des-13-777lz                      2/2       Running     0              7d11h
pod/siico-mfe-tipo-canal-des-13-deploy                     0/1       Completed   0              7d11h
pod/siico-mfe-tipo-publico-alvo-des-5-deploy               0/1       Completed   0              30d
pod/siico-mfe-tipo-publico-alvo-des-6-deploy               0/1       Completed   0              7d11h
pod/siico-mfe-tipo-publico-alvo-des-6-pqdzd                2/2       Running     0              7d11h
pod/siico-mfe-tipo-situacao-des-2-deploy                   0/1       Completed   0              19d
pod/siico-mfe-tipo-situacao-des-3-46pvw                    2/2       Running     0              7d11h
pod/siico-mfe-tipo-situacao-des-3-deploy                   0/1       Completed   0              7d11h
pod/siico-mfe-unidade-des-18-deploy                        0/1       Completed   0              7d11h
pod/siico-mfe-unidade-des-19-deploy                        0/1       Completed   0              6d20h
pod/siico-mfe-unidade-des-19-xftv8                         2/2       Running     0              6d20h
pod/siico-shell-backend-des-33-deploy                      0/1       Completed   0              238d
pod/siico-shell-backend-des-34-6xl8c                       1/1       Running     0              7d11h
pod/siico-shell-backend-des-34-deploy                      0/1       Completed   0              7d11h
pod/siico-shell-frontend-des-81-deploy                     0/1       Completed   0              47d
pod/siico-shell-frontend-des-82-9dg8z                      2/2       Running     0              16d
pod/siico-shell-frontend-des-82-deploy                     0/1       Completed   0              16d

NAME                                                                             REVISION   DESIRED   CURRENT   TRIGGERED BY
deploymentconfig.apps.openshift.io/siico-api-cbo-des                             106        1         1
deploymentconfig.apps.openshift.io/siico-api-entidade-contabil-des               18         1         1
deploymentconfig.apps.openshift.io/siico-api-fonte-recurso-des                   18         1         1
deploymentconfig.apps.openshift.io/siico-api-operacao-des                        36         1         1
deploymentconfig.apps.openshift.io/siico-api-produto-des                         124        1         1
deploymentconfig.apps.openshift.io/siico-api-propriedade-des                     29         1         1
deploymentconfig.apps.openshift.io/siico-api-segmento-atendimento-des            15         1         1
deploymentconfig.apps.openshift.io/siico-api-segmento-operacional-des            23         1         1
deploymentconfig.apps.openshift.io/siico-api-tipo-canal-des                      21         1         1
deploymentconfig.apps.openshift.io/siico-api-tipo-publico-alvo-des               26         1         1
deploymentconfig.apps.openshift.io/siico-api-tipo-situacao-des                   6          1         1
deploymentconfig.apps.openshift.io/siico-api-unidade-des                         22         1         1
deploymentconfig.apps.openshift.io/siico-backend-des                             153        1         1
deploymentconfig.apps.openshift.io/siico-bff-cbo-des                             48         1         1
deploymentconfig.apps.openshift.io/siico-bff-entidade-contabil-des               14         1         1
deploymentconfig.apps.openshift.io/siico-bff-fonte-recurso-des                   16         1         1
deploymentconfig.apps.openshift.io/siico-bff-operacao-des                        40         1         1
deploymentconfig.apps.openshift.io/siico-bff-produto-des                         167        1         1
deploymentconfig.apps.openshift.io/siico-bff-propriedade-des                     37         1         1
deploymentconfig.apps.openshift.io/siico-bff-segmento-atendimento-des            13         1         1
deploymentconfig.apps.openshift.io/siico-bff-segmento-operacional-des            22         1         1
deploymentconfig.apps.openshift.io/siico-bff-solicitacao-des                     11         1         1
deploymentconfig.apps.openshift.io/siico-bff-tipo-canal-des                      19         1         1
deploymentconfig.apps.openshift.io/siico-bff-tipo-publico-alvo-des               33         1         1
deploymentconfig.apps.openshift.io/siico-bff-tipo-situacao-des                   14         1         1
deploymentconfig.apps.openshift.io/siico-bff-unidade-des                         109        1         1
deploymentconfig.apps.openshift.io/siico-frontend-des                            118        1         1
deploymentconfig.apps.openshift.io/siico-infocorp-privadas-basicas-des           16         1         1
deploymentconfig.apps.openshift.io/siico-infocorp-privadas-empregados-des        17         1         1
deploymentconfig.apps.openshift.io/siico-infocorp-privadas-produtos-des          14         1         1
deploymentconfig.apps.openshift.io/siico-infocorp-privadas-unidades-des          14         1         0
deploymentconfig.apps.openshift.io/siico-infocorp-publicas-basicas-des           264        1         1
deploymentconfig.apps.openshift.io/siico-infocorp-publicas-correspondentes-des   8          1         1
deploymentconfig.apps.openshift.io/siico-infocorp-publicas-feriados-des          14         1         1
deploymentconfig.apps.openshift.io/siico-infocorp-publicas-localidades-des       14         1         1
deploymentconfig.apps.openshift.io/siico-infocorp-publicas-unidades-des          20         1         1
deploymentconfig.apps.openshift.io/siico-infopublicas-unidades-des               28         1         1
deploymentconfig.apps.openshift.io/siico-mfe-cbo-des                             23         1         1
deploymentconfig.apps.openshift.io/siico-mfe-entidade-contabil-des               5          1         1
deploymentconfig.apps.openshift.io/siico-mfe-fonte-recurso-des                   3          1         1
deploymentconfig.apps.openshift.io/siico-mfe-operacao-des                        5          1         1
deploymentconfig.apps.openshift.io/siico-mfe-produto-des                         39         1         1
deploymentconfig.apps.openshift.io/siico-mfe-propriedade-des                     29         1         1
deploymentconfig.apps.openshift.io/siico-mfe-segmento-atendimento-des            4          1         1
deploymentconfig.apps.openshift.io/siico-mfe-tipo-canal-des                      13         1         1
deploymentconfig.apps.openshift.io/siico-mfe-tipo-publico-alvo-des               6          1         1
deploymentconfig.apps.openshift.io/siico-mfe-tipo-situacao-des                   3          1         1
deploymentconfig.apps.openshift.io/siico-mfe-unidade-des                         19         1         1
deploymentconfig.apps.openshift.io/siico-shell-backend-des                       34         1         1
deploymentconfig.apps.openshift.io/siico-shell-frontend-des                      82         1         1

NAME                                                          TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)             AGE
service/siico-api-cbo-des                                     ClusterIP   25.128.232.5     <none>        8080/TCP            327d
service/siico-api-cbo-des-metrics                             ClusterIP   25.128.38.171    <none>        8778/TCP            327d
service/siico-api-entidade-contabil-des                       ClusterIP   25.128.245.85    <none>        8080/TCP            71d
service/siico-api-entidade-contabil-des-metrics               ClusterIP   25.128.123.52    <none>        8778/TCP            71d
service/siico-api-fonte-recurso-des                           ClusterIP   25.128.106.31    <none>        8080/TCP            69d
service/siico-api-fonte-recurso-des-metrics                   ClusterIP   25.128.12.115    <none>        8778/TCP            69d
service/siico-api-operacao-des                                ClusterIP   25.128.218.52    <none>        8080/TCP            110d
service/siico-api-operacao-des-metrics                        ClusterIP   25.128.187.51    <none>        8778/TCP            110d
service/siico-api-produto-des                                 ClusterIP   25.128.104.248   <none>        8080/TCP            321d
service/siico-api-produto-des-metrics                         ClusterIP   25.128.202.139   <none>        8778/TCP            321d
service/siico-api-propriedade-des                             ClusterIP   25.128.92.101    <none>        8080/TCP            118d
service/siico-api-propriedade-des-metrics                     ClusterIP   25.128.170.11    <none>        8778/TCP            118d
service/siico-api-segmento-atendimento-des                    ClusterIP   25.128.87.113    <none>        8080/TCP            65d
service/siico-api-segmento-atendimento-des-metrics            ClusterIP   25.128.45.58     <none>        8778/TCP            65d
service/siico-api-segmento-operacional-des                    ClusterIP   25.128.249.90    <none>        8080/TCP            110d
service/siico-api-segmento-operacional-des-metrics            ClusterIP   25.128.229.208   <none>        8778/TCP            110d
service/siico-api-tipo-canal-des                              ClusterIP   25.128.244.34    <none>        8080/TCP            92d
service/siico-api-tipo-canal-des-metrics                      ClusterIP   25.128.131.165   <none>        8778/TCP            92d
service/siico-api-tipo-publico-alvo-des                       ClusterIP   25.128.19.163    <none>        8080/TCP            92d
service/siico-api-tipo-publico-alvo-des-metrics               ClusterIP   25.128.166.191   <none>        8778/TCP            92d
service/siico-api-tipo-situacao-des                           ClusterIP   25.128.65.229    <none>        8080/TCP            55d
service/siico-api-tipo-situacao-des-metrics                   ClusterIP   25.128.61.22     <none>        8778/TCP            55d
service/siico-api-unidade-des                                 ClusterIP   25.128.241.108   <none>        8080/TCP            48d
service/siico-api-unidade-des-metrics                         ClusterIP   25.128.245.45    <none>        8080/TCP            48d
service/siico-backend-des                                     ClusterIP   25.128.214.41    <none>        8080/TCP            3y118d
service/siico-backend-des-metrics                             ClusterIP   25.128.152.5     <none>        8080/TCP            3y118d
service/siico-bff-cbo-des                                     ClusterIP   25.128.209.143   <none>        8080/TCP            321d
service/siico-bff-cbo-des-metrics                             ClusterIP   25.128.183.56    <none>        8778/TCP            321d
service/siico-bff-entidade-contabil-des                       ClusterIP   25.128.9.79      <none>        8080/TCP            77d
service/siico-bff-entidade-contabil-des-metrics               ClusterIP   25.128.225.57    <none>        8778/TCP            77d
service/siico-bff-fonte-recurso-des                           ClusterIP   25.128.58.212    <none>        8080/TCP            71d
service/siico-bff-fonte-recurso-des-metrics                   ClusterIP   25.128.76.248    <none>        8778/TCP            71d
service/siico-bff-operacao-des                                ClusterIP   25.128.126.209   <none>        8080/TCP            106d
service/siico-bff-operacao-des-metrics                        ClusterIP   25.128.83.244    <none>        8778/TCP            106d
service/siico-bff-produto-des                                 ClusterIP   25.128.248.255   <none>        8080/TCP            321d
service/siico-bff-produto-des-metrics                         ClusterIP   25.128.132.33    <none>        8778/TCP            321d
service/siico-bff-propriedade-des                             ClusterIP   25.128.156.137   <none>        8080/TCP            118d
service/siico-bff-propriedade-des-metrics                     ClusterIP   25.128.147.181   <none>        8778/TCP            118d
service/siico-bff-segmento-atendimento-des                    ClusterIP   25.128.240.128   <none>        8080/TCP            71d
service/siico-bff-segmento-atendimento-des-metrics            ClusterIP   25.128.81.191    <none>        8778/TCP            71d
service/siico-bff-segmento-operacional-des                    ClusterIP   25.128.93.95     <none>        8080/TCP            110d
service/siico-bff-segmento-operacional-des-metrics            ClusterIP   25.128.97.189    <none>        8778/TCP            110d
service/siico-bff-solicitacao-des                             ClusterIP   25.128.72.202    <none>        8080/TCP            104d
service/siico-bff-solicitacao-des-metrics                     ClusterIP   25.128.85.218    <none>        8778/TCP            104d
service/siico-bff-tipo-canal-des                              ClusterIP   25.128.16.231    <none>        8080/TCP            99d
service/siico-bff-tipo-canal-des-metrics                      ClusterIP   25.128.148.215   <none>        8778/TCP            99d
service/siico-bff-tipo-publico-alvo-des                       ClusterIP   25.128.2.95      <none>        8080/TCP            99d
service/siico-bff-tipo-publico-alvo-des-metrics               ClusterIP   25.128.210.207   <none>        8778/TCP            99d
service/siico-bff-tipo-situacao-des                           ClusterIP   25.128.35.238    <none>        8080/TCP            75d
service/siico-bff-tipo-situacao-des-metrics                   ClusterIP   25.128.194.186   <none>        8778/TCP            75d
service/siico-bff-unidade-des                                 ClusterIP   25.128.73.105    <none>        8080/TCP            182d
service/siico-bff-unidade-des-metrics                         ClusterIP   25.128.147.90    <none>        8080/TCP            182d
service/siico-frontend-des                                    ClusterIP   25.128.29.37     <none>        8080/TCP,9113/TCP   3y36d
service/siico-infocorp-privadas-basicas-des                   ClusterIP   25.128.34.63     <none>        8080/TCP            369d
service/siico-infocorp-privadas-basicas-des-metrics           ClusterIP   25.128.102.123   <none>        8778/TCP            369d
service/siico-infocorp-privadas-empregados-des                ClusterIP   25.128.132.119   <none>        8080/TCP            377d
service/siico-infocorp-privadas-empregados-des-metrics        ClusterIP   25.128.166.175   <none>        8778/TCP            377d
service/siico-infocorp-privadas-produtos-des                  ClusterIP   25.128.6.2       <none>        8080/TCP            384d
service/siico-infocorp-privadas-produtos-des-metrics          ClusterIP   25.128.139.228   <none>        8778/TCP            384d
service/siico-infocorp-privadas-unidades-des                  ClusterIP   25.128.108.156   <none>        8080/TCP            345d
service/siico-infocorp-privadas-unidades-des-metrics          ClusterIP   25.128.146.244   <none>        8778/TCP            345d
service/siico-infocorp-publicas-basicas-des                   ClusterIP   25.128.253.147   <none>        8080/TCP            448d
service/siico-infocorp-publicas-basicas-des-metrics           ClusterIP   25.128.78.144    <none>        8778/TCP            448d
service/siico-infocorp-publicas-correspondentes-des           ClusterIP   25.128.164.8     <none>        8080/TCP            391d
service/siico-infocorp-publicas-correspondentes-des-metrics   ClusterIP   25.128.32.181    <none>        8778/TCP            391d
service/siico-infocorp-publicas-feriados-des                  ClusterIP   25.128.151.68    <none>        8080/TCP            391d
service/siico-infocorp-publicas-feriados-des-metrics          ClusterIP   25.128.147.242   <none>        8778/TCP            391d
service/siico-infocorp-publicas-localidades-des               ClusterIP   25.128.128.244   <none>        8080/TCP            391d
service/siico-infocorp-publicas-localidades-des-metrics       ClusterIP   25.128.57.67     <none>        8778/TCP            391d
service/siico-infocorp-publicas-unidades-des                  ClusterIP   25.128.227.192   <none>        8080/TCP            385d
service/siico-infocorp-publicas-unidades-des-metrics          ClusterIP   25.128.67.209    <none>        8778/TCP            385d
service/siico-infopublicas-unidades-des                       ClusterIP   25.128.25.229    <none>        8080/TCP            545d
service/siico-infopublicas-unidades-des-metrics               ClusterIP   25.128.24.39     <none>        8080/TCP            545d
service/siico-mfe-cbo-des                                     ClusterIP   25.128.73.114    <none>        8080/TCP,9113/TCP   285d
service/siico-mfe-entidade-contabil-des                       ClusterIP   25.128.30.1      <none>        8080/TCP,9113/TCP   58d
service/siico-mfe-fonte-recurso-des                           ClusterIP   25.128.114.116   <none>        8080/TCP,9113/TCP   47d
service/siico-mfe-operacao-des                                ClusterIP   25.128.199.107   <none>        8080/TCP,9113/TCP   93d
service/siico-mfe-produto-des                                 ClusterIP   25.128.194.214   <none>        8080/TCP,9113/TCP   288d
service/siico-mfe-propriedade-des                             ClusterIP   25.128.226.144   <none>        8080/TCP,9113/TCP   159d
service/siico-mfe-segmento-atendimento-des                    ClusterIP   25.128.204.197   <none>        8080/TCP,9113/TCP   62d
service/siico-mfe-tipo-canal-des                              ClusterIP   25.128.8.123     <none>        8080/TCP,9113/TCP   98d
service/siico-mfe-tipo-publico-alvo-des                       ClusterIP   25.128.124.175   <none>        8080/TCP,9113/TCP   97d
service/siico-mfe-tipo-situacao-des                           ClusterIP   25.128.28.231    <none>        8080/TCP,9113/TCP   56d
service/siico-mfe-unidade-des                                 ClusterIP   25.128.147.93    <none>        8080/TCP,9113/TCP   139d
service/siico-shell-backend-des                               ClusterIP   25.128.152.137   <none>        8080/TCP            320d
service/siico-shell-backend-des-metrics                       ClusterIP   25.128.211.40    <none>        8778/TCP            320d
service/siico-shell-frontend-des                              ClusterIP   25.128.178.249   <none>        8080/TCP,9113/TCP   300d

NAME                                                            ENDPOINTS                           AGE
endpoints/siico-api-cbo-des                                     25.1.16.52:8080                     327d
endpoints/siico-api-cbo-des-metrics                             25.1.16.52:8778                     327d
endpoints/siico-api-entidade-contabil-des                       25.0.18.218:8080                    71d
endpoints/siico-api-entidade-contabil-des-metrics               25.0.18.218:8778                    71d
endpoints/siico-api-fonte-recurso-des                           25.2.28.104:8080                    69d
endpoints/siico-api-fonte-recurso-des-metrics                   25.2.28.104:8778                    69d
endpoints/siico-api-operacao-des                                25.3.18.99:8080                     110d
endpoints/siico-api-operacao-des-metrics                        25.3.18.99:8778                     110d
endpoints/siico-api-produto-des                                 25.0.16.198:8080                    321d
endpoints/siico-api-produto-des-metrics                         25.0.16.198:8778                    321d
endpoints/siico-api-propriedade-des                             25.1.16.53:8080                     118d
endpoints/siico-api-propriedade-des-metrics                     25.1.16.53:8778                     118d
endpoints/siico-api-segmento-atendimento-des                    25.1.27.246:8080                    65d
endpoints/siico-api-segmento-atendimento-des-metrics            25.1.27.246:8778                    65d
endpoints/siico-api-segmento-operacional-des                    25.3.31.249:8080                    110d
endpoints/siico-api-segmento-operacional-des-metrics            25.3.31.249:8778                    110d
endpoints/siico-api-tipo-canal-des                              25.3.43.220:8080                    92d
endpoints/siico-api-tipo-canal-des-metrics                      25.3.43.220:8778                    92d
endpoints/siico-api-tipo-publico-alvo-des                       25.0.16.199:8080                    92d
endpoints/siico-api-tipo-publico-alvo-des-metrics               25.0.16.199:8778                    92d
endpoints/siico-api-tipo-situacao-des                           25.0.18.221:8080                    55d
endpoints/siico-api-tipo-situacao-des-metrics                   25.0.18.221:8778                    55d
endpoints/siico-api-unidade-des                                 25.1.37.76:8080                     48d
endpoints/siico-api-unidade-des-metrics                         25.1.37.76:8080                     48d
endpoints/siico-backend-des                                     25.2.16.155:8080                    3y118d
endpoints/siico-backend-des-metrics                             25.2.16.155:8080                    3y118d
endpoints/siico-bff-cbo-des                                     25.3.44.71:8080                     321d
endpoints/siico-bff-cbo-des-metrics                             25.3.44.71:8778                     321d
endpoints/siico-bff-entidade-contabil-des                       25.0.16.201:8080                    77d
endpoints/siico-bff-entidade-contabil-des-metrics               25.0.16.201:8778                    77d
endpoints/siico-bff-fonte-recurso-des                           25.1.37.48:8080                     71d
endpoints/siico-bff-fonte-recurso-des-metrics                   25.1.37.48:8778                     71d
endpoints/siico-bff-operacao-des                                25.1.37.49:8080                     106d
endpoints/siico-bff-operacao-des-metrics                        25.1.37.49:8778                     106d
endpoints/siico-bff-produto-des                                 25.1.37.50:8080                     321d
endpoints/siico-bff-produto-des-metrics                         25.1.37.50:8778                     321d
endpoints/siico-bff-propriedade-des                             25.1.37.51:8080                     118d
endpoints/siico-bff-propriedade-des-metrics                     25.1.37.51:8778                     118d
endpoints/siico-bff-segmento-atendimento-des                    25.0.16.203:8080                    71d
endpoints/siico-bff-segmento-atendimento-des-metrics            25.0.16.203:8778                    71d
endpoints/siico-bff-segmento-operacional-des                    25.3.18.102:8080                    110d
endpoints/siico-bff-segmento-operacional-des-metrics            25.3.18.102:8778                    110d
endpoints/siico-bff-solicitacao-des                             25.3.13.1:8080                      104d
endpoints/siico-bff-solicitacao-des-metrics                     25.3.13.1:8778                      104d
endpoints/siico-bff-tipo-canal-des                              25.3.44.73:8080                     99d
endpoints/siico-bff-tipo-canal-des-metrics                      25.3.44.73:8778                     99d
endpoints/siico-bff-tipo-publico-alvo-des                       25.2.28.107:8080                    99d
endpoints/siico-bff-tipo-publico-alvo-des-metrics               25.2.28.107:8778                    99d
endpoints/siico-bff-tipo-situacao-des                           25.0.16.204:8080                    75d
endpoints/siico-bff-tipo-situacao-des-metrics                   25.0.16.204:8778                    75d
endpoints/siico-bff-unidade-des                                 25.1.40.177:8080                    182d
endpoints/siico-bff-unidade-des-metrics                         25.1.40.177:8080                    182d
endpoints/siico-frontend-des                                    25.1.27.119:8080,25.1.27.119:9113   3y36d
endpoints/siico-infocorp-privadas-basicas-des                   25.2.7.125:8080                     369d
endpoints/siico-infocorp-privadas-basicas-des-metrics           25.2.7.125:8778                     369d
endpoints/siico-infocorp-privadas-empregados-des                25.1.27.248:8080                    377d
endpoints/siico-infocorp-privadas-empregados-des-metrics        25.1.27.248:8778                    377d
endpoints/siico-infocorp-privadas-produtos-des                  25.0.12.187:8080                    384d
endpoints/siico-infocorp-privadas-produtos-des-metrics          25.0.12.187:8778                    384d
endpoints/siico-infocorp-privadas-unidades-des                  25.0.34.91:8080                     345d
endpoints/siico-infocorp-privadas-unidades-des-metrics          25.0.34.91:8778                     345d
endpoints/siico-infocorp-publicas-basicas-des                   25.2.40.200:8080                    448d
endpoints/siico-infocorp-publicas-basicas-des-metrics           25.2.40.200:8778                    448d
endpoints/siico-infocorp-publicas-correspondentes-des           25.1.37.53:8080                     391d
endpoints/siico-infocorp-publicas-correspondentes-des-metrics   25.1.37.53:8778                     391d
endpoints/siico-infocorp-publicas-feriados-des                  25.3.17.102:8080                    391d
endpoints/siico-infocorp-publicas-feriados-des-metrics          25.3.17.102:8778                    391d
endpoints/siico-infocorp-publicas-localidades-des               25.1.37.55:8080                     391d
endpoints/siico-infocorp-publicas-localidades-des-metrics       25.1.37.55:8778                     391d
endpoints/siico-infocorp-publicas-unidades-des                  25.3.17.221:8080                    385d
endpoints/siico-infocorp-publicas-unidades-des-metrics          25.3.17.221:8778                    385d
endpoints/siico-infopublicas-unidades-des                       25.1.21.18:8080                     545d
endpoints/siico-infopublicas-unidades-des-metrics               25.1.21.18:8080                     545d
endpoints/siico-mfe-cbo-des                                     25.0.8.188:8080,25.0.8.188:9113     285d
endpoints/siico-mfe-entidade-contabil-des                       25.3.17.222:8080,25.3.17.222:9113   58d
endpoints/siico-mfe-fonte-recurso-des                           25.1.27.249:8080,25.1.27.249:9113   47d
endpoints/siico-mfe-operacao-des                                25.3.20.223:8080,25.3.20.223:9113   93d
endpoints/siico-mfe-produto-des                                 25.2.25.145:8080,25.2.25.145:9113   288d
endpoints/siico-mfe-propriedade-des                             25.2.25.147:8080,25.2.25.147:9113   159d
endpoints/siico-mfe-segmento-atendimento-des                    25.3.43.235:8080,25.3.43.235:9113   62d
endpoints/siico-mfe-tipo-canal-des                              25.2.25.149:8080,25.2.25.149:9113   98d
endpoints/siico-mfe-tipo-publico-alvo-des                       25.2.23.174:8080,25.2.23.174:9113   97d
endpoints/siico-mfe-tipo-situacao-des                           25.1.27.252:8080,25.1.27.252:9113   56d
endpoints/siico-mfe-unidade-des                                 25.1.32.174:8080,25.1.32.174:9113   139d
endpoints/siico-shell-backend-des                               25.1.37.66:8080                     320d
endpoints/siico-shell-backend-des-metrics                       25.1.37.66:8778                     320d
endpoints/siico-shell-frontend-des                              25.1.37.239:8080,25.1.37.239:9113   300d

NAME                                                                   HOST/PORT                                                     PATH      SERVICES                                      PORT      TERMINATION     WILDCARD
route.route.openshift.io/siico-api-cbo-des                             siico-api-cbo-des.apps.nprd.caixa                                       siico-api-cbo-des                             web       edge/Redirect   None
route.route.openshift.io/siico-api-entidade-contabil-des               siico-api-entidade-contabil-des.apps.nprd.caixa                         siico-api-entidade-contabil-des               web       edge/Redirect   None
route.route.openshift.io/siico-api-fonte-recurso-des                   siico-api-fonte-recurso-des.apps.nprd.caixa                             siico-api-fonte-recurso-des                   web       edge/Redirect   None
route.route.openshift.io/siico-api-operacao-des                        siico-api-operacao-des.apps.nprd.caixa                                  siico-api-operacao-des                        web       edge/Redirect   None
route.route.openshift.io/siico-api-produto-des                         siico-api-produto-des.apps.nprd.caixa                                   siico-api-produto-des                         web       edge/Redirect   None
route.route.openshift.io/siico-api-propriedade-des                     siico-api-propriedade-des.apps.nprd.caixa                               siico-api-propriedade-des                     web       edge/Redirect   None
route.route.openshift.io/siico-api-segmento-atendimento-des            siico-api-segmento-atendimento-des.apps.nprd.caixa                      siico-api-segmento-atendimento-des            web       edge/Redirect   None
route.route.openshift.io/siico-api-segmento-operacional-des            siico-api-segmento-operacional-des.apps.nprd.caixa                      siico-api-segmento-operacional-des            web       edge/Redirect   None
route.route.openshift.io/siico-api-tipo-canal-des                      siico-api-tipo-canal-des.apps.nprd.caixa                                siico-api-tipo-canal-des                      web       edge/Redirect   None
route.route.openshift.io/siico-api-tipo-publico-alvo-des               siico-api-tipo-publico-alvo-des.apps.nprd.caixa                         siico-api-tipo-publico-alvo-des               web       edge/Redirect   None
route.route.openshift.io/siico-api-tipo-situacao-des                   siico-api-tipo-situacao-des.apps.nprd.caixa                             siico-api-tipo-situacao-des                   web       edge/Redirect   None
route.route.openshift.io/siico-api-unidade-des                         siico-api-unidade-des.apps.nprd.caixa                                   siico-api-unidade-des                         web       edge/Redirect   None
route.route.openshift.io/siico-backend-des                             siico-backend-des.apps.nprd.caixa                                       siico-backend-des                             web       edge/Redirect   None
route.route.openshift.io/siico-bff-cbo-des                             siico-bff-cbo-des.apps.nprd.caixa                                       siico-bff-cbo-des                             web       edge/Redirect   None
route.route.openshift.io/siico-bff-entidade-contabil-des               siico-bff-entidade-contabil-des.apps.nprd.caixa                         siico-bff-entidade-contabil-des               web       edge/Redirect   None
route.route.openshift.io/siico-bff-fonte-recurso-des                   siico-bff-fonte-recurso-des.apps.nprd.caixa                             siico-bff-fonte-recurso-des                   web       edge/Redirect   None
route.route.openshift.io/siico-bff-operacao-des                        siico-bff-operacao-des.apps.nprd.caixa                                  siico-bff-operacao-des                        web       edge/Redirect   None
route.route.openshift.io/siico-bff-produto-des                         siico-bff-produto-des.apps.nprd.caixa                                   siico-bff-produto-des                         web       edge/Redirect   None
route.route.openshift.io/siico-bff-propriedade-des                     siico-bff-propriedade-des.apps.nprd.caixa                               siico-bff-propriedade-des                     web       edge/Redirect   None
route.route.openshift.io/siico-bff-segmento-atendimento-des            siico-bff-segmento-atendimento-des.apps.nprd.caixa                      siico-bff-segmento-atendimento-des            web       edge/Redirect   None
route.route.openshift.io/siico-bff-segmento-operacional-des            siico-bff-segmento-operacional-des.apps.nprd.caixa                      siico-bff-segmento-operacional-des            web       edge/Redirect   None
route.route.openshift.io/siico-bff-solicitacao-des                     siico-bff-solicitacao-des.apps.nprd.caixa                               siico-bff-solicitacao-des                     web       edge/Redirect   None
route.route.openshift.io/siico-bff-tipo-canal-des                      siico-bff-tipo-canal-des.apps.nprd.caixa                                siico-bff-tipo-canal-des                      web       edge/Redirect   None
route.route.openshift.io/siico-bff-tipo-publico-alvo-des               siico-bff-tipo-publico-alvo-des.apps.nprd.caixa                         siico-bff-tipo-publico-alvo-des               web       edge/Redirect   None
route.route.openshift.io/siico-bff-tipo-situacao-des                   siico-bff-tipo-situacao-des.apps.nprd.caixa                             siico-bff-tipo-situacao-des                   web       edge/Redirect   None
route.route.openshift.io/siico-bff-unidade-des                         siico-bff-unidade-des.apps.nprd.caixa                                   siico-bff-unidade-des                         web       edge/Redirect   None
route.route.openshift.io/siico-frontend-des                            siico-frontend-des.apps.nprd.caixa                                      siico-frontend-des                            web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-privadas-basicas-des           siico-infocorp-privadas-basicas-des.apps.nprd.caixa                     siico-infocorp-privadas-basicas-des           web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-privadas-empregados-des        siico-infocorp-privadas-empregados-des.apps.nprd.caixa                  siico-infocorp-privadas-empregados-des        web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-privadas-produtos-des          siico-infocorp-privadas-produtos-des.apps.nprd.caixa                    siico-infocorp-privadas-produtos-des          web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-privadas-unidades-des          siico-infocorp-privadas-unidades-des.apps.nprd.caixa                    siico-infocorp-privadas-unidades-des          web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-publicas-basicas-des           siico-infocorp-publicas-basicas-des.apps.nprd.caixa                     siico-infocorp-publicas-basicas-des           web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-publicas-correspondentes-des   siico-infocorp-publicas-correspondentes-des.apps.nprd.caixa             siico-infocorp-publicas-correspondentes-des   web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-publicas-feriados-des          siico-infocorp-publicas-feriados-des.apps.nprd.caixa                    siico-infocorp-publicas-feriados-des          web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-publicas-localidades-des       siico-infocorp-publicas-localidades-des.apps.nprd.caixa                 siico-infocorp-publicas-localidades-des       web       edge/Redirect   None
route.route.openshift.io/siico-infocorp-publicas-unidades-des          siico-infocorp-publicas-unidades-des.apps.nprd.caixa                    siico-infocorp-publicas-unidades-des          web       edge/Redirect   None
route.route.openshift.io/siico-infopublicas-unidades-des               siico-infopublicas-unidades-des.apps.nprd.caixa                         siico-infopublicas-unidades-des               web       edge/Redirect   None
route.route.openshift.io/siico-mfe-cbo-des                             siico-mfe-cbo-des.apps.nprd.caixa                                       siico-mfe-cbo-des                             web       edge/Redirect   None
route.route.openshift.io/siico-mfe-entidade-contabil-des               siico-mfe-entidade-contabil-des.apps.nprd.caixa                         siico-mfe-entidade-contabil-des               web       edge/Redirect   None
route.route.openshift.io/siico-mfe-fonte-recurso-des                   siico-mfe-fonte-recurso-des.apps.nprd.caixa                             siico-mfe-fonte-recurso-des                   web       edge/Redirect   None
route.route.openshift.io/siico-mfe-operacao-des                        siico-mfe-operacao-des.apps.nprd.caixa                                  siico-mfe-operacao-des                        web       edge/Redirect   None
route.route.openshift.io/siico-mfe-produto-des                         siico-mfe-produto-des.apps.nprd.caixa                                   siico-mfe-produto-des                         web       edge/Redirect   None
route.route.openshift.io/siico-mfe-propriedade-des                     siico-mfe-propriedade-des.apps.nprd.caixa                               siico-mfe-propriedade-des                     web       edge/Redirect   None
route.route.openshift.io/siico-mfe-segmento-atendimento-des            siico-mfe-segmento-atendimento-des.apps.nprd.caixa                      siico-mfe-segmento-atendimento-des            web       edge/Redirect   None
route.route.openshift.io/siico-mfe-tipo-canal-des                      siico-mfe-tipo-canal-des.apps.nprd.caixa                                siico-mfe-tipo-canal-des                      web       edge/Redirect   None
route.route.openshift.io/siico-mfe-tipo-publico-alvo-des               siico-mfe-tipo-publico-alvo-des.apps.nprd.caixa                         siico-mfe-tipo-publico-alvo-des               web       edge/Redirect   None
route.route.openshift.io/siico-mfe-tipo-situacao-des                   siico-mfe-tipo-situacao-des.apps.nprd.caixa                             siico-mfe-tipo-situacao-des                   web       edge/Redirect   None
route.route.openshift.io/siico-mfe-unidade-des                         siico-mfe-unidade-des.apps.nprd.caixa                                   siico-mfe-unidade-des                         web       edge/Redirect   None
route.route.openshift.io/siico-shell-backend-des                       siico-shell-backend-des.apps.nprd.caixa                                 siico-shell-backend-des                       web       edge/Redirect   None
route.route.openshift.io/siico-shell-frontend-des                      siico-shell-frontend-des.apps.nprd.caixa                                siico-shell-frontend-des                      web       edge/Redirect   None
route.route.openshift.io/webdsiico.corerj.caixa                        webdsiico.corerj.caixa                                                  siico-frontend-des                            web       edge/Redirect   None
-sh-4.2$ oc get events -n siico-des --sort-by=.lastTimestamp | tail -30
No resources found.
-sh-4.2$ oc logs <pod> -n siico-des --since=15m | grep -iE "error|exception|timeout|refused|ORA-|SQL"
-sh: pod: Arquivo ou diretório não encontrado
-sh-4.2$
