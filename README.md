Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIPDM-batch
/
SIPDM-batch-01.07.00.55(7)
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
SIPDM-batch

SIPDM-batch-01.07.00.55(7)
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
Agent job
Started: 24/12/2026, 18:48:27
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

5m 2s

Initialize job
·
succeeded

<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
1s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
<1s

Terraform-BT
·
succeeded
5s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
16s

Exporta as variáveis para o Terraform
·
succeeded
<1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
<1s

Remove caracteres
·
succeeded
<1s

Install Terraform 1.3.5
·
succeeded
<1s

Terraform init
·
succeeded
8s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded
1m 19s

Definir size como executado
·
succeeded
24s

Cadastrar Servidor no Satellite
·
succeeded
9s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
1s

Recuperando nome do repositório
·
succeeded
<1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
<1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
<1s

Configura Control-M
·
succeeded
1m 24s

Arquivos de Configuração
·
succeeded
37s

Deploy Pacote
·
succeeded
12s

Secure Files
·
succeeded
11s

Finalize Job
·
succeeded
<1s
Expanded

Collapsed

Collapsed

Expanded

4 pipelines found

Row 4

Showing filters 1 through 2

Showing 26 deployments

Row 2

Row 5

Row 2


2026-12-24T21:51:04.2053830Z ##[section]Starting: Configura Control-M
2026-12-24T21:51:04.2058048Z ==============================================================================
2026-12-24T21:51:04.2058140Z Task         : Bash
2026-12-24T21:51:04.2058218Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T21:51:04.2058294Z Version      : 3.227.0
2026-12-24T21:51:04.2058361Z Author       : Microsoft Corporation
2026-12-24T21:51:04.2058422Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T21:51:04.2058519Z ==============================================================================
2026-12-24T21:51:04.3557635Z Generating script.
2026-12-24T21:51:04.3572361Z ========================== Starting Command Output ===========================
2026-12-24T21:51:04.3581257Z [command]/bin/bash /opt/ads-agent/_work/_temp/d915191f-0c3b-42fa-9cda-fe05933ec2da.sh
2026-12-24T21:51:06.8699953Z 
2026-12-24T21:51:06.8703320Z PLAY [local] *******************************************************************
2026-12-24T21:51:06.9365098Z 
2026-12-24T21:51:06.9365906Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T21:51:07.1534596Z 
2026-12-24T21:51:07.1535408Z PLAY [local] *******************************************************************
2026-12-24T21:51:07.1580313Z 
2026-12-24T21:51:07.1581217Z PLAY [Verificando serviços] ****************************************************
2026-12-24T21:51:07.1687874Z 
2026-12-24T21:51:07.1689000Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T21:51:07.1722755Z [WARNING]: Found variable using reserved name: when
2026-12-24T21:51:07.1742971Z 
2026-12-24T21:51:07.1743247Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:07.1840159Z 
2026-12-24T21:51:07.1841166Z PLAY [Stack Jboss] *************************************************************
2026-12-24T21:51:07.1868377Z 
2026-12-24T21:51:07.1868830Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:07.1924159Z 
2026-12-24T21:51:07.1924498Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:07.2245805Z Thursday 24 December 2026  18:51:07 -0300 (0:00:00.416)       0:00:00.416 ***** 
2026-12-24T21:51:07.8292416Z 
2026-12-24T21:51:07.8293162Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-24T21:51:07.8293363Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:07.8365089Z Thursday 24 December 2026  18:51:07 -0300 (0:00:00.611)       0:00:01.028 ***** 
2026-12-24T21:51:08.4089817Z 
2026-12-24T21:51:08.4090521Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-24T21:51:08.4090733Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:08.4126885Z Thursday 24 December 2026  18:51:08 -0300 (0:00:00.576)       0:00:01.604 ***** 
2026-12-24T21:51:08.4635314Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:51:08.4687533Z Thursday 24 December 2026  18:51:08 -0300 (0:00:00.056)       0:00:01.660 ***** 
2026-12-24T21:51:08.5341112Z 
2026-12-24T21:51:08.5342403Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T21:51:08.5342613Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:08.5504957Z Thursday 24 December 2026  18:51:08 -0300 (0:00:00.072)       0:00:01.732 ***** 
2026-12-24T21:51:09.1360547Z 
2026-12-24T21:51:09.1362066Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-24T21:51:09.1362394Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:09.1400892Z Thursday 24 December 2026  18:51:09 -0300 (0:00:00.599)       0:00:02.331 ***** 
2026-12-24T21:51:09.1866158Z Thursday 24 December 2026  18:51:09 -0300 (0:00:00.046)       0:00:02.378 ***** 
2026-12-24T21:51:09.2480068Z 
2026-12-24T21:51:09.2481579Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T21:51:09.2482626Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:09.2541690Z Thursday 24 December 2026  18:51:09 -0300 (0:00:00.067)       0:00:02.445 ***** 
2026-12-24T21:51:13.5200068Z 
2026-12-24T21:51:13.5200816Z TASK [nfs : execute montagem script] *******************************************
2026-12-24T21:51:13.5201018Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:13.5240864Z Thursday 24 December 2026  18:51:13 -0300 (0:00:04.269)       0:00:06.715 ***** 
2026-12-24T21:51:13.5734337Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.049)       0:00:06.764 ***** 
2026-12-24T21:51:13.6368889Z 
2026-12-24T21:51:13.6369708Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-24T21:51:13.6369991Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:13.6402395Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.067)       0:00:06.832 ***** 
2026-12-24T21:51:13.6870754Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.046)       0:00:06.878 ***** 
2026-12-24T21:51:13.7342392Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.047)       0:00:06.925 ***** 
2026-12-24T21:51:13.7959818Z 
2026-12-24T21:51:13.7960511Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-24T21:51:13.7960759Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:13.7991540Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.065)       0:00:06.990 ***** 
2026-12-24T21:51:13.8454858Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.046)       0:00:07.037 ***** 
2026-12-24T21:51:13.9033654Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:51:13.9103906Z Thursday 24 December 2026  18:51:13 -0300 (0:00:00.065)       0:00:07.102 ***** 
2026-12-24T21:51:17.9266242Z 
2026-12-24T21:51:17.9267024Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-24T21:51:17.9270355Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-24T21:51:17.9270825Z caddeapllx1958.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-24T21:51:17.9272062Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-24T21:51:17.9272651Z releases. A future Ansible release will default to using the discovered 
2026-12-24T21:51:17.9272983Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-24T21:51:17.9273212Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-24T21:51:17.9273409Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-24T21:51:17.9273596Z setting deprecation_warnings=False in ansible.cfg.
2026-12-24T21:51:17.9273771Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:17.9305812Z Thursday 24 December 2026  18:51:17 -0300 (0:00:04.020)       0:00:11.122 ***** 
2026-12-24T21:51:18.2352209Z 
2026-12-24T21:51:18.2352996Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-24T21:51:18.2353214Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-24T21:51:18.2353711Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-24T21:51:18.2353972Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-24T21:51:18.2354191Z in ansible.cfg to get rid of this message.
2026-12-24T21:51:18.2354364Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:18.2391297Z Thursday 24 December 2026  18:51:18 -0300 (0:00:00.308)       0:00:11.430 ***** 
2026-12-24T21:51:18.2944578Z Thursday 24 December 2026  18:51:18 -0300 (0:00:00.054)       0:00:11.485 ***** 
2026-12-24T21:51:18.5939183Z 
2026-12-24T21:51:18.5939963Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-24T21:51:18.5940168Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:18.5985128Z Thursday 24 December 2026  18:51:18 -0300 (0:00:00.304)       0:00:11.790 ***** 
2026-12-24T21:51:18.6453194Z Thursday 24 December 2026  18:51:18 -0300 (0:00:00.046)       0:00:11.836 ***** 
2026-12-24T21:51:18.9407653Z 
2026-12-24T21:51:18.9408691Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-24T21:51:18.9408899Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:18.9445123Z Thursday 24 December 2026  18:51:18 -0300 (0:00:00.299)       0:00:12.136 ***** 
2026-12-24T21:51:19.2412673Z 
2026-12-24T21:51:19.2413442Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-24T21:51:19.2413650Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:19.2456891Z Thursday 24 December 2026  18:51:19 -0300 (0:00:00.300)       0:00:12.437 ***** 
2026-12-24T21:51:20.2766886Z 
2026-12-24T21:51:20.2767705Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-24T21:51:20.2767933Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:20.2817090Z Thursday 24 December 2026  18:51:20 -0300 (0:00:01.036)       0:00:13.473 ***** 
2026-12-24T21:51:20.6025921Z 
2026-12-24T21:51:20.6026697Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-24T21:51:20.6026895Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:20.6068611Z Thursday 24 December 2026  18:51:20 -0300 (0:00:00.325)       0:00:13.798 ***** 
2026-12-24T21:51:20.9259052Z 
2026-12-24T21:51:20.9259810Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-24T21:51:20.9260021Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:20.9298375Z Thursday 24 December 2026  18:51:20 -0300 (0:00:00.323)       0:00:14.121 ***** 
2026-12-24T21:51:21.0015675Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:51:21.0077220Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:51:21.0169295Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.087)       0:00:14.208 ***** 
2026-12-24T21:51:21.0776881Z 
2026-12-24T21:51:21.0777650Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T21:51:21.0777872Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:21.0811723Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.064)       0:00:14.272 ***** 
2026-12-24T21:51:21.1267238Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.045)       0:00:14.318 ***** 
2026-12-24T21:51:21.1919812Z 
2026-12-24T21:51:21.1920615Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T21:51:21.1920819Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:21.1920999Z     "changed": false, 
2026-12-24T21:51:21.1921151Z     "msg": "All assertions passed"
2026-12-24T21:51:21.1921304Z }
2026-12-24T21:51:21.1957185Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.069)       0:00:14.387 ***** 
2026-12-24T21:51:21.6972041Z 
2026-12-24T21:51:21.6972850Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T21:51:21.6973085Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:21.7013342Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.505)       0:00:14.893 ***** 
2026-12-24T21:51:21.7622410Z 
2026-12-24T21:51:21.7623669Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T21:51:21.7623927Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:21.7624109Z     "changed": false, 
2026-12-24T21:51:21.7624267Z     "msg": "All assertions passed"
2026-12-24T21:51:21.7624401Z }
2026-12-24T21:51:21.7658652Z Thursday 24 December 2026  18:51:21 -0300 (0:00:00.064)       0:00:14.957 ***** 
2026-12-24T21:51:26.1020474Z 
2026-12-24T21:51:26.1021676Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T21:51:26.1022722Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:26.1063435Z Thursday 24 December 2026  18:51:26 -0300 (0:00:04.340)       0:00:19.298 ***** 
2026-12-24T21:51:26.1705631Z 
2026-12-24T21:51:26.1706510Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T21:51:26.1706717Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:26.1706879Z     "changed": false, 
2026-12-24T21:51:26.1707024Z     "msg": "All assertions passed"
2026-12-24T21:51:26.1707150Z }
2026-12-24T21:51:26.1746054Z Thursday 24 December 2026  18:51:26 -0300 (0:00:00.068)       0:00:19.366 ***** 
2026-12-24T21:51:26.6626383Z 
2026-12-24T21:51:26.6627135Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T21:51:26.6627331Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:26.6667708Z Thursday 24 December 2026  18:51:26 -0300 (0:00:00.492)       0:00:19.858 ***** 
2026-12-24T21:51:27.9757736Z 
2026-12-24T21:51:27.9758501Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T21:51:27.9758707Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:27.9797567Z Thursday 24 December 2026  18:51:27 -0300 (0:00:01.312)       0:00:21.171 ***** 
2026-12-24T21:51:28.0390199Z 
2026-12-24T21:51:28.0391133Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T21:51:28.0391341Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:28.0391525Z     "changed": false, 
2026-12-24T21:51:28.0391830Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM /sistemas/sipdm nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.108 (alterou neste run=False)"
2026-12-24T21:51:28.0392299Z }
2026-12-24T21:51:28.0427710Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.062)       0:00:21.234 ***** 
2026-12-24T21:51:28.1036248Z 
2026-12-24T21:51:28.1037056Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T21:51:28.1037886Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:28.1071402Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.064)       0:00:21.298 ***** 
2026-12-24T21:51:28.1523646Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.044)       0:00:21.343 ***** 
2026-12-24T21:51:28.2176042Z 
2026-12-24T21:51:28.2176921Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T21:51:28.2177280Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:28.2177514Z     "changed": false, 
2026-12-24T21:51:28.2177706Z     "msg": "All assertions passed"
2026-12-24T21:51:28.2177866Z }
2026-12-24T21:51:28.2214019Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.069)       0:00:21.413 ***** 
2026-12-24T21:51:28.5269010Z 
2026-12-24T21:51:28.5269764Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T21:51:28.5270002Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:28.5318799Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.310)       0:00:21.723 ***** 
2026-12-24T21:51:28.5996849Z 
2026-12-24T21:51:28.5997658Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T21:51:28.5997873Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:28.5998060Z     "changed": false, 
2026-12-24T21:51:28.5998214Z     "msg": "All assertions passed"
2026-12-24T21:51:28.5998343Z }
2026-12-24T21:51:28.6036653Z Thursday 24 December 2026  18:51:28 -0300 (0:00:00.071)       0:00:21.795 ***** 
2026-12-24T21:51:32.4956832Z 
2026-12-24T21:51:32.4957919Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T21:51:32.4958168Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:32.5010791Z Thursday 24 December 2026  18:51:32 -0300 (0:00:03.897)       0:00:25.692 ***** 
2026-12-24T21:51:32.5702468Z 
2026-12-24T21:51:32.5703249Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T21:51:32.5703454Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:32.5703661Z     "changed": false, 
2026-12-24T21:51:32.5703825Z     "msg": "All assertions passed"
2026-12-24T21:51:32.5703957Z }
2026-12-24T21:51:32.5754431Z Thursday 24 December 2026  18:51:32 -0300 (0:00:00.074)       0:00:25.767 ***** 
2026-12-24T21:51:32.8696272Z 
2026-12-24T21:51:32.8697053Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T21:51:32.8697280Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:32.8736142Z Thursday 24 December 2026  18:51:32 -0300 (0:00:00.298)       0:00:26.065 ***** 
2026-12-24T21:51:33.1696095Z 
2026-12-24T21:51:33.1696883Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T21:51:33.1697160Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:33.1735934Z Thursday 24 December 2026  18:51:33 -0300 (0:00:00.299)       0:00:26.365 ***** 
2026-12-24T21:51:33.2333246Z 
2026-12-24T21:51:33.2333965Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T21:51:33.2334225Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:33.2334383Z     "changed": false, 
2026-12-24T21:51:33.2334826Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW /NFS/PARCEIROS/SIPDM nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.109 (alterou neste run=False)"
2026-12-24T21:51:33.2335142Z }
2026-12-24T21:51:33.2402842Z Thursday 24 December 2026  18:51:33 -0300 (0:00:00.066)       0:00:26.432 ***** 
2026-12-24T21:51:33.8249189Z 
2026-12-24T21:51:33.8249898Z TASK [nfs : Exportar volumes NFS normalizados para o deploy Podman] ************
2026-12-24T21:51:33.8250127Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:33.8309004Z Thursday 24 December 2026  18:51:33 -0300 (0:00:00.590)       0:00:27.022 ***** 
2026-12-24T21:51:33.8759535Z Thursday 24 December 2026  18:51:33 -0300 (0:00:00.044)       0:00:27.067 ***** 
2026-12-24T21:51:44.9053625Z 
2026-12-24T21:51:44.9054377Z RUNNING HANDLER [nfs : Restart networker] **************************************
2026-12-24T21:51:44.9054691Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:44.9092665Z 
2026-12-24T21:51:44.9093406Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9123063Z 
2026-12-24T21:51:44.9123425Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-24T21:51:44.9154131Z 
2026-12-24T21:51:44.9154431Z PLAY [Copiando modules adicionais] *********************************************
2026-12-24T21:51:44.9183657Z 
2026-12-24T21:51:44.9184213Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9224804Z 
2026-12-24T21:51:44.9225320Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9254753Z 
2026-12-24T21:51:44.9255194Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9290822Z 
2026-12-24T21:51:44.9291243Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9317488Z 
2026-12-24T21:51:44.9317922Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9345666Z 
2026-12-24T21:51:44.9346419Z PLAY [local] *******************************************************************
2026-12-24T21:51:44.9373831Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-24T21:51:44.9377270Z 
2026-12-24T21:51:44.9377600Z PLAY [instance_restart] ********************************************************
2026-12-24T21:51:44.9378375Z skipping: no hosts matched
2026-12-24T21:51:44.9380247Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-24T21:51:44.9383421Z 
2026-12-24T21:51:44.9383797Z PLAY [machine_reboot] **********************************************************
2026-12-24T21:51:44.9384081Z skipping: no hosts matched
2026-12-24T21:51:44.9390807Z 
2026-12-24T21:51:44.9391149Z PLAY [local] *******************************************************************
2026-12-24T21:51:44.9419032Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-24T21:51:44.9420543Z 
2026-12-24T21:51:44.9420825Z PLAY [instance_stop] ***********************************************************
2026-12-24T21:51:44.9421098Z skipping: no hosts matched
2026-12-24T21:51:44.9424213Z 
2026-12-24T21:51:44.9424488Z PLAY [machine_reboot] **********************************************************
2026-12-24T21:51:44.9424731Z skipping: no hosts matched
2026-12-24T21:51:44.9430581Z 
2026-12-24T21:51:44.9430778Z PLAY [local] *******************************************************************
2026-12-24T21:51:44.9458416Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-24T21:51:44.9460701Z 
2026-12-24T21:51:44.9461057Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-24T21:51:44.9461252Z skipping: no hosts matched
2026-12-24T21:51:44.9467483Z 
2026-12-24T21:51:44.9467977Z PLAY [local] *******************************************************************
2026-12-24T21:51:44.9490969Z 
2026-12-24T21:51:44.9491469Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-24T21:51:44.9491697Z skipping: no hosts matched
2026-12-24T21:51:44.9500204Z 
2026-12-24T21:51:44.9500497Z PLAY [Configura TSM] ***********************************************************
2026-12-24T21:51:44.9526581Z 
2026-12-24T21:51:44.9573941Z PLAY [jboss] *******************************************************************
2026-12-24T21:51:44.9575048Z Thursday 24 December 2026  18:51:44 -0300 (0:00:11.081)       0:00:38.149 ***** 
2026-12-24T21:51:45.0171661Z 
2026-12-24T21:51:45.0172661Z TASK [Cria variável build_repository_name] *************************************
2026-12-24T21:51:45.0173397Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:45.0203270Z Thursday 24 December 2026  18:51:45 -0300 (0:00:00.062)       0:00:38.212 ***** 
2026-12-24T21:51:45.0803702Z 
2026-12-24T21:51:45.0804420Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T21:51:45.0804618Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:45.0918967Z Thursday 24 December 2026  18:51:45 -0300 (0:00:00.071)       0:00:38.283 ***** 
2026-12-24T21:51:45.6014443Z 
2026-12-24T21:51:45.6015258Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-24T21:51:45.6015594Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config)
2026-12-24T21:51:45.9938303Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/so)
2026-12-24T21:51:45.9983871Z Thursday 24 December 2026  18:51:45 -0300 (0:00:00.906)       0:00:39.190 ***** 
2026-12-24T21:51:46.4885919Z 
2026-12-24T21:51:46.4886584Z TASK [Altera arquivo /etc/hosts] ***********************************************
2026-12-24T21:51:46.4888313Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config', u'stat': {u'charset': u'utf-8', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1798149064.195383, u'block_size': 4096, u'inode': 322985879, u'isgid': False, u'size': 58, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'1266116486', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/etc/hosts-des', u'xusr': False, u'atime': 1798149064.195383, u'isdir': False, u'ctime': 1798149064.195383, u'isblk': False, u'checksum': u'edc597bfc7d21a9f4123d655fcd8fe1978d44f73', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/etc/hosts-des', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-24T21:51:46.4980617Z 
2026-12-24T21:51:46.4981309Z PLAY [Configura Control-M] *****************************************************
2026-12-24T21:51:46.5036404Z Thursday 24 December 2026  18:51:46 -0300 (0:00:00.505)       0:00:39.695 ***** 
2026-12-24T21:51:48.2170596Z 
2026-12-24T21:51:48.2171245Z TASK [Gathering Facts] *********************************************************
2026-12-24T21:51:48.2171434Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:48.2404497Z Thursday 24 December 2026  18:51:48 -0300 (0:00:01.736)       0:00:41.431 ***** 
2026-12-24T21:51:48.5445430Z 
2026-12-24T21:51:48.5446066Z TASK [stat] ********************************************************************
2026-12-24T21:51:48.5446254Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:48.5644672Z Thursday 24 December 2026  18:51:48 -0300 (0:00:00.323)       0:00:41.755 ***** 
2026-12-24T21:51:48.6324791Z 
2026-12-24T21:51:48.6326081Z TASK [assert] ******************************************************************
2026-12-24T21:51:48.6327368Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T21:51:48.6327619Z     "changed": false, 
2026-12-24T21:51:48.6327840Z     "msg": "All assertions passed"
2026-12-24T21:51:48.6328033Z }
2026-12-24T21:51:48.6525599Z Thursday 24 December 2026  18:51:48 -0300 (0:00:00.088)       0:00:41.843 ***** 
2026-12-24T21:51:48.7329162Z 
2026-12-24T21:51:48.7330051Z TASK [control_m : Cria variável ansible] ***************************************
2026-12-24T21:51:48.7330769Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:48.7518346Z Thursday 24 December 2026  18:51:48 -0300 (0:00:00.099)       0:00:41.943 ***** 
2026-12-24T21:51:49.5515454Z 
2026-12-24T21:51:49.5516451Z TASK [control_m : Copiando arquivo de certificado] *****************************
2026-12-24T21:51:49.5516817Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:49.5699587Z Thursday 24 December 2026  18:51:49 -0300 (0:00:00.818)       0:00:42.761 ***** 
2026-12-24T21:51:49.8690655Z 
2026-12-24T21:51:49.8691717Z TASK [control_m : Executando add-user.sh] **************************************
2026-12-24T21:51:49.8692185Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:49.8883757Z Thursday 24 December 2026  18:51:49 -0300 (0:00:00.318)       0:00:43.079 ***** 
2026-12-24T21:51:50.3819780Z 
2026-12-24T21:51:50.3820606Z TASK [control_m : Removendo add-user.sh] ***************************************
2026-12-24T21:51:50.3820815Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:50.3990916Z Thursday 24 December 2026  18:51:50 -0300 (0:00:00.510)       0:00:43.590 ***** 
2026-12-24T21:51:50.7482205Z 
2026-12-24T21:51:50.7483635Z TASK [control_m : Criacao diretorio /producao/carga] ***************************
2026-12-24T21:51:50.7484178Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:50.7658176Z Thursday 24 December 2026  18:51:50 -0300 (0:00:00.366)       0:00:43.957 ***** 
2026-12-24T21:51:51.0682526Z 
2026-12-24T21:51:51.0683284Z TASK [control_m : Criacao diretorio /producao/suporte] *************************
2026-12-24T21:51:51.0683720Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:51.0852482Z Thursday 24 December 2026  18:51:51 -0300 (0:00:00.319)       0:00:44.276 ***** 
2026-12-24T21:51:51.8389705Z 
2026-12-24T21:51:51.8390919Z TASK [control_m : Garante bash_profile] ****************************************
2026-12-24T21:51:51.8391270Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:51.8564218Z Thursday 24 December 2026  18:51:51 -0300 (0:00:00.771)       0:00:45.047 ***** 
2026-12-24T21:51:52.1811021Z 
2026-12-24T21:51:52.1812183Z TASK [control_m : Cria Diretório de Scripts] ***********************************
2026-12-24T21:51:52.1812393Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:51:52.1987688Z Thursday 24 December 2026  18:51:52 -0300 (0:00:00.342)       0:00:45.390 ***** 
2026-12-24T21:52:00.4299660Z 
2026-12-24T21:52:00.4300294Z TASK [control_m : Copia Scripts] ***********************************************
2026-12-24T21:52:00.4300487Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:52:00.4487744Z Thursday 24 December 2026  18:52:00 -0300 (0:00:08.250)       0:00:53.640 ***** 
2026-12-24T21:52:00.7250973Z 
2026-12-24T21:52:00.7252253Z TASK [control_m : Verifica se o arquivo /producao//configuration/custom.sh existe] ***
2026-12-24T21:52:00.7252717Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:52:00.7432128Z Thursday 24 December 2026  18:52:00 -0300 (0:00:00.294)       0:00:53.934 ***** 
2026-12-24T21:52:00.8056601Z Thursday 24 December 2026  18:52:00 -0300 (0:00:00.062)       0:00:53.997 ***** 
2026-12-24T21:52:01.6317879Z 
2026-12-24T21:52:01.6318704Z TASK [control_m : Configuração Control-M] **************************************
2026-12-24T21:52:01.6318906Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:52:01.6521410Z Thursday 24 December 2026  18:52:01 -0300 (0:00:00.846)       0:00:54.843 ***** 
2026-12-24T21:52:28.1053715Z 
2026-12-24T21:52:28.1054557Z TASK [control_m : Restart ControlM] ********************************************
2026-12-24T21:52:28.1057500Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:52:28.1089580Z 
2026-12-24T21:52:28.1089977Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1133590Z 
2026-12-24T21:52:28.1134020Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1181584Z 
2026-12-24T21:52:28.1182597Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1220844Z 
2026-12-24T21:52:28.1221130Z PLAY [localhost] ***************************************************************
2026-12-24T21:52:28.1249295Z 
2026-12-24T21:52:28.1249995Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1294159Z 
2026-12-24T21:52:28.1294687Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1319663Z 
2026-12-24T21:52:28.1319989Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1345897Z 
2026-12-24T21:52:28.1346385Z PLAY [localhost] ***************************************************************
2026-12-24T21:52:28.1375330Z 
2026-12-24T21:52:28.1375883Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1445222Z 
2026-12-24T21:52:28.1445990Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1482673Z 
2026-12-24T21:52:28.1483185Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1540357Z 
2026-12-24T21:52:28.1540906Z PLAY [jboss] *******************************************************************
2026-12-24T21:52:28.1591538Z 
2026-12-24T21:52:28.1592258Z PLAY RECAP *********************************************************************
2026-12-24T21:52:28.1592653Z caddeapllx1958.agil.nprd.caixa.gov.br : ok=59   changed=12   unreachable=0    failed=0    skipped=11   rescued=0    ignored=0   
2026-12-24T21:52:28.1594300Z 
2026-12-24T21:52:28.1595335Z Thursday 24 December 2026  18:52:28 -0300 (0:00:26.507)       0:01:21.351 ***** 
2026-12-24T21:52:28.1595571Z =============================================================================== 
2026-12-24T21:52:28.1596317Z control_m : Restart ControlM ------------------------------------------- 26.51s
2026-12-24T21:52:28.1596584Z nfs : Restart networker ------------------------------------------------ 11.08s
2026-12-24T21:52:28.1598237Z control_m : Copia Scripts ----------------------------------------------- 8.25s
2026-12-24T21:52:28.1598663Z nfs : Montando volume remoto -------------------------------------------- 4.34s
2026-12-24T21:52:28.1599038Z nfs : execute montagem script ------------------------------------------- 4.27s
2026-12-24T21:52:28.1599411Z nfs : Instalando o NFS Client ------------------------------------------- 4.02s
2026-12-24T21:52:28.1599770Z nfs : Montando volume remoto -------------------------------------------- 3.90s
2026-12-24T21:52:28.1601710Z Gathering Facts --------------------------------------------------------- 1.74s
2026-12-24T21:52:28.1602210Z nfs : Coletar detalhes da montagem validada ----------------------------- 1.31s
2026-12-24T21:52:28.1602616Z nfs : Networker | Ensure networker started ------------------------------ 1.04s
2026-12-24T21:52:28.1603026Z Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe --- 0.91s
2026-12-24T21:52:28.1603444Z control_m : Configuração Control-M -------------------------------------- 0.85s
2026-12-24T21:52:28.1603804Z control_m : Copiando arquivo de certificado ----------------------------- 0.82s
2026-12-24T21:52:28.1604153Z control_m : Garante bash_profile ---------------------------------------- 0.77s
2026-12-24T21:52:28.1604509Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.61s
2026-12-24T21:52:28.1604885Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.60s
2026-12-24T21:52:28.1605249Z nfs : Exportar volumes NFS normalizados para o deploy Podman ------------ 0.59s
2026-12-24T21:52:28.1605608Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.58s
2026-12-24T21:52:28.1605976Z control_m : Removendo add-user.sh --------------------------------------- 0.51s
2026-12-24T21:52:28.1606283Z nfs : Validando conectividade TCP com servidor NFS ---------------------- 0.51s
2026-12-24T21:52:28.1606771Z Playbook run took 0 days, 0 hours, 1 minutes, 21 seconds
2026-12-24T21:52:28.2342675Z ##[section]Finishing: Configura Control-M



2026-12-24T21:53:05.4493887Z ##[section]Starting: Deploy Pacote
2026-12-24T21:53:05.4497879Z ==============================================================================
2026-12-24T21:53:05.4497974Z Task         : Bash
2026-12-24T21:53:05.4498038Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T21:53:05.4498112Z Version      : 3.227.0
2026-12-24T21:53:05.4498179Z Author       : Microsoft Corporation
2026-12-24T21:53:05.4498240Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T21:53:05.4498341Z ==============================================================================
2026-12-24T21:53:05.6047456Z Generating script.
2026-12-24T21:53:05.6970336Z ========================== Starting Command Output ===========================
2026-12-24T21:53:05.6979601Z [command]/bin/bash /opt/ads-agent/_work/_temp/fba2ad49-36eb-43fa-ab52-e02d110b5921.sh
2026-12-24T21:53:05.7097889Z /opt/ads-agent/_work/_temp/fba2ad49-36eb-43fa-ab52-e02d110b5921.sh: line 2: quantidade_vm: comando não encontrado
2026-12-24T21:53:05.7151613Z ansible-playbook /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/site.yml --tags batch --skip-tags vm,monitoracao,autenticacao,git_conf,tsm,controlm -e sistema_ambiente=des -e sistema_nome=sipdm-batch-vm -e default_working_directory_tfs=/opt/ads-agent/_work/r20106/a -e build_repository_name_tfs=SIPDM-batch -e quantidade_vm= -e url_deploy=http://binario.caixa:8081/repository/releases/br/gov/caixa/sipdm/SIPDM-batch/01.07.00.55/SIPDM-batch-01.07.00.55.jar -e package_path=/opt/ads-agent/_work/r20106/a/binario/SIPDM-batch-01.07.00.55.jar -e site=ctc_nprd -e batch_deploy=true
2026-12-24T21:53:05.7158976Z /opt/ads-agent/_work/_temp/fba2ad49-36eb-43fa-ab52-e02d110b5921.sh: line 5: quantidade_vm: comando não encontrado
2026-12-24T21:53:08.2122512Z 
2026-12-24T21:53:08.2123549Z PLAY [local] *******************************************************************
2026-12-24T21:53:08.2717593Z 
2026-12-24T21:53:08.2718372Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T21:53:08.4812649Z 
2026-12-24T21:53:08.4813469Z PLAY [local] *******************************************************************
2026-12-24T21:53:08.4853870Z 
2026-12-24T21:53:08.4854428Z PLAY [Verificando serviços] ****************************************************
2026-12-24T21:53:08.4959176Z 
2026-12-24T21:53:08.4959985Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T21:53:08.4993379Z [WARNING]: Found variable using reserved name: when
2026-12-24T21:53:08.5010621Z 
2026-12-24T21:53:08.5011343Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:08.5100597Z 
2026-12-24T21:53:08.5101209Z PLAY [Stack Jboss] *************************************************************
2026-12-24T21:53:08.5359192Z Thursday 24 December 2026  18:53:08 -0300 (0:00:00.385)       0:00:00.385 ***** 
2026-12-24T21:53:09.0870869Z 
2026-12-24T21:53:09.0871731Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T21:53:09.0874579Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:09.0875248Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-24T21:53:09.0875666Z caddeapllx1958.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-24T21:53:09.0875873Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-24T21:53:09.0876078Z releases. A future Ansible release will default to using the discovered 
2026-12-24T21:53:09.0876308Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-24T21:53:09.0876504Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-24T21:53:09.0876696Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-24T21:53:09.0876872Z setting deprecation_warnings=False in ansible.cfg.
2026-12-24T21:53:09.0904307Z 
2026-12-24T21:53:09.0904852Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.0968273Z 
2026-12-24T21:53:09.0968665Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1020656Z 
2026-12-24T21:53:09.1021086Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1059899Z 
2026-12-24T21:53:09.1060474Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-24T21:53:09.1090452Z 
2026-12-24T21:53:09.1090946Z PLAY [Copiando modules adicionais] *********************************************
2026-12-24T21:53:09.1120307Z 
2026-12-24T21:53:09.1120981Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1159581Z 
2026-12-24T21:53:09.1160312Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1194325Z 
2026-12-24T21:53:09.1194871Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1227957Z 
2026-12-24T21:53:09.1228699Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1260579Z 
2026-12-24T21:53:09.1261169Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1293947Z 
2026-12-24T21:53:09.1294752Z PLAY [local] *******************************************************************
2026-12-24T21:53:09.1318618Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-24T21:53:09.1320664Z 
2026-12-24T21:53:09.1321268Z PLAY [instance_restart] ********************************************************
2026-12-24T21:53:09.1321669Z skipping: no hosts matched
2026-12-24T21:53:09.1324150Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-24T21:53:09.1326992Z 
2026-12-24T21:53:09.1327285Z PLAY [machine_reboot] **********************************************************
2026-12-24T21:53:09.1327624Z skipping: no hosts matched
2026-12-24T21:53:09.1335280Z 
2026-12-24T21:53:09.1335689Z PLAY [local] *******************************************************************
2026-12-24T21:53:09.1362208Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-24T21:53:09.1364173Z 
2026-12-24T21:53:09.1364473Z PLAY [instance_stop] ***********************************************************
2026-12-24T21:53:09.1364654Z skipping: no hosts matched
2026-12-24T21:53:09.1368670Z 
2026-12-24T21:53:09.1368910Z PLAY [machine_reboot] **********************************************************
2026-12-24T21:53:09.1369086Z skipping: no hosts matched
2026-12-24T21:53:09.1375554Z 
2026-12-24T21:53:09.1376012Z PLAY [local] *******************************************************************
2026-12-24T21:53:09.1402226Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-24T21:53:09.1404400Z 
2026-12-24T21:53:09.1404588Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-24T21:53:09.1404884Z skipping: no hosts matched
2026-12-24T21:53:09.1411634Z 
2026-12-24T21:53:09.1411843Z PLAY [local] *******************************************************************
2026-12-24T21:53:09.1436270Z 
2026-12-24T21:53:09.1437036Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-24T21:53:09.1437264Z skipping: no hosts matched
2026-12-24T21:53:09.1447069Z 
2026-12-24T21:53:09.1447493Z PLAY [Configura TSM] ***********************************************************
2026-12-24T21:53:09.1484835Z 
2026-12-24T21:53:09.1485615Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1525087Z 
2026-12-24T21:53:09.1525776Z PLAY [Configura Control-M] *****************************************************
2026-12-24T21:53:09.1582968Z 
2026-12-24T21:53:09.1583732Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1642995Z 
2026-12-24T21:53:09.1643555Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1700198Z 
2026-12-24T21:53:09.1700594Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1738967Z 
2026-12-24T21:53:09.1739634Z PLAY [localhost] ***************************************************************
2026-12-24T21:53:09.1766944Z 
2026-12-24T21:53:09.1767275Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1806690Z 
2026-12-24T21:53:09.1806921Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:09.1847914Z Thursday 24 December 2026  18:53:09 -0300 (0:00:00.648)       0:00:01.034 ***** 
2026-12-24T21:53:12.2336037Z 
2026-12-24T21:53:12.2336651Z TASK [Gathering Facts] *********************************************************
2026-12-24T21:53:12.2336857Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:12.2725964Z Thursday 24 December 2026  18:53:12 -0300 (0:00:03.087)       0:00:04.122 ***** 
2026-12-24T21:53:12.3181377Z 
2026-12-24T21:53:12.3182177Z TASK [Gerando lista de secure files] *******************************************
2026-12-24T21:53:12.3182381Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:12.3202959Z 
2026-12-24T21:53:12.3203509Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:12.3491232Z Thursday 24 December 2026  18:53:12 -0300 (0:00:00.076)       0:00:04.198 ***** 
2026-12-24T21:53:13.1128304Z 
2026-12-24T21:53:13.1129366Z TASK [Gathering Facts] *********************************************************
2026-12-24T21:53:13.1130119Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:13.1458628Z Thursday 24 December 2026  18:53:13 -0300 (0:00:00.796)       0:00:04.995 ***** 
2026-12-24T21:53:13.6830307Z 
2026-12-24T21:53:13.6831231Z TASK [Cria Diretórios em /opt/batch/] ******************************************
2026-12-24T21:53:13.6831453Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/batch)
2026-12-24T21:53:13.9378558Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/batch/config)
2026-12-24T21:53:14.1834633Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/batch/deploy)
2026-12-24T21:53:14.4281737Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/batch/securefiles)
2026-12-24T21:53:14.4577911Z Thursday 24 December 2026  18:53:14 -0300 (0:00:01.311)       0:00:06.307 ***** 
2026-12-24T21:53:14.5288367Z Thursday 24 December 2026  18:53:14 -0300 (0:00:00.070)       0:00:06.378 ***** 
2026-12-24T21:53:14.6091556Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/batch/tasks/batch_deploy.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:53:14.6372272Z Thursday 24 December 2026  18:53:14 -0300 (0:00:00.108)       0:00:06.486 ***** 
2026-12-24T21:53:14.6911645Z 
2026-12-24T21:53:14.6912827Z TASK [Cria variáveis] **********************************************************
2026-12-24T21:53:14.6913137Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:14.7200940Z Thursday 24 December 2026  18:53:14 -0300 (0:00:00.082)       0:00:06.569 ***** 
2026-12-24T21:53:15.1973851Z 
2026-12-24T21:53:15.1974611Z TASK [Get path of deploy] ******************************************************
2026-12-24T21:53:15.1975443Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=http://binario.caixa:8081/repository/releases/br/gov/caixa/sipdm/SIPDM-batch/01.07.00.55/SIPDM-batch-01.07.00.55.jar)
2026-12-24T21:53:15.2282698Z Thursday 24 December 2026  18:53:15 -0300 (0:00:00.508)       0:00:07.077 ***** 
2026-12-24T21:53:15.2899098Z 
2026-12-24T21:53:15.2900153Z TASK [set package_urls] ********************************************************
2026-12-24T21:53:15.2900395Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:15.3277266Z Thursday 24 December 2026  18:53:15 -0300 (0:00:00.099)       0:00:07.177 ***** 
2026-12-24T21:53:15.9523024Z 
2026-12-24T21:53:15.9524153Z TASK [Verifica o se package existe] ********************************************
2026-12-24T21:53:15.9525589Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/binario/SIPDM-batch-01.07.00.55.jar)
2026-12-24T21:53:15.9833696Z Thursday 24 December 2026  18:53:15 -0300 (0:00:00.655)       0:00:07.832 ***** 
2026-12-24T21:53:16.9246670Z 
2026-12-24T21:53:16.9247258Z TASK [Deploy do Pacote] ********************************************************
2026-12-24T21:53:16.9247722Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/binario/SIPDM-batch-01.07.00.55.jar)
2026-12-24T21:53:16.9599144Z Thursday 24 December 2026  18:53:16 -0300 (0:00:00.976)       0:00:08.809 ***** 
2026-12-24T21:53:17.2472110Z 
2026-12-24T21:53:17.2473118Z TASK [Verifica se o arquivo /producao//configuration/custom-deploy.sh existe] ***
2026-12-24T21:53:17.2473415Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:17.2793443Z Thursday 24 December 2026  18:53:17 -0300 (0:00:00.319)       0:00:09.128 ***** 
2026-12-24T21:53:17.3579755Z Thursday 24 December 2026  18:53:17 -0300 (0:00:00.078)       0:00:09.207 ***** 
2026-12-24T21:53:17.4276210Z Thursday 24 December 2026  18:53:17 -0300 (0:00:00.069)       0:00:09.277 ***** 
2026-12-24T21:53:17.4956319Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/batch/tasks/batch_logs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T21:53:17.5254608Z Thursday 24 December 2026  18:53:17 -0300 (0:00:00.097)       0:00:09.375 ***** 
2026-12-24T21:53:18.0081517Z 
2026-12-24T21:53:18.0082528Z TASK [Criacao diretorio /logs/batch] *******************************************
2026-12-24T21:53:18.0082838Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T21:53:18.0110290Z 
2026-12-24T21:53:18.0110872Z PLAY [localhost] ***************************************************************
2026-12-24T21:53:18.0143540Z 
2026-12-24T21:53:18.0144322Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:18.0217320Z 
2026-12-24T21:53:18.0218000Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:18.0258629Z 
2026-12-24T21:53:18.0259292Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:18.0324512Z 
2026-12-24T21:53:18.0325083Z PLAY [jboss] *******************************************************************
2026-12-24T21:53:18.0390169Z 
2026-12-24T21:53:18.0393015Z PLAY RECAP *********************************************************************
2026-12-24T21:53:18.0393556Z caddeapllx1958.agil.nprd.caixa.gov.br : ok=14   changed=1    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0   
2026-12-24T21:53:18.0394133Z 
2026-12-24T21:53:18.0394965Z Thursday 24 December 2026  18:53:18 -0300 (0:00:00.513)       0:00:09.889 ***** 
2026-12-24T21:53:18.0395299Z =============================================================================== 
2026-12-24T21:53:18.0395675Z Gathering Facts --------------------------------------------------------- 3.09s
2026-12-24T21:53:18.0396076Z Cria Diretórios em /opt/batch/ ------------------------------------------ 1.31s
2026-12-24T21:53:18.0396477Z Deploy do Pacote -------------------------------------------------------- 0.98s
2026-12-24T21:53:18.0396862Z Gathering Facts --------------------------------------------------------- 0.80s
2026-12-24T21:53:18.0397259Z Verifica o se package existe -------------------------------------------- 0.66s
2026-12-24T21:53:18.0397623Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.65s
2026-12-24T21:53:18.0398007Z Criacao diretorio /logs/batch ------------------------------------------- 0.51s
2026-12-24T21:53:18.0398409Z Get path of deploy ------------------------------------------------------ 0.51s
2026-12-24T21:53:18.0398788Z Verifica se o arquivo /producao//configuration/custom-deploy.sh existe --- 0.32s
2026-12-24T21:53:18.0399151Z include_tasks ----------------------------------------------------------- 0.11s
2026-12-24T21:53:18.0399531Z set package_urls -------------------------------------------------------- 0.10s
2026-12-24T21:53:18.0400369Z include_tasks ----------------------------------------------------------- 0.10s
2026-12-24T21:53:18.0400732Z Cria variáveis ---------------------------------------------------------- 0.08s
2026-12-24T21:53:18.0401087Z Executa shell customizada ----------------------------------------------- 0.08s
2026-12-24T21:53:18.0401522Z Gerando lista de secure files ------------------------------------------- 0.08s
2026-12-24T21:53:18.0402078Z include_tasks ----------------------------------------------------------- 0.07s
2026-12-24T21:53:18.0402496Z include_tasks ----------------------------------------------------------- 0.07s
2026-12-24T21:53:18.0402777Z Playbook run took 0 days, 0 hours, 0 minutes, 9 seconds
2026-12-24T21:53:18.1215192Z ##[section]Finishing: Deploy Pacote

