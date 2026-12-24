2026-12-24T22:09:09.9968900Z ##[section]Starting: Configura Control-M
2026-12-24T22:09:09.9975085Z ==============================================================================
2026-12-24T22:09:09.9975224Z Task         : Bash
2026-12-24T22:09:09.9975325Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T22:09:09.9975441Z Version      : 3.227.0
2026-12-24T22:09:09.9975541Z Author       : Microsoft Corporation
2026-12-24T22:09:09.9975630Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T22:09:09.9975792Z ==============================================================================
2026-12-24T22:09:10.1410834Z Generating script.
2026-12-24T22:09:10.1424126Z ========================== Starting Command Output ===========================
2026-12-24T22:09:10.1432278Z [command]/bin/bash /opt/ads-agent/_work/_temp/270d46fc-050b-4cf3-9667-7f4c34a4f95b.sh
2026-12-24T22:09:12.6225617Z 
2026-12-24T22:09:12.6226417Z PLAY [local] *******************************************************************
2026-12-24T22:09:12.6884044Z 
2026-12-24T22:09:12.6884618Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T22:09:12.9008043Z 
2026-12-24T22:09:12.9008767Z PLAY [local] *******************************************************************
2026-12-24T22:09:12.9050671Z 
2026-12-24T22:09:12.9051368Z PLAY [Verificando serviços] ****************************************************
2026-12-24T22:09:12.9149830Z 
2026-12-24T22:09:12.9150199Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T22:09:12.9182533Z [WARNING]: Found variable using reserved name: when
2026-12-24T22:09:12.9200589Z 
2026-12-24T22:09:12.9201093Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:12.9283330Z 
2026-12-24T22:09:12.9283860Z PLAY [Stack Jboss] *************************************************************
2026-12-24T22:09:12.9309290Z 
2026-12-24T22:09:12.9309530Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:12.9363924Z 
2026-12-24T22:09:12.9364130Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:12.9664493Z Thursday 24 December 2026  19:09:12 -0300 (0:00:00.405)       0:00:00.405 ***** 
2026-12-24T22:09:13.5862098Z 
2026-12-24T22:09:13.5863398Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-24T22:09:13.5863637Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:13.5924577Z Thursday 24 December 2026  19:09:13 -0300 (0:00:00.625)       0:00:01.031 ***** 
2026-12-24T22:09:14.1726329Z 
2026-12-24T22:09:14.1727442Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-24T22:09:14.1727680Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:14.1762851Z Thursday 24 December 2026  19:09:14 -0300 (0:00:00.583)       0:00:01.615 ***** 
2026-12-24T22:09:14.2270247Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T22:09:14.2320306Z Thursday 24 December 2026  19:09:14 -0300 (0:00:00.055)       0:00:01.670 ***** 
2026-12-24T22:09:14.2919254Z 
2026-12-24T22:09:14.2920642Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T22:09:14.2920885Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:14.2973840Z Thursday 24 December 2026  19:09:14 -0300 (0:00:00.065)       0:00:01.736 ***** 
2026-12-24T22:09:14.8946818Z 
2026-12-24T22:09:14.8948345Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-24T22:09:14.8948586Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:14.8986222Z Thursday 24 December 2026  19:09:14 -0300 (0:00:00.601)       0:00:02.337 ***** 
2026-12-24T22:09:14.9435169Z Thursday 24 December 2026  19:09:14 -0300 (0:00:00.044)       0:00:02.382 ***** 
2026-12-24T22:09:15.0069611Z 
2026-12-24T22:09:15.0071024Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T22:09:15.0072072Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:15.0124318Z Thursday 24 December 2026  19:09:15 -0300 (0:00:00.069)       0:00:02.451 ***** 
2026-12-24T22:09:19.0652076Z 
2026-12-24T22:09:19.0653200Z TASK [nfs : execute montagem script] *******************************************
2026-12-24T22:09:19.0654064Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:19.0696498Z Thursday 24 December 2026  19:09:19 -0300 (0:00:04.057)       0:00:06.508 ***** 
2026-12-24T22:09:19.1186264Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.048)       0:00:06.557 ***** 
2026-12-24T22:09:19.1816028Z 
2026-12-24T22:09:19.1816633Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-24T22:09:19.1816814Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:19.1852591Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.066)       0:00:06.624 ***** 
2026-12-24T22:09:19.2336051Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.047)       0:00:06.672 ***** 
2026-12-24T22:09:19.2818825Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.048)       0:00:06.720 ***** 
2026-12-24T22:09:19.3456826Z 
2026-12-24T22:09:19.3457721Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-24T22:09:19.3457925Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:19.3492648Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.067)       0:00:06.788 ***** 
2026-12-24T22:09:19.3996537Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.050)       0:00:06.838 ***** 
2026-12-24T22:09:19.4603695Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T22:09:19.4670533Z Thursday 24 December 2026  19:09:19 -0300 (0:00:00.067)       0:00:06.905 ***** 
2026-12-24T22:09:23.5268934Z 
2026-12-24T22:09:23.5322036Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-24T22:09:23.5322306Z [DEPRECATION WARNING]: Distribution rhel 9.3 on host 
2026-12-24T22:09:23.5322776Z caddeapllx1958.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-24T22:09:23.5322972Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-24T22:09:23.5323167Z releases. A future Ansible release will default to using the discovered 
2026-12-24T22:09:23.5323356Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-24T22:09:23.5324071Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-24T22:09:23.5324263Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-24T22:09:23.5324450Z setting deprecation_warnings=False in ansible.cfg.
2026-12-24T22:09:23.5324613Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:23.5324910Z Thursday 24 December 2026  19:09:23 -0300 (0:00:04.064)       0:00:10.970 ***** 
2026-12-24T22:09:23.8391057Z 
2026-12-24T22:09:23.8392178Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-24T22:09:23.8392378Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:23.8392553Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-24T22:09:23.8393409Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-24T22:09:23.8394015Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-24T22:09:23.8394390Z in ansible.cfg to get rid of this message.
2026-12-24T22:09:23.8431095Z Thursday 24 December 2026  19:09:23 -0300 (0:00:00.311)       0:00:11.281 ***** 
2026-12-24T22:09:23.8878683Z Thursday 24 December 2026  19:09:23 -0300 (0:00:00.044)       0:00:11.326 ***** 
2026-12-24T22:09:24.1989254Z 
2026-12-24T22:09:24.1990007Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-24T22:09:24.1990196Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:24.2031439Z Thursday 24 December 2026  19:09:24 -0300 (0:00:00.315)       0:00:11.642 ***** 
2026-12-24T22:09:24.2492027Z Thursday 24 December 2026  19:09:24 -0300 (0:00:00.045)       0:00:11.687 ***** 
2026-12-24T22:09:24.5342510Z 
2026-12-24T22:09:24.5343264Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-24T22:09:24.5343460Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:24.5380021Z Thursday 24 December 2026  19:09:24 -0300 (0:00:00.289)       0:00:11.976 ***** 
2026-12-24T22:09:24.8245491Z 
2026-12-24T22:09:24.8246224Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-24T22:09:24.8246433Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:24.8293257Z Thursday 24 December 2026  19:09:24 -0300 (0:00:00.291)       0:00:12.268 ***** 
2026-12-24T22:09:25.8747250Z 
2026-12-24T22:09:25.8747976Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-24T22:09:25.8748213Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:25.8798426Z Thursday 24 December 2026  19:09:25 -0300 (0:00:01.050)       0:00:13.318 ***** 
2026-12-24T22:09:26.2066266Z 
2026-12-24T22:09:26.2066992Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-24T22:09:26.2067248Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:26.2106481Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.330)       0:00:13.649 ***** 
2026-12-24T22:09:26.5366220Z 
2026-12-24T22:09:26.5366796Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-24T22:09:26.5367078Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:26.5408455Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.330)       0:00:13.979 ***** 
2026-12-24T22:09:26.6196428Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T22:09:26.6268549Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T22:09:26.6349748Z included: /opt/ads-agent/_work/r20106/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1958.agil.nprd.caixa.gov.br
2026-12-24T22:09:26.6455503Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.104)       0:00:14.084 ***** 
2026-12-24T22:09:26.7054432Z 
2026-12-24T22:09:26.7055777Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T22:09:26.7056504Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:26.7090241Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.063)       0:00:14.147 ***** 
2026-12-24T22:09:26.7553680Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.046)       0:00:14.193 ***** 
2026-12-24T22:09:26.8234595Z 
2026-12-24T22:09:26.8235235Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T22:09:26.8235425Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:26.8235611Z     "changed": false, 
2026-12-24T22:09:26.8235747Z     "msg": "All assertions passed"
2026-12-24T22:09:26.8235865Z }
2026-12-24T22:09:26.8275195Z Thursday 24 December 2026  19:09:26 -0300 (0:00:00.072)       0:00:14.266 ***** 
2026-12-24T22:09:27.3367566Z 
2026-12-24T22:09:27.3368291Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T22:09:27.3368533Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:27.3408196Z Thursday 24 December 2026  19:09:27 -0300 (0:00:00.513)       0:00:14.779 ***** 
2026-12-24T22:09:27.4023875Z 
2026-12-24T22:09:27.4024787Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T22:09:27.4025085Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:27.4027444Z     "changed": false, 
2026-12-24T22:09:27.4027669Z     "msg": "All assertions passed"
2026-12-24T22:09:27.4027848Z }
2026-12-24T22:09:27.4063225Z Thursday 24 December 2026  19:09:27 -0300 (0:00:00.065)       0:00:14.844 ***** 
2026-12-24T22:09:31.7614034Z 
2026-12-24T22:09:31.7614633Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T22:09:31.7614820Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:31.7650848Z Thursday 24 December 2026  19:09:31 -0300 (0:00:04.358)       0:00:19.203 ***** 
2026-12-24T22:09:31.8331842Z 
2026-12-24T22:09:31.8332967Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T22:09:31.8333334Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:31.8333563Z     "changed": false, 
2026-12-24T22:09:31.8333777Z     "msg": "All assertions passed"
2026-12-24T22:09:31.8333967Z }
2026-12-24T22:09:31.8371769Z Thursday 24 December 2026  19:09:31 -0300 (0:00:00.071)       0:00:19.275 ***** 
2026-12-24T22:09:32.3199679Z 
2026-12-24T22:09:32.3200499Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T22:09:32.3200813Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:32.3252442Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.487)       0:00:19.763 ***** 
2026-12-24T22:09:32.6340434Z 
2026-12-24T22:09:32.6341482Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T22:09:32.6341823Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:32.6398708Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.314)       0:00:20.078 ***** 
2026-12-24T22:09:32.6995020Z 
2026-12-24T22:09:32.6996057Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T22:09:32.6996382Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:32.6996603Z     "changed": false, 
2026-12-24T22:09:32.6997046Z     "msg": "Montagem processada: nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs4   rw,relatime,sync,vers=4.2,rsize=1047672,wsize=1047532,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=10.188.254.127,local_lock=none,addr=10.188.5.112 (alterou neste run=True)"
2026-12-24T22:09:32.6997473Z }
2026-12-24T22:09:32.7030312Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.063)       0:00:20.141 ***** 
2026-12-24T22:09:32.7634179Z 
2026-12-24T22:09:32.7634880Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T22:09:32.7635161Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:32.7670153Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.063)       0:00:20.205 ***** 
2026-12-24T22:09:32.8121213Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.044)       0:00:20.250 ***** 
2026-12-24T22:09:32.8786222Z 
2026-12-24T22:09:32.8786893Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T22:09:32.8787139Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:32.8787325Z     "changed": false, 
2026-12-24T22:09:32.8787523Z     "msg": "All assertions passed"
2026-12-24T22:09:32.8787721Z }
2026-12-24T22:09:32.8840307Z Thursday 24 December 2026  19:09:32 -0300 (0:00:00.071)       0:00:20.322 ***** 
2026-12-24T22:09:33.1873600Z 
2026-12-24T22:09:33.1874189Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T22:09:33.1874376Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:33.1914400Z Thursday 24 December 2026  19:09:33 -0300 (0:00:00.307)       0:00:20.630 ***** 
2026-12-24T22:09:33.2525197Z 
2026-12-24T22:09:33.2525948Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T22:09:33.2526262Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:33.2526501Z     "changed": false, 
2026-12-24T22:09:33.2526711Z     "msg": "All assertions passed"
2026-12-24T22:09:33.2526891Z }
2026-12-24T22:09:33.2561014Z Thursday 24 December 2026  19:09:33 -0300 (0:00:00.064)       0:00:20.694 ***** 
2026-12-24T22:09:37.1276921Z 
2026-12-24T22:09:37.1278643Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T22:09:37.1279183Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:37.1320932Z Thursday 24 December 2026  19:09:37 -0300 (0:00:03.875)       0:00:24.570 ***** 
2026-12-24T22:09:37.1972738Z 
2026-12-24T22:09:37.1973519Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T22:09:37.1973829Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:37.1974048Z     "changed": false, 
2026-12-24T22:09:37.1974266Z     "msg": "All assertions passed"
2026-12-24T22:09:37.1974442Z }
2026-12-24T22:09:37.2014101Z Thursday 24 December 2026  19:09:37 -0300 (0:00:00.069)       0:00:24.639 ***** 
2026-12-24T22:09:37.5078125Z 
2026-12-24T22:09:37.5078850Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T22:09:37.5079157Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:37.5137452Z Thursday 24 December 2026  19:09:37 -0300 (0:00:00.312)       0:00:24.952 ***** 
2026-12-24T22:09:37.8336035Z 
2026-12-24T22:09:37.8336806Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T22:09:37.8337132Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:37.8380670Z Thursday 24 December 2026  19:09:37 -0300 (0:00:00.324)       0:00:25.276 ***** 
2026-12-24T22:09:37.8979664Z 
2026-12-24T22:09:37.8980729Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T22:09:37.8981042Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:37.8981261Z     "changed": false, 
2026-12-24T22:09:37.8982027Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM /sistemas/sipdm nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.108 (alterou neste run=False)"
2026-12-24T22:09:37.8982449Z }
2026-12-24T22:09:37.9016938Z Thursday 24 December 2026  19:09:37 -0300 (0:00:00.063)       0:00:25.340 ***** 
2026-12-24T22:09:37.9626455Z 
2026-12-24T22:09:37.9627237Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T22:09:37.9627534Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:37.9672257Z Thursday 24 December 2026  19:09:37 -0300 (0:00:00.065)       0:00:25.405 ***** 
2026-12-24T22:09:38.0137927Z Thursday 24 December 2026  19:09:38 -0300 (0:00:00.046)       0:00:25.451 ***** 
2026-12-24T22:09:38.0804299Z 
2026-12-24T22:09:38.0805005Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T22:09:38.0805795Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:38.0805988Z     "changed": false, 
2026-12-24T22:09:38.0806151Z     "msg": "All assertions passed"
2026-12-24T22:09:38.0806292Z }
2026-12-24T22:09:38.0843412Z Thursday 24 December 2026  19:09:38 -0300 (0:00:00.071)       0:00:25.523 ***** 
2026-12-24T22:09:38.3824547Z 
2026-12-24T22:09:38.3825453Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T22:09:38.3825777Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:38.3872851Z Thursday 24 December 2026  19:09:38 -0300 (0:00:00.302)       0:00:25.825 ***** 
2026-12-24T22:09:38.4495219Z 
2026-12-24T22:09:38.4495987Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T22:09:38.4496267Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:38.4496921Z     "changed": false, 
2026-12-24T22:09:38.4497208Z     "msg": "All assertions passed"
2026-12-24T22:09:38.4497430Z }
2026-12-24T22:09:38.4533037Z Thursday 24 December 2026  19:09:38 -0300 (0:00:00.066)       0:00:25.891 ***** 
2026-12-24T22:09:42.3361224Z 
2026-12-24T22:09:42.3361858Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T22:09:42.3362187Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:42.3405311Z Thursday 24 December 2026  19:09:42 -0300 (0:00:03.887)       0:00:29.779 ***** 
2026-12-24T22:09:42.4074465Z 
2026-12-24T22:09:42.4075575Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T22:09:42.4075894Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:42.4076100Z     "changed": false, 
2026-12-24T22:09:42.4076365Z     "msg": "All assertions passed"
2026-12-24T22:09:42.4076766Z }
2026-12-24T22:09:42.4123118Z Thursday 24 December 2026  19:09:42 -0300 (0:00:00.071)       0:00:29.850 ***** 
2026-12-24T22:09:42.7149699Z 
2026-12-24T22:09:42.7150331Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T22:09:42.7150579Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:42.7187603Z Thursday 24 December 2026  19:09:42 -0300 (0:00:00.306)       0:00:30.157 ***** 
2026-12-24T22:09:43.0470783Z 
2026-12-24T22:09:43.0473044Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T22:09:43.0473247Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:43.0528304Z Thursday 24 December 2026  19:09:43 -0300 (0:00:00.333)       0:00:30.491 ***** 
2026-12-24T22:09:43.1163826Z 
2026-12-24T22:09:43.1164808Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T22:09:43.1165004Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:43.1165158Z     "changed": false, 
2026-12-24T22:09:43.1165467Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW /NFS/PARCEIROS/SIPDM nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.109 (alterou neste run=False)"
2026-12-24T22:09:43.1165780Z }
2026-12-24T22:09:43.1228069Z Thursday 24 December 2026  19:09:43 -0300 (0:00:00.069)       0:00:30.561 ***** 
2026-12-24T22:09:43.7124556Z 
2026-12-24T22:09:43.7125336Z TASK [nfs : Exportar volumes NFS normalizados para o deploy Podman] ************
2026-12-24T22:09:43.7125640Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:43.7183168Z Thursday 24 December 2026  19:09:43 -0300 (0:00:00.595)       0:00:31.156 ***** 
2026-12-24T22:09:43.7643359Z Thursday 24 December 2026  19:09:43 -0300 (0:00:00.045)       0:00:31.202 ***** 
2026-12-24T22:09:54.7545140Z 
2026-12-24T22:09:54.7546335Z RUNNING HANDLER [nfs : Restart networker] **************************************
2026-12-24T22:09:54.7546700Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:54.7589827Z 
2026-12-24T22:09:54.7590498Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7620250Z 
2026-12-24T22:09:54.7620737Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-24T22:09:54.7652199Z 
2026-12-24T22:09:54.7652623Z PLAY [Copiando modules adicionais] *********************************************
2026-12-24T22:09:54.7693049Z 
2026-12-24T22:09:54.7693562Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7737688Z 
2026-12-24T22:09:54.7739380Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7768689Z 
2026-12-24T22:09:54.7769092Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7804379Z 
2026-12-24T22:09:54.7804803Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7831811Z 
2026-12-24T22:09:54.7832262Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.7857419Z 
2026-12-24T22:09:54.7857666Z PLAY [local] *******************************************************************
2026-12-24T22:09:54.7885891Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-24T22:09:54.7888968Z 
2026-12-24T22:09:54.7889165Z PLAY [instance_restart] ********************************************************
2026-12-24T22:09:54.7889671Z skipping: no hosts matched
2026-12-24T22:09:54.7892508Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-24T22:09:54.7895622Z 
2026-12-24T22:09:54.7895873Z PLAY [machine_reboot] **********************************************************
2026-12-24T22:09:54.7896036Z skipping: no hosts matched
2026-12-24T22:09:54.7903240Z 
2026-12-24T22:09:54.7903505Z PLAY [local] *******************************************************************
2026-12-24T22:09:54.7930226Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-24T22:09:54.7933304Z 
2026-12-24T22:09:54.7933791Z PLAY [instance_stop] ***********************************************************
2026-12-24T22:09:54.7934059Z skipping: no hosts matched
2026-12-24T22:09:54.7936809Z 
2026-12-24T22:09:54.7937073Z PLAY [machine_reboot] **********************************************************
2026-12-24T22:09:54.7937336Z skipping: no hosts matched
2026-12-24T22:09:54.7944425Z 
2026-12-24T22:09:54.7944817Z PLAY [local] *******************************************************************
2026-12-24T22:09:54.7972031Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-24T22:09:54.7975351Z 
2026-12-24T22:09:54.7975903Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-24T22:09:54.7976216Z skipping: no hosts matched
2026-12-24T22:09:54.7982093Z 
2026-12-24T22:09:54.7982342Z PLAY [local] *******************************************************************
2026-12-24T22:09:54.8010108Z 
2026-12-24T22:09:54.8010596Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-24T22:09:54.8010881Z skipping: no hosts matched
2026-12-24T22:09:54.8020348Z 
2026-12-24T22:09:54.8020692Z PLAY [Configura TSM] ***********************************************************
2026-12-24T22:09:54.8047682Z 
2026-12-24T22:09:54.8048235Z PLAY [jboss] *******************************************************************
2026-12-24T22:09:54.8090040Z Thursday 24 December 2026  19:09:54 -0300 (0:00:11.044)       0:00:42.247 ***** 
2026-12-24T22:09:54.8688046Z 
2026-12-24T22:09:54.8689091Z TASK [Cria variável build_repository_name] *************************************
2026-12-24T22:09:54.8689277Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:54.8722801Z Thursday 24 December 2026  19:09:54 -0300 (0:00:00.063)       0:00:42.310 ***** 
2026-12-24T22:09:54.9314068Z 
2026-12-24T22:09:54.9315033Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T22:09:54.9315324Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:54.9437981Z Thursday 24 December 2026  19:09:54 -0300 (0:00:00.071)       0:00:42.382 ***** 
2026-12-24T22:09:55.4693140Z 
2026-12-24T22:09:55.4693921Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-24T22:09:55.4694225Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config)
2026-12-24T22:09:55.8701517Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/so)
2026-12-24T22:09:55.8760286Z Thursday 24 December 2026  19:09:55 -0300 (0:00:00.932)       0:00:43.314 ***** 
2026-12-24T22:09:56.4359862Z 
2026-12-24T22:09:56.4360452Z TASK [Altera arquivo /etc/hosts] ***********************************************
2026-12-24T22:09:56.4368542Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config', u'stat': {u'charset': u'utf-8', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1798150149.986932, u'block_size': 4096, u'inode': 264268265, u'isgid': False, u'size': 58, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'18446744072271376964', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 8, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/etc/hosts-des', u'xusr': False, u'atime': 1798150149.986932, u'isdir': False, u'ctime': 1798150149.986932, u'isblk': False, u'checksum': u'edc597bfc7d21a9f4123d655fcd8fe1978d44f73', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r20106/a/_SIPDM-batch-config/etc/hosts-des', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-24T22:09:56.4497195Z 
2026-12-24T22:09:56.4498280Z PLAY [Configura Control-M] *****************************************************
2026-12-24T22:09:56.4556752Z Thursday 24 December 2026  19:09:56 -0300 (0:00:00.579)       0:00:43.894 ***** 
2026-12-24T22:09:58.2142097Z 
2026-12-24T22:09:58.2143038Z TASK [Gathering Facts] *********************************************************
2026-12-24T22:09:58.2143294Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:58.2404390Z Thursday 24 December 2026  19:09:58 -0300 (0:00:01.784)       0:00:45.678 ***** 
2026-12-24T22:09:58.5528147Z 
2026-12-24T22:09:58.5528744Z TASK [stat] ********************************************************************
2026-12-24T22:09:58.5528928Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:58.5720686Z Thursday 24 December 2026  19:09:58 -0300 (0:00:00.331)       0:00:46.010 ***** 
2026-12-24T22:09:58.6344660Z 
2026-12-24T22:09:58.6345152Z TASK [assert] ******************************************************************
2026-12-24T22:09:58.6345346Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br] => {
2026-12-24T22:09:58.6345503Z     "changed": false, 
2026-12-24T22:09:58.6345643Z     "msg": "All assertions passed"
2026-12-24T22:09:58.6349369Z }
2026-12-24T22:09:58.6530864Z Thursday 24 December 2026  19:09:58 -0300 (0:00:00.080)       0:00:46.091 ***** 
2026-12-24T22:09:58.7312954Z 
2026-12-24T22:09:58.7313992Z TASK [control_m : Cria variável ansible] ***************************************
2026-12-24T22:09:58.7314458Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:58.7584790Z Thursday 24 December 2026  19:09:58 -0300 (0:00:00.105)       0:00:46.196 ***** 
2026-12-24T22:09:59.5960278Z 
2026-12-24T22:09:59.5960934Z TASK [control_m : Copiando arquivo de certificado] *****************************
2026-12-24T22:09:59.5961125Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:09:59.6254057Z Thursday 24 December 2026  19:09:59 -0300 (0:00:00.866)       0:00:47.063 ***** 
2026-12-24T22:09:59.9758609Z 
2026-12-24T22:09:59.9760065Z TASK [control_m : Executando add-user.sh] **************************************
2026-12-24T22:09:59.9760359Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:00.0035647Z Thursday 24 December 2026  19:10:00 -0300 (0:00:00.378)       0:00:47.442 ***** 
2026-12-24T22:10:00.5056883Z 
2026-12-24T22:10:00.5058264Z TASK [control_m : Removendo add-user.sh] ***************************************
2026-12-24T22:10:00.5058616Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:00.5294856Z Thursday 24 December 2026  19:10:00 -0300 (0:00:00.525)       0:00:47.967 ***** 
2026-12-24T22:10:00.9176702Z 
2026-12-24T22:10:00.9177550Z TASK [control_m : Criacao diretorio /producao/carga] ***************************
2026-12-24T22:10:00.9177858Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:00.9412940Z Thursday 24 December 2026  19:10:00 -0300 (0:00:00.411)       0:00:48.379 ***** 
2026-12-24T22:10:01.2575962Z 
2026-12-24T22:10:01.2576777Z TASK [control_m : Criacao diretorio /producao/suporte] *************************
2026-12-24T22:10:01.2576969Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:01.2771693Z Thursday 24 December 2026  19:10:01 -0300 (0:00:00.335)       0:00:48.715 ***** 
2026-12-24T22:10:01.9966956Z 
2026-12-24T22:10:01.9967632Z TASK [control_m : Garante bash_profile] ****************************************
2026-12-24T22:10:01.9968696Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:02.0143302Z Thursday 24 December 2026  19:10:02 -0300 (0:00:00.737)       0:00:49.452 ***** 
2026-12-24T22:10:02.3248331Z 
2026-12-24T22:10:02.3249408Z TASK [control_m : Cria Diretório de Scripts] ***********************************
2026-12-24T22:10:02.3249765Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:02.3425553Z Thursday 24 December 2026  19:10:02 -0300 (0:00:00.328)       0:00:49.781 ***** 
2026-12-24T22:10:10.6478683Z 
2026-12-24T22:10:10.6479770Z TASK [control_m : Copia Scripts] ***********************************************
2026-12-24T22:10:10.6480001Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:10.6677999Z Thursday 24 December 2026  19:10:10 -0300 (0:00:08.325)       0:00:58.106 ***** 
2026-12-24T22:10:10.9751477Z 
2026-12-24T22:10:10.9752480Z TASK [control_m : Verifica se o arquivo /producao//configuration/custom.sh existe] ***
2026-12-24T22:10:10.9752826Z ok: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:10.9923602Z Thursday 24 December 2026  19:10:10 -0300 (0:00:00.324)       0:00:58.430 ***** 
2026-12-24T22:10:11.0578405Z Thursday 24 December 2026  19:10:11 -0300 (0:00:00.065)       0:00:58.496 ***** 
2026-12-24T22:10:11.9241053Z 
2026-12-24T22:10:11.9242356Z TASK [control_m : Configuração Control-M] **************************************
2026-12-24T22:10:11.9242583Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:11.9411195Z Thursday 24 December 2026  19:10:11 -0300 (0:00:00.883)       0:00:59.379 ***** 
2026-12-24T22:10:38.2944015Z 
2026-12-24T22:10:38.2944731Z TASK [control_m : Restart ControlM] ********************************************
2026-12-24T22:10:38.2944997Z changed: [caddeapllx1958.agil.nprd.caixa.gov.br]
2026-12-24T22:10:38.2996874Z 
2026-12-24T22:10:38.2997565Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3050058Z 
2026-12-24T22:10:38.3050673Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3109110Z 
2026-12-24T22:10:38.3109726Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3157151Z 
2026-12-24T22:10:38.3157854Z PLAY [localhost] ***************************************************************
2026-12-24T22:10:38.3186575Z 
2026-12-24T22:10:38.3187055Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3240260Z 
2026-12-24T22:10:38.3240790Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3269648Z 
2026-12-24T22:10:38.3271428Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3301006Z 
2026-12-24T22:10:38.3302867Z PLAY [localhost] ***************************************************************
2026-12-24T22:10:38.3337514Z 
2026-12-24T22:10:38.3337885Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3419687Z 
2026-12-24T22:10:38.3420253Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3474510Z 
2026-12-24T22:10:38.3475094Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3540103Z 
2026-12-24T22:10:38.3540971Z PLAY [jboss] *******************************************************************
2026-12-24T22:10:38.3596892Z 
2026-12-24T22:10:38.3597450Z PLAY RECAP *********************************************************************
2026-12-24T22:10:38.3597704Z caddeapllx1958.agil.nprd.caixa.gov.br : ok=69   changed=12   unreachable=0    failed=0    skipped=12   rescued=0    ignored=0   
2026-12-24T22:10:38.3597808Z 
2026-12-24T22:10:38.3598311Z Thursday 24 December 2026  19:10:38 -0300 (0:00:26.418)       0:01:25.798 ***** 
2026-12-24T22:10:38.3598820Z =============================================================================== 
2026-12-24T22:10:38.3599804Z control_m : Restart ControlM ------------------------------------------- 26.42s
2026-12-24T22:10:38.3600720Z nfs : Restart networker ------------------------------------------------ 11.04s
2026-12-24T22:10:38.3601187Z control_m : Copia Scripts ----------------------------------------------- 8.33s
2026-12-24T22:10:38.3601577Z nfs : Montando volume remoto -------------------------------------------- 4.36s
2026-12-24T22:10:38.3602228Z nfs : Instalando o NFS Client ------------------------------------------- 4.06s
2026-12-24T22:10:38.3602735Z nfs : execute montagem script ------------------------------------------- 4.06s
2026-12-24T22:10:38.3603133Z nfs : Montando volume remoto -------------------------------------------- 3.89s
2026-12-24T22:10:38.3603526Z nfs : Montando volume remoto -------------------------------------------- 3.88s
2026-12-24T22:10:38.3603934Z Gathering Facts --------------------------------------------------------- 1.78s
2026-12-24T22:10:38.3604333Z nfs : Networker | Ensure networker started ------------------------------ 1.05s
2026-12-24T22:10:38.3604751Z Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe --- 0.93s
2026-12-24T22:10:38.3605734Z control_m : Configuração Control-M -------------------------------------- 0.88s
2026-12-24T22:10:38.3606152Z control_m : Copiando arquivo de certificado ----------------------------- 0.87s
2026-12-24T22:10:38.3606547Z control_m : Garante bash_profile ---------------------------------------- 0.74s
2026-12-24T22:10:38.3606937Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.63s
2026-12-24T22:10:38.3607418Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.60s
2026-12-24T22:10:38.3607851Z nfs : Exportar volumes NFS normalizados para o deploy Podman ------------ 0.60s
2026-12-24T22:10:38.3608280Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.58s
2026-12-24T22:10:38.3608690Z Altera arquivo /etc/hosts ----------------------------------------------- 0.58s
2026-12-24T22:10:38.3609081Z control_m : Removendo add-user.sh --------------------------------------- 0.53s
2026-12-24T22:10:38.3609374Z Playbook run took 0 days, 0 hours, 1 minutes, 25 seconds
2026-12-24T22:10:38.4450473Z ##[section]Finishing: Configura Control-M
