Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIRTA-legado-esteira
/
SIRTA-legado-esteira-46
Search








SIRTA-legado-esteira

SIRTA-legado-esteira-46


EC DES

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Predefined variables
Usuario-Azure-DevOps (12)
Scopes: Release
OKD-PRODUTOS (8)
Credenciais para o Cluster OKD4 de PRODUTOS
Scopes: Release
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
TERRAFORM-ESTEIRA-COMMON (6)
WO0000079295714 - add variável INFRAFACIL
Scopes: Release
ANSIBLE_JBOSS_VM_VERSION_3 (11)
WO0000072264656 - Config Portal Infrafácil NO_PROXY cadsvgerap027-1.intra.caixa.gov.br, 10.122.144.168
Scopes: Release
TERRAFORM-ESTEIRA-NPRD (17)
Variáveis do terraform para automação de ambientes
Scopes: EC DES,EC TQS,EC HMP
SIRTA-des (86)
Scopes: EC DES
AMBIENTE
DES
API.URL
https://api.des.caixa:8443/cobranca-bancaria
ASSINATURA.HASH.SICVR.C
BR
ASSINATURA.HASH.SICVR.CN
assinatura.sicvr.jwks.des.caixa
ASSINATURA.HASH.SICVR.O
Caixa Economica Federal
CAD.RECEITA.NATUREZA.JURIDICA
https://api.des.caixa:8443/cadastro-receita/v4/naturezas-juridicas
ENDPOINT.EFETUA.DEBITO.SID01
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/debito
ENDPOINT.EFETUA.DESFAZIMENTO.SID01
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/desfazimento/debito
ENDPOINT.EFETUA.ESTORNO.SID01
https://api.des.caixa:8443/conta-deposito/lancamentos-financeiros/v1/estorno/debito
ENDPOINT.INFORMACOES.EMPREGADOS
/v3/empregados
ENDPOINT.RECUPERA.DADOS.CHAVE.PIX
/dict/v1/chaves
ENVIO.PIX.INTERNO.ENDPOINT
/pix-interno/v2/ordem-pagamento-canal
GED.GRAVA.DOCUMENTO
https://siecm.des.caixa/siecm-web/ECM/gravaDocumento
GED.PESQUISA.DOCUMENTO
https://siecm.des.caixa/siecm-web/ECM/pesquisa
HSM.ALLOW.ONLY.PAGE
false
HSM.CERTIFICATE.KEY.NAME
ass_sirta_jwt_D261124x509
HSM.HOST.NAME
hsmdes.extra.caixa.gov.br
HSM.ISSUERS.KEY.NAME
AC_Icptestes_Raiz,AC_Icptestes_Sub_Intermediaria
HSM.PASSWORD
b3asJ4d6RBN?z6D
HSM.PORT
4433
HSM.PRIVATE.KEY.NAME
ass_sirta_jwt_D261124
HSM.USER.ID
SRTADB02
ID.PAGAMENTOS.ENDPOINT
/spi/v2/ids-pagamento
INFORMACOES.CORPORATIVAS.PRIVADAS
https://api.des.caixa:8443/informacoes-corporativas-privadas
JVM.HEAP.MAX
2048m
JVM.HEAP.MIN
1024m
JVM.METASPACE.MAX
512m
JVM.METASPACE.MIN
256m
MQ.CLI.HOSTNAME
10.192.224.100
MQ.CLI.PORT
1415
MQ.CLI.SENHA
********
MQ.CLI.USER
SCNLRTAD
MQ.SID.HOSTNAME
ibmspad1.caixa
MQ.SID.PORT
1418
MQ.SID.SENHA
S367197
MQ.SID.USER
SCNLRTAD
MQ.SPI.HOSTNAME
10.192.224.66
MQ.SPI.PORT
1420
MQ.SPI.SENHA
S367197
MQ.SPI.USER
SCNLRTAD
MQ_CLI_SENHA
********
MQ_SID_SENHA
********
MQ_SPI_SENHA
********
ORACLE.SENHA
********
ORACLE.URL
jdbc:oracle:thin:@oracle-nprd-1000.caixa:1521/prim_D01NGSRV
ORACLE.USER
SRTABD01
ORACLE_SENHA
********
PASSWORD.TRUSTSTORE
changeit
RECUPERA.DADOS.CHAVE.PIX.ENDPOINT
/dict/v1/chaves
SICPF.ENDPOINT
https://des.barramento.caixa/sibar/ConsultaCPF
SICTB.URL.PESQUISA
https://cics.des.coredf.caixa:8081/sictb/tbws/ctbpo400
SICVR.AUDIENCE
9810
SICVR.ISSUER
sicvr
SICVR.JWKS.URL
https://api.des.caixa:8443/sicvr-chaves-publicas
SID01.ENDPOINT
https://des.barramento.caixa/sibar/conta-lancamentos
SID09.ENDPOINT
https://des.barramento.caixa/sibar/ConsultaContaSID09
SID09.USER
C897990
SIRTA.API.KEY
l77b64445248b04814919034880f424446
SIRTA.AUDIENCE
sispi
SIRTA.ISSUER
sirta
SIRTA.JWKS.SSO.AUDIENCE
cli-ser-rta
SIRTA.JWKS.SSO.ISSUER
https://login.des.caixa/auth/realms/intranet
SIRTA.JWKS.SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/certs
SIRTA.JWT.ALG
RS256
SIRTA.URL.BACEN.INDICE.REAJUSTE
https://www3.bcb.gov.br/wssgs/services/FachadaWSSGS
SISTEMA
sirta
SSL.TRUSTSTORE
/opt/jboss/jboss-eap/standalone/configuration/chaveiro_sirta_2025.jks
SSO.ID
cli-ser-rta
SSO.SENHA
********
SSO.URL
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
SSO_SENHA
********
UPLOAD.ARQUIVO.AUTORIZADO
/NFS/SILDC/RTA/AUTORIZADOS/
UPLOAD.ARQUIVO.ENVIADO
/NFS/SILDC/RTA/ENVIADOS/
UPLOAD.ARQUIVO.PROCESSADO
/NFS/SILDC/RTA/PROCESSADOS/
UPLOAD.ARQUIVO.REJEITADO
/NFS/SILDC/RTA/REJEITADOS/
UPLOAD.ARQUIVO.VALIDADO
/NFS/SILDC/RTA/VALIDADOS/
URL.APM.SERVER
https://apm-server-devops.apps.produtos4.caixa/
URL.ATUALIZA.DESC.EXTRATO
https://api.des.caixa:8443/conta-deposito/parametros/v1/descricao-lancamento/
URL.CONSULTA.DESC.EXTRATO
https://api.des.caixa:8443/conta-deposito/parametros/v1/consulta-descricao-lancamento
URL.INSERE.DESC.EXTRATO
https://api.des.caixa:8443/conta-deposito/parametros/v1/descricao-lancamento
URL.LDAP
ldap://ldapclusterdes.extra.caixa.gov.br:1489
URL.PAGAMENTOS.INSTANTANEOS
https://api.des.caixa:8443/transacoes-financeiras/pagamentos-instantaneos
VAULT.INTERATION.COUNT
44
VAULT.KEYSTORE.ALIAS
SecurityKey
VAULT.KEYSTORE.PASSWORD
MASK-lHQotGsUSmQ5YQRzdtNLD361rwn0c0oJ
VAULT.SALT
87654321
SIRTA-tqs (56)
Scopes: EC TQS
SIRTA-hmp (35)
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (17)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
SIRTA-prd (36)
Scopes: EC PRD CTC,EC PRD DTC
TERRAFORM-ESTEIRA-PRD-DTC-PCN (15)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
New size value 562

New size value 509

New size value 497

New size value 584

Row 2

Expanded

Row 10

Collapsed

223 pipelines found

Select a release pipeline to view its releases

17 pipelines found

Select a release pipeline to view its releases

20 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Select a release pipeline to view its releases

1 pipelines found

Row 2

Row 2

Showing filters 1 through 2

