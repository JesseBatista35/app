2026-12-24T14:49:44.4978132Z ##[section]Starting: Deploy Config no JBOSS
2026-12-24T14:49:44.4981753Z ==============================================================================
2026-12-24T14:49:44.4981841Z Task         : Bash
2026-12-24T14:49:44.4981904Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T14:49:44.4981978Z Version      : 3.227.0
2026-12-24T14:49:44.4982042Z Author       : Microsoft Corporation
2026-12-24T14:49:44.4982101Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T14:49:44.4982183Z ==============================================================================
2026-12-24T14:49:45.5672372Z Generating script.
2026-12-24T14:49:45.5685531Z ========================== Starting Command Output ===========================
2026-12-24T14:49:45.5693248Z [command]/bin/bash /opt/ads-agent/_work/_temp/689d1cca-464c-479e-9b5f-f36862b3ff7d.sh
2026-12-24T14:49:45.5805625Z /opt/ads-agent/_work/_temp/689d1cca-464c-479e-9b5f-f36862b3ff7d.sh: line 2: quantidade_vm: comando não encontrado
2026-12-24T14:49:45.5828975Z /opt/ads-agent/_work/_temp/689d1cca-464c-479e-9b5f-f36862b3ff7d.sh: line 2: USE_WMQ: comando não encontrado
2026-12-24T14:49:47.9657694Z 
2026-12-24T14:49:47.9658602Z PLAY [local] *******************************************************************
2026-12-24T14:49:48.0173055Z 
2026-12-24T14:49:48.0173698Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T14:49:48.2135189Z 
2026-12-24T14:49:48.2135710Z PLAY [local] *******************************************************************
2026-12-24T14:49:48.2174344Z 
2026-12-24T14:49:48.2174835Z PLAY [Verificando serviços] ****************************************************
2026-12-24T14:49:48.2276101Z 
2026-12-24T14:49:48.2276388Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T14:49:48.2308891Z [WARNING]: Found variable using reserved name: when
2026-12-24T14:49:48.2325507Z 
2026-12-24T14:49:48.2325720Z PLAY [jboss] *******************************************************************
2026-12-24T14:49:48.2404488Z 
2026-12-24T14:49:48.2404718Z PLAY [Stack Jboss] *************************************************************
2026-12-24T14:49:48.2651244Z Thursday 24 December 2026  11:49:48 -0300 (0:00:00.360)       0:00:00.360 ***** 
2026-12-24T14:49:48.7339914Z 
2026-12-24T14:49:48.7340863Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T14:49:48.7342934Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-24T14:49:48.7343592Z caddeapllx1501.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-24T14:49:48.7343797Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-24T14:49:48.7343995Z releases. A future Ansible release will default to using the discovered 
2026-12-24T14:49:48.7344177Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-24T14:49:48.7344381Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-24T14:49:48.7344563Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-24T14:49:48.7344726Z setting deprecation_warnings=False in ansible.cfg.
2026-12-24T14:49:48.7347200Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:48.7378760Z 
2026-12-24T14:49:48.7378932Z PLAY [jboss] *******************************************************************
2026-12-24T14:49:48.7465700Z Thursday 24 December 2026  11:49:48 -0300 (0:00:00.481)       0:00:00.841 ***** 
2026-12-24T14:49:49.2032175Z 
2026-12-24T14:49:49.2032686Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-24T14:49:49.2032873Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:49.2090764Z Thursday 24 December 2026  11:49:49 -0300 (0:00:00.462)       0:00:01.304 ***** 
2026-12-24T14:49:49.7590485Z 
2026-12-24T14:49:49.7591130Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-24T14:49:49.7591663Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:49.7625053Z Thursday 24 December 2026  11:49:49 -0300 (0:00:00.553)       0:00:01.857 ***** 
2026-12-24T14:49:49.8112787Z included: /opt/ads-agent/_work/r14289/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-24T14:49:49.8162005Z Thursday 24 December 2026  11:49:49 -0300 (0:00:00.053)       0:00:01.911 ***** 
2026-12-24T14:49:49.8757506Z 
2026-12-24T14:49:49.8758709Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T14:49:49.8759567Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:49.8810303Z Thursday 24 December 2026  11:49:49 -0300 (0:00:00.064)       0:00:01.976 ***** 
2026-12-24T14:49:50.4189786Z 
2026-12-24T14:49:50.4191156Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-24T14:49:50.4191706Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:50.4227038Z Thursday 24 December 2026  11:49:50 -0300 (0:00:00.541)       0:00:02.517 ***** 
2026-12-24T14:49:50.4657235Z Thursday 24 December 2026  11:49:50 -0300 (0:00:00.042)       0:00:02.560 ***** 
2026-12-24T14:49:50.5269650Z 
2026-12-24T14:49:50.5270314Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-24T14:49:50.5270506Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:50.5321967Z Thursday 24 December 2026  11:49:50 -0300 (0:00:00.066)       0:00:02.627 ***** 
2026-12-24T14:49:54.0654875Z 
2026-12-24T14:49:54.0655400Z TASK [nfs : execute montagem script] *******************************************
2026-12-24T14:49:54.0655594Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:54.0689104Z Thursday 24 December 2026  11:49:54 -0300 (0:00:03.536)       0:00:06.164 ***** 
2026-12-24T14:49:54.1158879Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.046)       0:00:06.210 ***** 
2026-12-24T14:49:54.1763968Z 
2026-12-24T14:49:54.1764435Z TASK [nfs : Normalize NFS keys] ************************************************
2026-12-24T14:49:54.1764664Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:54.1797281Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.063)       0:00:06.274 ***** 
2026-12-24T14:49:54.2250732Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.045)       0:00:06.320 ***** 
2026-12-24T14:49:54.2708952Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.045)       0:00:06.365 ***** 
2026-12-24T14:49:54.3313373Z 
2026-12-24T14:49:54.3314344Z TASK [nfs : Parse JSON data from structured value] *****************************
2026-12-24T14:49:54.3314577Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:54.3345363Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.063)       0:00:06.429 ***** 
2026-12-24T14:49:54.3803644Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.045)       0:00:06.475 ***** 
2026-12-24T14:49:54.4366444Z included: /opt/ads-agent/_work/r14289/a/esteira-jboss-vm-v2/roles/nfs/tasks/prepare_networker.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-24T14:49:54.4445049Z Thursday 24 December 2026  11:49:54 -0300 (0:00:00.064)       0:00:06.539 ***** 
2026-12-24T14:49:58.1013580Z 
2026-12-24T14:49:58.1014116Z TASK [nfs : Instalando o NFS Client] *******************************************
2026-12-24T14:49:58.1014310Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:58.1054705Z Thursday 24 December 2026  11:49:58 -0300 (0:00:03.660)       0:00:10.200 ***** 
2026-12-24T14:49:58.3755020Z 
2026-12-24T14:49:58.3755623Z TASK [nfs : Verificar lgtoclnt] ************************************************
2026-12-24T14:49:58.3755826Z [WARNING]: Consider using the yum, dnf or zypper module rather than running
2026-12-24T14:49:58.3756197Z 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient
2026-12-24T14:49:58.3756434Z you can add 'warn: false' to this command task or set 'command_warnings=False'
2026-12-24T14:49:58.3756702Z in ansible.cfg to get rid of this message.
2026-12-24T14:49:58.3756867Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:58.3793381Z Thursday 24 December 2026  11:49:58 -0300 (0:00:00.273)       0:00:10.474 ***** 
2026-12-24T14:49:58.4232913Z Thursday 24 December 2026  11:49:58 -0300 (0:00:00.043)       0:00:10.518 ***** 
2026-12-24T14:49:58.6734599Z 
2026-12-24T14:49:58.6735074Z TASK [nfs : Verificar lgtonmda] ************************************************
2026-12-24T14:49:58.6737066Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:58.6772039Z Thursday 24 December 2026  11:49:58 -0300 (0:00:00.254)       0:00:10.772 ***** 
2026-12-24T14:49:58.7219877Z Thursday 24 December 2026  11:49:58 -0300 (0:00:00.044)       0:00:10.816 ***** 
2026-12-24T14:49:58.9680992Z 
2026-12-24T14:49:58.9681656Z TASK [nfs : Remove pacote jbcs-httpd] ******************************************
2026-12-24T14:49:58.9683491Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:58.9717428Z Thursday 24 December 2026  11:49:58 -0300 (0:00:00.249)       0:00:11.066 ***** 
2026-12-24T14:49:59.2149537Z 
2026-12-24T14:49:59.2149996Z TASK [nfs : Create a symbolic link] ********************************************
2026-12-24T14:49:59.2150184Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:49:59.2189895Z Thursday 24 December 2026  11:49:59 -0300 (0:00:00.247)       0:00:11.314 ***** 
2026-12-24T14:50:00.1313671Z 
2026-12-24T14:50:00.1314759Z TASK [nfs : Networker | Ensure networker started] ******************************
2026-12-24T14:50:00.1314991Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:00.1361721Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.917)       0:00:12.231 ***** 
2026-12-24T14:50:00.4006380Z 
2026-12-24T14:50:00.4007271Z TASK [nfs : Networker | Verificar portas configuradas] *************************
2026-12-24T14:50:00.4007552Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:00.4044549Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.268)       0:00:12.499 ***** 
2026-12-24T14:50:00.7004753Z 
2026-12-24T14:50:00.7005526Z TASK [nfs : Executar o comando abaixo para limitar as portas] ******************
2026-12-24T14:50:00.7005757Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:00.7040766Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.299)       0:00:12.799 ***** 
2026-12-24T14:50:00.7670266Z included: /opt/ads-agent/_work/r14289/a/esteira-jboss-vm-v2/roles/nfs/tasks/mount_nfs.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-24T14:50:00.7758601Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.071)       0:00:12.871 ***** 
2026-12-24T14:50:00.8332895Z 
2026-12-24T14:50:00.8333461Z TASK [nfs : Parse JSON data] ***************************************************
2026-12-24T14:50:00.8333651Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:00.8368974Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.060)       0:00:12.931 ***** 
2026-12-24T14:50:00.8798359Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.042)       0:00:12.974 ***** 
2026-12-24T14:50:00.9428033Z 
2026-12-24T14:50:00.9428452Z TASK [nfs : Verificando as variaveis] ******************************************
2026-12-24T14:50:00.9428969Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => {
2026-12-24T14:50:00.9429186Z     "changed": false, 
2026-12-24T14:50:00.9429323Z     "msg": "All assertions passed"
2026-12-24T14:50:00.9429435Z }
2026-12-24T14:50:00.9464813Z Thursday 24 December 2026  11:50:00 -0300 (0:00:00.066)       0:00:13.041 ***** 
2026-12-24T14:50:01.3544159Z 
2026-12-24T14:50:01.3544681Z TASK [nfs : Validando conectividade TCP com servidor NFS] **********************
2026-12-24T14:50:01.3544875Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:01.3581369Z Thursday 24 December 2026  11:50:01 -0300 (0:00:00.411)       0:00:13.453 ***** 
2026-12-24T14:50:01.4167937Z 
2026-12-24T14:50:01.4168394Z TASK [nfs : Falhar quando endpoint NFS estiver indisponivel] *******************
2026-12-24T14:50:01.4168905Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => {
2026-12-24T14:50:01.4169133Z     "changed": false, 
2026-12-24T14:50:01.4169790Z     "msg": "All assertions passed"
2026-12-24T14:50:01.4169905Z }
2026-12-24T14:50:01.4201970Z Thursday 24 December 2026  11:50:01 -0300 (0:00:00.062)       0:00:13.515 ***** 
2026-12-24T14:50:08.4614523Z 
2026-12-24T14:50:08.4615482Z TASK [nfs : Montando volume remoto] ********************************************
2026-12-24T14:50:08.4615706Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:08.4650651Z Thursday 24 December 2026  11:50:08 -0300 (0:00:07.044)       0:00:20.560 ***** 
2026-12-24T14:50:08.5241044Z 
2026-12-24T14:50:08.5241571Z TASK [nfs : Falhar quando montagem NFS retornar erro] **************************
2026-12-24T14:50:08.5244147Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => {
2026-12-24T14:50:08.5244355Z     "changed": false, 
2026-12-24T14:50:08.5244558Z     "msg": "All assertions passed"
2026-12-24T14:50:08.5244734Z }
2026-12-24T14:50:08.5278356Z Thursday 24 December 2026  11:50:08 -0300 (0:00:00.062)       0:00:20.622 ***** 
2026-12-24T14:50:08.9315081Z 
2026-12-24T14:50:08.9315665Z TASK [nfs : Validando montagem aplicada no path] *******************************
2026-12-24T14:50:08.9315980Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:08.9352143Z Thursday 24 December 2026  11:50:08 -0300 (0:00:00.407)       0:00:21.030 ***** 
2026-12-24T14:50:09.1859682Z 
2026-12-24T14:50:09.1860213Z TASK [nfs : Coletar detalhes da montagem validada] *****************************
2026-12-24T14:50:09.1860406Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:09.1898213Z Thursday 24 December 2026  11:50:09 -0300 (0:00:00.254)       0:00:21.284 ***** 
2026-12-24T14:50:09.2463612Z 
2026-12-24T14:50:09.2464662Z TASK [nfs : Exibir montagem processada nesta execução] *************************
2026-12-24T14:50:09.2465172Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => {
2026-12-24T14:50:09.2465335Z     "changed": false, 
2026-12-24T14:50:09.2465675Z     "msg": "Montagem processada: nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.235.191,local_lock=none,addr=192.168.224.109 (alterou neste run=False)"
2026-12-24T14:50:09.2466091Z }
2026-12-24T14:50:09.2520563Z Thursday 24 December 2026  11:50:09 -0300 (0:00:00.062)       0:00:21.347 ***** 
2026-12-24T14:50:09.7568516Z 
2026-12-24T14:50:09.7569055Z TASK [nfs : Exportar volumes NFS normalizados para o deploy Podman] ************
2026-12-24T14:50:09.7569257Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:09.7621939Z Thursday 24 December 2026  11:50:09 -0300 (0:00:00.510)       0:00:21.857 ***** 
2026-12-24T14:50:09.8046847Z Thursday 24 December 2026  11:50:09 -0300 (0:00:00.042)       0:00:21.899 ***** 
2026-12-24T14:50:20.6427655Z 
2026-12-24T14:50:20.6428201Z RUNNING HANDLER [nfs : Restart networker] **************************************
2026-12-24T14:50:20.6428402Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:20.6466218Z 
2026-12-24T14:50:20.6466622Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:20.6517928Z 
2026-12-24T14:50:20.6518353Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:20.6566176Z Thursday 24 December 2026  11:50:20 -0300 (0:00:10.851)       0:00:32.751 ***** 
2026-12-24T14:50:21.2796661Z 
2026-12-24T14:50:21.2797203Z TASK [Gathering Facts] *********************************************************
2026-12-24T14:50:21.2797385Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:21.2976549Z Thursday 24 December 2026  11:50:21 -0300 (0:00:00.641)       0:00:33.392 ***** 
2026-12-24T14:50:23.7750671Z 
2026-12-24T14:50:23.7751363Z TASK [Gerando fatos de servicos] ***********************************************
2026-12-24T14:50:23.7751608Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:23.8067608Z Thursday 24 December 2026  11:50:23 -0300 (0:00:02.508)       0:00:35.901 ***** 
2026-12-24T14:50:23.8682640Z 
2026-12-24T14:50:23.8683287Z TASK [Gerando lista de units jboss] ********************************************
2026-12-24T14:50:23.8683481Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:23.8948504Z Thursday 24 December 2026  11:50:23 -0300 (0:00:00.088)       0:00:35.989 ***** 
2026-12-24T14:50:23.9608740Z Thursday 24 December 2026  11:50:23 -0300 (0:00:00.065)       0:00:36.055 ***** 
2026-12-24T14:50:23.9732140Z 
2026-12-24T14:50:23.9732425Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-24T14:50:24.0012308Z Thursday 24 December 2026  11:50:23 -0300 (0:00:00.040)       0:00:36.096 ***** 
2026-12-24T14:50:24.0559485Z 
2026-12-24T14:50:24.0560099Z TASK [Cria variável build_repository_name] *************************************
2026-12-24T14:50:24.0560285Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:24.0835750Z Thursday 24 December 2026  11:50:24 -0300 (0:00:00.082)       0:00:36.178 ***** 
2026-12-24T14:50:24.1395617Z 
2026-12-24T14:50:24.1396053Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:24.1396221Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:24.1656602Z Thursday 24 December 2026  11:50:24 -0300 (0:00:00.082)       0:00:36.260 ***** 
2026-12-24T14:50:24.2214395Z 
2026-12-24T14:50:24.2214868Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:24.2215050Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:24.2542969Z Thursday 24 December 2026  11:50:24 -0300 (0:00:00.088)       0:00:36.349 ***** 
2026-12-24T14:50:24.8633033Z 
2026-12-24T14:50:24.8633685Z TASK [Create a symbolic link] **************************************************
2026-12-24T14:50:24.8634121Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:25.2338304Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:25.2666146Z Thursday 24 December 2026  11:50:25 -0300 (0:00:01.011)       0:00:37.360 ***** 
2026-12-24T14:50:25.7136416Z 
2026-12-24T14:50:25.7136794Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-24T14:50:25.7137636Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:26.0677823Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:26.0959822Z Thursday 24 December 2026  11:50:26 -0300 (0:00:00.830)       0:00:38.191 ***** 
2026-12-24T14:50:26.1834005Z included: /opt/ads-agent/_work/r14289/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_deployments_custom_block.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-24T14:50:26.2116720Z Thursday 24 December 2026  11:50:26 -0300 (0:00:00.115)       0:00:38.306 ***** 
2026-12-24T14:50:26.7874260Z 
2026-12-24T14:50:26.7874756Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-24T14:50:26.7874962Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:26.8194660Z Thursday 24 December 2026  11:50:26 -0300 (0:00:00.607)       0:00:38.914 ***** 
2026-12-24T14:50:26.8288157Z [WARNING]: The loop variable 'item' is already in use. You should set the
2026-12-24T14:50:26.8288413Z `loop_var` value in the `loop_control` option for the task to something else to
2026-12-24T14:50:26.8288594Z avoid variable collisions and unexpected behavior.
2026-12-24T14:50:26.8683740Z 
2026-12-24T14:50:26.8684365Z TASK [Mostra artefatos] ********************************************************
2026-12-24T14:50:26.8685125Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'9.3.3.0', u'group_id': u'br.gov.caixa.wmq.jmsra', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'}) => {
2026-12-24T14:50:26.8685580Z     "msg": "Artefato: wmq.jmsra - versao 9.3.3.0"
2026-12-24T14:50:26.8685792Z }
2026-12-24T14:50:26.8969262Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'1.1.1', u'group_id': u'br.gov.caixa', u'extension': u'jar', u'artifact_id': u'framework'}) => {
2026-12-24T14:50:26.8970008Z     "msg": "Artefato: framework - versao 1.1.1"
2026-12-24T14:50:26.8970145Z }
2026-12-24T14:50:26.9271704Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'3.3.1', u'group_id': u'com.microsoft.azure', u'extension': u'jar', u'artifact_id': u'applicationinsights-agent'}) => {
2026-12-24T14:50:26.9271999Z     "msg": "Artefato: applicationinsights-agent - versao 3.3.1"
2026-12-24T14:50:26.9272136Z }
2026-12-24T14:50:26.9587040Z Thursday 24 December 2026  11:50:26 -0300 (0:00:00.139)       0:00:39.053 ***** 
2026-12-24T14:50:28.0683662Z 
2026-12-24T14:50:28.0684163Z TASK [maven_artifact] **********************************************************
2026-12-24T14:50:28.0684651Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'9.3.3.0', u'group_id': u'br.gov.caixa.wmq.jmsra', u'extension': u'rar', u'artifact_id': u'wmq.jmsra'})
2026-12-24T14:50:28.5182490Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'1.1.1', u'group_id': u'br.gov.caixa', u'extension': u'jar', u'artifact_id': u'framework'})
2026-12-24T14:50:29.1496043Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'3.3.1', u'group_id': u'com.microsoft.azure', u'extension': u'jar', u'artifact_id': u'applicationinsights-agent'})
2026-12-24T14:50:29.1777591Z Thursday 24 December 2026  11:50:29 -0300 (0:00:02.218)       0:00:41.272 ***** 
2026-12-24T14:50:30.6238446Z 
2026-12-24T14:50:30.6238989Z TASK [Copiando artefatos para o(s) servidor(es) Jboss] *************************
2026-12-24T14:50:30.6239174Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:30.6509585Z Thursday 24 December 2026  11:50:30 -0300 (0:00:01.473)       0:00:42.746 ***** 
2026-12-24T14:50:30.6947379Z 
2026-12-24T14:50:30.6947819Z PLAY [Copiando modules adicionais] *********************************************
2026-12-24T14:50:30.7223049Z Thursday 24 December 2026  11:50:30 -0300 (0:00:00.071)       0:00:42.817 ***** 
2026-12-24T14:50:30.7801534Z 
2026-12-24T14:50:30.7802010Z TASK [Cria variável build_repository_name] *************************************
2026-12-24T14:50:30.7802196Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:30.8066660Z Thursday 24 December 2026  11:50:30 -0300 (0:00:00.084)       0:00:42.901 ***** 
2026-12-24T14:50:30.8650563Z 
2026-12-24T14:50:30.8650921Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:30.8651106Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:30.8918979Z Thursday 24 December 2026  11:50:30 -0300 (0:00:00.085)       0:00:42.986 ***** 
2026-12-24T14:50:30.9457247Z 
2026-12-24T14:50:30.9458199Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:30.9458478Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:30.9774772Z Thursday 24 December 2026  11:50:30 -0300 (0:00:00.085)       0:00:43.072 ***** 
2026-12-24T14:50:31.3961936Z 
2026-12-24T14:50:31.3962468Z TASK [Create a directory] ******************************************************
2026-12-24T14:50:31.3962893Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:31.7598329Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:31.7914563Z Thursday 24 December 2026  11:50:31 -0300 (0:00:00.814)       0:00:43.886 ***** 
2026-12-24T14:50:32.2293037Z 
2026-12-24T14:50:32.2293662Z TASK [Verifica se o arquivo  existe] *******************************************
2026-12-24T14:50:32.2294080Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:32.5987959Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:32.6281449Z Thursday 24 December 2026  11:50:32 -0300 (0:00:00.836)       0:00:44.723 ***** 
2026-12-24T14:50:32.7267223Z included: /opt/ads-agent/_work/r14289/a/esteira-jboss-vm-v2/roles/jboss/tasks/stack_modules_custom_block.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-24T14:50:32.7579309Z Thursday 24 December 2026  11:50:32 -0300 (0:00:00.129)       0:00:44.853 ***** 
2026-12-24T14:50:33.1677544Z 
2026-12-24T14:50:33.1678491Z TASK [Lendo artefatos do arquivo CSV] ******************************************
2026-12-24T14:50:33.1678716Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:33.1990890Z Thursday 24 December 2026  11:50:33 -0300 (0:00:00.441)       0:00:45.294 ***** 
2026-12-24T14:50:33.2090257Z [WARNING]: The loop variable 'item' is already in use. You should set the
2026-12-24T14:50:33.2090453Z `loop_var` value in the `loop_control` option for the task to something else to
2026-12-24T14:50:33.2091000Z avoid variable collisions and unexpected behavior.
2026-12-24T14:50:33.2491201Z 
2026-12-24T14:50:33.2491677Z TASK [Mostra lista de artefatos] ***********************************************
2026-12-24T14:50:33.2493203Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'4', u'group_id': u'com.sybase', u'extension': u'jar', u'artifact_id': u'jconn4'}) => {
2026-12-24T14:50:33.2493481Z     "msg": "Artefato: jconn4 - versao 4"
2026-12-24T14:50:33.2493605Z }
2026-12-24T14:50:33.2786526Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'4.0', u'group_id': u'com.microsoft.sql***', u'extension': u'jar', u'artifact_id': u'sqljdbc4'}) => {
2026-12-24T14:50:33.2786836Z     "msg": "Artefato: sqljdbc4 - versao 4.0"
2026-12-24T14:50:33.2786959Z }
2026-12-24T14:50:33.3089441Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'version': u'11.5.8.0', u'group_id': u'com.ibm.db2', u'extension': u'jar', u'artifact_id': u'jcc'}) => {
2026-12-24T14:50:33.3089730Z     "msg": "Artefato: jcc - versao 11.5.8.0"
2026-12-24T14:50:33.3089882Z }
2026-12-24T14:50:33.3363436Z Thursday 24 December 2026  11:50:33 -0300 (0:00:00.137)       0:00:45.431 ***** 
2026-12-24T14:50:33.7553027Z 
2026-12-24T14:50:33.7554164Z TASK [Listar arquivos no diretório baixados anteriormente] *********************
2026-12-24T14:50:33.7554388Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:33.7873650Z Thursday 24 December 2026  11:50:33 -0300 (0:00:00.451)       0:00:45.882 ***** 
2026-12-24T14:50:33.8259291Z [WARNING]: conditional statements should not include jinja2 templating
2026-12-24T14:50:33.8259773Z delimiters such as {{ }} or {% %}. Found: '{{ inner_item.artifact_id }}-{{
2026-12-24T14:50:33.8260020Z inner_item.version }}.{{ inner_item.extension|default('jar',true) }}' not in
2026-12-24T14:50:33.8260251Z files_found.files | map(attribute='path') | map('basename') | list
2026-12-24T14:50:33.9307038Z Thursday 24 December 2026  11:50:33 -0300 (0:00:00.143)       0:00:46.025 ***** 
2026-12-24T14:50:34.3593355Z 
2026-12-24T14:50:34.3594067Z TASK [Verifica se o arquivo jboss-modules-custom tem conteudo] *****************
2026-12-24T14:50:34.3594275Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:34.3871281Z Thursday 24 December 2026  11:50:34 -0300 (0:00:00.456)       0:00:46.482 ***** 
2026-12-24T14:50:34.5547777Z 
2026-12-24T14:50:34.5548674Z TASK [Copiando artefatos (Modules) para o(s) servidor(es) Jboss] ***************
2026-12-24T14:50:34.5549009Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:34.5827940Z Thursday 24 December 2026  11:50:34 -0300 (0:00:00.195)       0:00:46.677 ***** 
2026-12-24T14:50:35.1393971Z 
2026-12-24T14:50:35.1394696Z TASK [Copiando artefato (jboss-custom.cli) para o(s) servidor(es) Jboss] *******
2026-12-24T14:50:35.1394902Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:35.1665712Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.583)       0:00:47.261 ***** 
2026-12-24T14:50:35.2358431Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.069)       0:00:47.330 ***** 
2026-12-24T14:50:35.3069628Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.071)       0:00:47.401 ***** 
2026-12-24T14:50:35.3763762Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.069)       0:00:47.471 ***** 
2026-12-24T14:50:35.4455863Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.069)       0:00:47.540 ***** 
2026-12-24T14:50:35.5178045Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.072)       0:00:47.612 ***** 
2026-12-24T14:50:35.5613720Z 
2026-12-24T14:50:35.5614248Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:35.5904032Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.072)       0:00:47.685 ***** 
2026-12-24T14:50:35.6527172Z 
2026-12-24T14:50:35.6528110Z TASK [Setando a versão do Jboss] ***********************************************
2026-12-24T14:50:35.6528383Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:35.6789234Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.088)       0:00:47.773 ***** 
2026-12-24T14:50:35.7361576Z 
2026-12-24T14:50:35.7363028Z TASK [Cria variável build_repository_name_tfs] *********************************
2026-12-24T14:50:35.7363405Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:35.7634666Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.084)       0:00:47.858 ***** 
2026-12-24T14:50:35.8209715Z 
2026-12-24T14:50:35.8210095Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:35.8210277Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:35.8482873Z Thursday 24 December 2026  11:50:35 -0300 (0:00:00.084)       0:00:47.943 ***** 
2026-12-24T14:50:36.4051263Z 
2026-12-24T14:50:36.4051845Z TASK [Copy common_start.sh] ****************************************************
2026-12-24T14:50:36.4052024Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:36.4316313Z Thursday 24 December 2026  11:50:36 -0300 (0:00:00.583)       0:00:48.526 ***** 
2026-12-24T14:50:36.9827125Z 
2026-12-24T14:50:36.9827670Z TASK [Copy template script] ****************************************************
2026-12-24T14:50:36.9827877Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:37.0096625Z Thursday 24 December 2026  11:50:37 -0300 (0:00:00.577)       0:00:49.104 ***** 
2026-12-24T14:50:37.5787016Z 
2026-12-24T14:50:37.5787547Z TASK [JBoss systemd wrapper for sysvinit script mode domain] *******************
2026-12-24T14:50:37.5787727Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:37.6058426Z Thursday 24 December 2026  11:50:37 -0300 (0:00:00.596)       0:00:49.700 ***** 
2026-12-24T14:50:37.6761494Z Thursday 24 December 2026  11:50:37 -0300 (0:00:00.070)       0:00:49.771 ***** 
2026-12-24T14:50:37.7461316Z Thursday 24 December 2026  11:50:37 -0300 (0:00:00.069)       0:00:49.841 ***** 
2026-12-24T14:50:37.8331181Z Thursday 24 December 2026  11:50:37 -0300 (0:00:00.086)       0:00:49.928 ***** 
2026-12-24T14:50:38.2710291Z 
2026-12-24T14:50:38.2710829Z TASK [Check directory configuration exists] ************************************
2026-12-24T14:50:38.2711272Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:38.6331872Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:38.6612272Z Thursday 24 December 2026  11:50:38 -0300 (0:00:00.828)       0:00:50.756 ***** 
2026-12-24T14:50:44.7685007Z 
2026-12-24T14:50:44.7685627Z TASK [Copiando arquivos para jboss.***.config.dir] **************************
2026-12-24T14:50:44.7687163Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config', u'stat': {u'charset': u'binary', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1798123726.0296762, u'block_size': 4096, u'inode': 595601744, u'isgid': False, u'size': 234, u'wgrp': False, u'executable': True, u'isuid': False, u'readable': True, u'isreg': False, u'version': u'233928401', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'inode/directory', u'blocks': 0, u'xoth': True, u'islnk': False, u'nlink': 5, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/configuration', u'xusr': True, u'atime': 1798123726.9306643, u'isdir': True, u'ctime': 1798123726.0296762, u'isblk': False, u'xgrp': True, u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0755', u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/configuration', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-24T14:50:44.8047662Z Thursday 24 December 2026  11:50:44 -0300 (0:00:06.143)       0:00:56.899 ***** 
2026-12-24T14:50:45.2397657Z 
2026-12-24T14:50:45.2398363Z TASK [Get standalone-full-ha.xml status] ***************************************
2026-12-24T14:50:45.2398693Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:45.5952463Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:45.6232152Z Thursday 24 December 2026  11:50:45 -0300 (0:00:00.818)       0:00:57.718 ***** 
2026-12-24T14:50:46.1913883Z 
2026-12-24T14:50:46.1914635Z TASK [Copiando arquivo standalone-full-ha.xml] *********************************
2026-12-24T14:50:46.1916132Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config', u'stat': {u'charset': u'us-ascii', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1798123726.954664, u'block_size': 4096, u'inode': 524319808, u'isgid': False, u'size': 110810, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'18446744072927546500', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'application/xml', u'blocks': 224, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/standalone-full-ha.xml', u'xusr': False, u'atime': 1798123727.693654, u'isdir': False, u'ctime': 1798123726.954664, u'isblk': False, u'checksum': u'76862879a84d1fb77a2b255ae12f1dff1824762b', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/standalone-full-ha.xml', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-24T14:50:46.2287923Z Thursday 24 December 2026  11:50:46 -0300 (0:00:00.605)       0:00:58.323 ***** 
2026-12-24T14:50:46.6704677Z 
2026-12-24T14:50:46.6705415Z TASK [Get standalone-ha.xml status] ********************************************
2026-12-24T14:50:46.6705712Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:47.0303737Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:47.0579621Z Thursday 24 December 2026  11:50:47 -0300 (0:00:00.829)       0:00:59.153 ***** 
2026-12-24T14:50:47.1396164Z Thursday 24 December 2026  11:50:47 -0300 (0:00:00.081)       0:00:59.234 ***** 
2026-12-24T14:50:47.6111836Z 
2026-12-24T14:50:47.6112371Z TASK [Get standalone.xml status] ***********************************************
2026-12-24T14:50:47.6112791Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:47.9681813Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:47.9950198Z Thursday 24 December 2026  11:50:47 -0300 (0:00:00.855)       0:01:00.090 ***** 
2026-12-24T14:50:48.0781804Z Thursday 24 December 2026  11:50:48 -0300 (0:00:00.083)       0:01:00.173 ***** 
2026-12-24T14:50:48.5085248Z 
2026-12-24T14:50:48.5086225Z TASK [Get standalone.conf status] **********************************************
2026-12-24T14:50:48.5086743Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:48.8637634Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/jboss)
2026-12-24T14:50:48.8917872Z Thursday 24 December 2026  11:50:48 -0300 (0:00:00.813)       0:01:00.986 ***** 
2026-12-24T14:50:49.4539035Z 
2026-12-24T14:50:49.4540038Z TASK [Copiando arquivo standalone.conf] ****************************************
2026-12-24T14:50:49.4542890Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item={u'item': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config', u'stat': {u'charset': u'utf-8', u'uid': 1000, u'exists': True, u'attr_flags': u'', u'woth': False, u'device_type': 0, u'mtime': 1798123727.020663, u'block_size': 4096, u'inode': 524319809, u'isgid': False, u'size': 4762, u'wgrp': False, u'executable': False, u'isuid': False, u'readable': True, u'isreg': True, u'version': u'1832414388', u'pw_name': u'sadscp01', u'gid': 1000, u'ischr': False, u'wusr': True, u'writeable': True, u'mimetype': u'text/plain', u'blocks': 16, u'xoth': False, u'islnk': False, u'nlink': 1, u'issock': False, u'rgrp': True, u'gr_name': u'sadscp01', u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/standalone.conf', u'xusr': False, u'atime': 1798123727.020663, u'isdir': False, u'ctime': 1798123727.020663, u'isblk': False, u'checksum': u'aa71cf8102c0f2f5c21335ae72cee4d8791e5927', u'dev': 64771, u'roth': True, u'isfifo': False, u'mode': u'0644', u'xgrp': False, u'rusr': True, u'attributes': []}, u'ansible_loop_var': u'item', u'failed': False, u'invocation': {u'module_args': {u'follow': False, u'get_checksum': True, u'path': u'/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/standalone.conf', u'checksum_algorithm': u'sha1', u'get_md5': False, u'get_mime': True, u'get_attributes': True}}, u'changed': False})
2026-12-24T14:50:49.4874539Z Thursday 24 December 2026  11:50:49 -0300 (0:00:00.595)       0:01:01.582 ***** 
2026-12-24T14:50:49.8312704Z 
2026-12-24T14:50:49.8313628Z TASK [Restart Zabbix] **********************************************************
2026-12-24T14:50:49.8314813Z fatal: [caddeapllx1501.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "msg": "Could not find the requested service zabbix-agent: host"}
2026-12-24T14:50:49.8315010Z ...ignoring
2026-12-24T14:50:49.8595377Z Thursday 24 December 2026  11:50:49 -0300 (0:00:00.372)       0:01:01.954 ***** 
2026-12-24T14:50:49.9274609Z Thursday 24 December 2026  11:50:49 -0300 (0:00:00.067)       0:01:02.022 ***** 
2026-12-24T14:50:49.9617317Z [WARNING]: conditional statements should not include jinja2 templating
2026-12-24T14:50:49.9617710Z delimiters such as {{ }} or {% %}. Found: {{ lookup('env','HSM') |
2026-12-24T14:50:49.9617898Z default('false', true) | bool }}
2026-12-24T14:50:49.9707507Z Thursday 24 December 2026  11:50:49 -0300 (0:00:00.043)       0:01:02.065 ***** 
2026-12-24T14:50:58.4344768Z 
2026-12-24T14:50:58.4345281Z RUNNING HANDLER [Restart Jboss] ************************************************
2026-12-24T14:50:58.4345488Z changed: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:58.4377288Z 
2026-12-24T14:50:58.4377447Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:58.4412501Z 
2026-12-24T14:50:58.4412917Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:58.4443455Z 
2026-12-24T14:50:58.4443644Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:58.4714266Z Thursday 24 December 2026  11:50:58 -0300 (0:00:08.500)       0:01:10.566 ***** 
2026-12-24T14:50:58.5315256Z 
2026-12-24T14:50:58.5315994Z TASK [Cria variável build_repository_name] *************************************
2026-12-24T14:50:58.5316180Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:58.5579485Z Thursday 24 December 2026  11:50:58 -0300 (0:00:00.086)       0:01:10.653 ***** 
2026-12-24T14:50:58.6146446Z 
2026-12-24T14:50:58.6147242Z TASK [Buscando diretorio de config] ********************************************
2026-12-24T14:50:58.6147847Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:58.6474851Z Thursday 24 December 2026  11:50:58 -0300 (0:00:00.089)       0:01:10.742 ***** 
2026-12-24T14:50:59.0652557Z 
2026-12-24T14:50:59.0653399Z TASK [Verifica se o arquivo {{ item }}/etc/hosts-{{ sistema_ambiente }} existe] ***
2026-12-24T14:50:59.0653714Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config)
2026-12-24T14:50:59.4223505Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br] => (item=/opt/ads-agent/_work/r14289/a/_SIOPI-web-config/so)
2026-12-24T14:50:59.4499095Z Thursday 24 December 2026  11:50:59 -0300 (0:00:00.802)       0:01:11.544 ***** 
2026-12-24T14:50:59.5044811Z 
2026-12-24T14:50:59.5045300Z PLAY [jboss] *******************************************************************
2026-12-24T14:50:59.5337556Z Thursday 24 December 2026  11:50:59 -0300 (0:00:00.083)       0:01:11.628 ***** 
2026-12-24T14:50:59.8114189Z 
2026-12-24T14:50:59.8114920Z TASK [Verifica se o arquivo /opt/jboss-eap/standalone/configuration/custom.sh existe] ***
2026-12-24T14:50:59.8115133Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-24T14:50:59.8392612Z Thursday 24 December 2026  11:50:59 -0300 (0:00:00.305)       0:01:11.934 ***** 
2026-12-24T14:53:10.3508389Z 
2026-12-24T14:53:10.3509118Z TASK [Executa shell customizada (jboss_home)] **********************************
2026-12-24T14:53:10.3513028Z fatal: [caddeapllx1501.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": "/opt/jboss-eap/standalone/configuration/custom.sh", "delta": "0:02:10.260945", "end": "2026-12-24 11:53:10.334315", "msg": "non-zero return code", "rc": 32, "start": "2026-12-24 11:51:00.073370", "stderr": "/opt/jboss-eap/standalone/configuration/custom.sh: linha 1: ﻿####: comando não encontrado\nmount.nfs: Connection timed out", "stderr_lines": ["/opt/jboss-eap/standalone/configuration/custom.sh: linha 1: ﻿####: comando não encontrado", "mount.nfs: Connection timed out"], "stdout": "", "stdout_lines": []}
2026-12-24T14:53:10.3526306Z 
2026-12-24T14:53:10.3526766Z PLAY RECAP *********************************************************************
2026-12-24T14:53:10.3526981Z caddeapllx1501.agil.nprd.caixa.gov.br : ok=76   changed=12   unreachable=0    failed=1    skipped=27   rescued=0    ignored=1   
2026-12-24T14:53:10.3530221Z 
2026-12-24T14:53:10.3530945Z Thursday 24 December 2026  11:53:10 -0300 (0:02:10.512)       0:03:22.447 ***** 
2026-12-24T14:53:10.3531195Z =============================================================================== 
2026-12-24T14:53:10.3531454Z Executa shell customizada (jboss_home) -------------------------------- 130.51s
2026-12-24T14:53:10.3531709Z nfs : Restart networker ------------------------------------------------ 10.85s
2026-12-24T14:53:10.3532720Z Restart Jboss ----------------------------------------------------------- 8.50s
2026-12-24T14:53:10.3533092Z nfs : Montando volume remoto -------------------------------------------- 7.04s
2026-12-24T14:53:10.3533976Z Copiando arquivos para jboss.***.config.dir -------------------------- 6.14s
2026-12-24T14:53:10.3534375Z nfs : Instalando o NFS Client ------------------------------------------- 3.66s
2026-12-24T14:53:10.3534724Z nfs : execute montagem script ------------------------------------------- 3.54s
2026-12-24T14:53:10.3535069Z Gerando fatos de servicos ----------------------------------------------- 2.51s
2026-12-24T14:53:10.3535603Z maven_artifact ---------------------------------------------------------- 2.22s
2026-12-24T14:53:10.3535975Z Copiando artefatos para o(s) servidor(es) Jboss ------------------------- 1.47s
2026-12-24T14:53:10.3537118Z Create a symbolic link -------------------------------------------------- 1.01s
2026-12-24T14:53:10.3537497Z nfs : Networker | Ensure networker started ------------------------------ 0.92s
2026-12-24T14:53:10.3537857Z Get standalone.xml status ----------------------------------------------- 0.86s
2026-12-24T14:53:10.3538224Z Verifica se o arquivo  existe ------------------------------------------- 0.84s
2026-12-24T14:53:10.3538540Z Verifica se o arquivo  existe ------------------------------------------- 0.83s
2026-12-24T14:53:10.3538873Z Get standalone-ha.xml status -------------------------------------------- 0.83s
2026-12-24T14:53:10.3539219Z Check directory configuration exists ------------------------------------ 0.83s
2026-12-24T14:53:10.3539473Z Get standalone-full-ha.xml status --------------------------------------- 0.82s
2026-12-24T14:53:10.3539952Z Create a directory ------------------------------------------------------ 0.81s
2026-12-24T14:53:10.3540197Z Get standalone.conf status ---------------------------------------------- 0.81s
2026-12-24T14:53:10.3540373Z Playbook run took 0 days, 0 hours, 3 minutes, 22 seconds
2026-12-24T14:53:10.4155418Z ##[error]Bash exited with code '2'.
2026-12-24T14:53:10.4163680Z ##[section]Finishing: Deploy Config no JBOSS
