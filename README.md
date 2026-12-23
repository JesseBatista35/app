Cluster : https://25.0.0.1:443
Usuário : p643859@corp.caixa.gov.br
Filtro  : Java 17+  |  escopo: -A
CVE flag: UseBASE64Intrinsics em JAVA_OPTS/JAVA_OPTIONS/JAVA_OPTIONS_APPEND/...

NAMESPACE                    DEPLOYMENT                           JAVA   STATUS_CVE          POD
---------------------------- ------------------------------------ ------ ------------------- --------------------
ibm-licensing                ibm-licensing-service-instance       17     *** Vulneravel *** ibm-licensing-service-instance-75979cb449-cnzrb
sigel-des                    sigel-arquivos-bacen-des             17     *** Vulneravel *** sigel-arquivos-bacen-des-6d6d5f7c68-2wwxx
sigel-tqs                    sigel-arquivos-bacen-tqs             17     *** Vulneravel *** sigel-arquivos-bacen-tqs-58559bb495-466sl
sispl-des                    sispl-atendimento-loterico-des       17     Mitigacao Realizada sispl-atendimento-loterico-des-76d98ccd87-smg2m
sispl-des                    sispl-consulta-apostas-api-des       17     Mitigacao Realizada sispl-consulta-apostas-api-des-6f8d44498c-d4sjp
sispl-des                    sispl-consulta-transacao-des         17     Mitigacao Realizada sispl-consulta-transacao-des-85bdd4fdcf-kkph6
sispl-des                    sispl-integracao-fiserv-des          17     Mitigacao Realizada sispl-integracao-fiserv-des-79564567fb-ltzph
sispl-des                    sispl-transacoes-dere-rfb-des        21     Mitigacao Realizada sispl-transacoes-dere-rfb-des-7746945b74-w749s
sispl-hmp                    sispl-consulta-apostas-api-hmp       17     *** Vulneravel *** sispl-consulta-apostas-api-hmp-64f5c6b9db-z2blc
sispl-tqs                    sispl-atendimento-loterico-tqs       17     *** Vulneravel *** sispl-atendimento-loterico-tqs-694656cffb-drtdq
sispl-tqs                    sispl-consulta-apostas-api-tqs       17     *** Vulneravel *** sispl-consulta-apostas-api-tqs-5dd96ffd6b-94xqb
sispl-tqs                    sispl-consulta-transacao-tqs         17     *** Vulneravel *** sispl-consulta-transacao-tqs-dddfdd74f-nbrsg
sispl-tqs                    sispl-integracao-fiserv-tqs          17     *** Vulneravel *** sispl-integracao-fiserv-tqs-546fdd788c-6v45j

Concluído.
STATUS_CVE: Mitigacao Realizada = UseBASE64Intrinsics presente nas envs/args JVM do Deployment
STATUS_CVE: *** Vulneravel *** = Mitigacao NAO realizada no Deployment
