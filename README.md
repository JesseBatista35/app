2026-12-23T12:43:48.8220910Z ##[debug]Evaluating condition for step: 'Configurando Monitoração'
2026-12-23T12:43:48.8221693Z ##[debug]Evaluating: succeeded()
2026-12-23T12:43:48.8221869Z ##[debug]Evaluating succeeded:
2026-12-23T12:43:48.8222185Z ##[debug]=> True
2026-12-23T12:43:48.8222380Z ##[debug]Result: True
2026-12-23T12:43:48.8222588Z ##[section]Starting: Configurando Monitoração
2026-12-23T12:43:48.8226434Z ==============================================================================
2026-12-23T12:43:48.8226572Z Task         : Bash
2026-12-23T12:43:48.8226642Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T12:43:48.8226761Z Version      : 3.227.0
2026-12-23T12:43:48.8226811Z Author       : Microsoft Corporation
2026-12-23T12:43:48.8226863Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T12:43:48.8227105Z ==============================================================================
2026-12-23T12:43:48.8727313Z ##[debug]Using node path: /opt/ads-agent/externals/node16/bin/node
2026-12-23T12:43:48.9478155Z ##[debug]agent.TempDirectory=/opt/ads-agent/_work/_temp
2026-12-23T12:43:48.9487287Z ##[debug]loading inputs and endpoints
2026-12-23T12:43:48.9491994Z ##[debug]loading INPUT_TARGETTYPE
2026-12-23T12:43:48.9499692Z ##[debug]loading INPUT_FILEPATH
2026-12-23T12:43:48.9500983Z ##[debug]loading INPUT_SCRIPT
2026-12-23T12:43:48.9501831Z ##[debug]loading INPUT_WORKINGDIRECTORY
2026-12-23T12:43:48.9502632Z ##[debug]loading INPUT_FAILONSTDERR
2026-12-23T12:43:48.9505575Z ##[debug]loading INPUT_NOPROFILE
2026-12-23T12:43:48.9506757Z ##[debug]loading INPUT_NORC
2026-12-23T12:43:48.9509321Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-23T12:43:48.9510210Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-23T12:43:48.9513367Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-23T12:43:48.9518880Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-23T12:43:48.9521603Z ##[debug]loading SECRET_API_KEY_SIICO
2026-12-23T12:43:48.9524947Z ##[debug]loading SECRET_ANSIBLE_VAULT
2026-12-23T12:43:48.9526901Z ##[debug]loading SECRET_OKD_TOKEN_PRODUTOS
2026-12-23T12:43:48.9527763Z ##[debug]loading SECRET_AZPAT
2026-12-23T12:43:48.9528535Z ##[debug]loading SECRET_CLISECRET
2026-12-23T12:43:48.9529277Z ##[debug]loading SECRET_API_KEY_SIRSA
2026-12-23T12:43:48.9529714Z ##[debug]loading SECRET_GRAYLOG_PASSWORD
2026-12-23T12:43:48.9530295Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-23T12:43:48.9530921Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-23T12:43:48.9533673Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-23T12:43:48.9533918Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-23T12:43:48.9534562Z ##[debug]loading SECRET_DB_PASS
2026-12-23T12:43:48.9536967Z ##[debug]loading SECRET_PW_ISILON
2026-12-23T12:43:48.9537573Z ##[debug]loading SECRET_PW_ALOCAIP
2026-12-23T12:43:48.9538040Z ##[debug]loaded 25
2026-12-23T12:43:48.9541599Z ##[debug]Agent.ProxyUrl=undefined
2026-12-23T12:43:48.9541987Z ##[debug]Agent.CAInfo=undefined
2026-12-23T12:43:48.9544126Z ##[debug]Agent.ClientCert=undefined
2026-12-23T12:43:48.9544366Z ##[debug]Agent.SkipCertValidation=True
2026-12-23T12:43:48.9560308Z ##[debug]check path : /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-23T12:43:48.9562227Z ##[debug]adding resource file: /opt/ads-agent/_work/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0/task.json
2026-12-23T12:43:48.9562703Z ##[debug]system.culture=en-US
2026-12-23T12:43:48.9571656Z ##[debug]failOnStderr=false
2026-12-23T12:43:48.9572617Z ##[debug]workingDirectory=/opt/ads-agent/_work/r6706/a
2026-12-23T12:43:48.9573083Z ##[debug]check path : /opt/ads-agent/_work/r6706/a
2026-12-23T12:43:48.9575578Z ##[debug]targetType=inline
2026-12-23T12:43:48.9576221Z ##[debug]bashEnvValue=undefined
2026-12-23T12:43:48.9576905Z ##[debug]script=REPO=$(echo _SIRSA-batch | sed 's/_//')
ansible-playbook /opt/ads-agent/esteira-batch/site.yml --tags monitoracao --skip-tags "git_conf,tsm,controlm,vm,autenticacao" -e sistema_ambiente=des -e quantidade_vm=1 -e sistema_nome=sirsa-batch -e default_working_directory_tfs=/opt/ads-agent/_work/r6706/a -e build_repository_name_tfs=$REPO -e centralizadora_desenvolvimento=7390 -e centralizadora_operacoes=7259 -e fields_site=$(UNIDADE) -e site=$(site)
2026-12-23T12:43:48.9587209Z Generating script.
2026-12-23T12:43:48.9589112Z ##[debug]which 'bash'
2026-12-23T12:43:48.9595698Z ##[debug]found: '/bin/bash'
2026-12-23T12:43:48.9595995Z ##[debug]Agent.Version=3.225.2
2026-12-23T12:43:48.9596267Z ##[debug]agent.tempDirectory=/opt/ads-agent/_work/_temp
2026-12-23T12:43:48.9596517Z ##[debug]check path : /opt/ads-agent/_work/_temp
2026-12-23T12:43:48.9601089Z ========================== Starting Command Output ===========================
2026-12-23T12:43:48.9603935Z ##[debug]which '/bin/bash'
2026-12-23T12:43:48.9604176Z ##[debug]found: '/bin/bash'
2026-12-23T12:43:48.9604444Z ##[debug]/bin/bash arg: /opt/ads-agent/_work/_temp/ebf8d5d5-9267-450e-a93f-814dd04cd89b.sh
2026-12-23T12:43:48.9605637Z ##[debug]exec tool: /bin/bash
2026-12-23T12:43:48.9605874Z ##[debug]arguments:
2026-12-23T12:43:48.9606140Z ##[debug]   /opt/ads-agent/_work/_temp/ebf8d5d5-9267-450e-a93f-814dd04cd89b.sh
2026-12-23T12:43:48.9607865Z [command]/bin/bash /opt/ads-agent/_work/_temp/ebf8d5d5-9267-450e-a93f-814dd04cd89b.sh
2026-12-23T12:43:48.9704926Z /opt/ads-agent/_work/_temp/ebf8d5d5-9267-450e-a93f-814dd04cd89b.sh: line 2: UNIDADE: comando não encontrado
2026-12-23T12:43:48.9706664Z /opt/ads-agent/_work/_temp/ebf8d5d5-9267-450e-a93f-814dd04cd89b.sh: line 2: site: comando não encontrado
2026-12-23T12:43:50.5666623Z 
2026-12-23T12:43:50.5667417Z PLAY [local] *******************************************************************
2026-12-23T12:43:50.6180632Z 
2026-12-23T12:43:50.6181520Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T12:43:50.8488636Z 
2026-12-23T12:43:50.8489443Z PLAY [local] *******************************************************************
2026-12-23T12:43:50.8519491Z 
2026-12-23T12:43:50.8520059Z PLAY [Verificando serviços] ****************************************************
2026-12-23T12:43:50.8568837Z Wednesday 23 December 2026  09:43:50 -0300 (0:00:00.354)       0:00:00.354 **** 
2026-12-23T12:43:51.9601438Z 
2026-12-23T12:43:51.9602450Z TASK [Gathering Facts] *********************************************************
2026-12-23T12:43:51.9602821Z ok: [caddeapllx1369.agil.nprd.caixa.gov.br]
2026-12-23T12:43:51.9958098Z Wednesday 23 December 2026  09:43:51 -0300 (0:00:01.138)       0:00:01.493 **** 
2026-12-23T12:43:52.5356301Z 
2026-12-23T12:43:52.5356842Z TASK [Criando o grupo do "node_exporter"] **************************************
2026-12-23T12:43:52.5358493Z ok: [caddeapllx1369.agil.nprd.caixa.gov.br]
2026-12-23T12:43:52.5534452Z Wednesday 23 December 2026  09:43:52 -0300 (0:00:00.557)       0:00:02.051 **** 
2026-12-23T12:43:53.1068304Z 
2026-12-23T12:43:53.1069358Z TASK [Criando o usuario "node_exporter" vinculado ao grupo "node_exporter"] ****
2026-12-23T12:43:53.1069700Z ok: [caddeapllx1369.agil.nprd.caixa.gov.br]
2026-12-23T12:43:53.1320839Z Wednesday 23 December 2026  09:43:53 -0300 (0:00:00.578)       0:00:02.629 **** 
2026-12-23T12:44:03.6317436Z 
2026-12-23T12:44:03.6318431Z TASK [node_exporter : Copia o Apache Exporter para o servidor] *****************
2026-12-23T12:44:03.6319122Z fatal: [caddeapllx1369.agil.nprd.caixa.gov.br]: FAILED! => {"changed": false, "dest": "/usr/local/bin/node_exporter", "elapsed": 10, "gid": 0, "group": "root", "mode": "0755", "msg": "Request failed: <urlopen error timed out>", "owner": "root", "size": 18494531, "state": "file", "uid": 0, "url": "http://10.122.154.12/deploy/node_exporter"}
2026-12-23T12:44:03.6330001Z 
2026-12-23T12:44:03.6330251Z PLAY RECAP *********************************************************************
2026-12-23T12:44:03.6330666Z caddeapllx1369.agil.nprd.caixa.gov.br : ok=3    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-23T12:44:03.6330808Z 
2026-12-23T12:44:03.6331626Z Wednesday 23 December 2026  09:44:03 -0300 (0:00:10.501)       0:00:13.131 **** 
2026-12-23T12:44:03.6331812Z =============================================================================== 
2026-12-23T12:44:03.6332055Z node_exporter : Copia o Apache Exporter para o servidor ---------------- 10.50s
2026-12-23T12:44:03.6332289Z Gathering Facts --------------------------------------------------------- 1.14s
2026-12-23T12:44:03.6332521Z Criando o usuario "node_exporter" vinculado ao grupo "node_exporter" ---- 0.58s
2026-12-23T12:44:03.6332742Z Criando o grupo do "node_exporter" -------------------------------------- 0.56s
2026-12-23T12:44:03.6332901Z Playbook run took 0 days, 0 hours, 0 minutes, 13 seconds
2026-12-23T12:44:03.6804943Z ##[debug]Exit code 2 received from tool '/bin/bash'
2026-12-23T12:44:03.6806521Z ##[debug]STDIO streams have closed for tool '/bin/bash'
2026-12-23T12:44:03.6836621Z ##[error]Bash exited with code '2'.
2026-12-23T12:44:03.6837291Z ##[debug]Processed: ##vso[task.issue type=error;]Bash exited with code '2'.
2026-12-23T12:44:03.6837764Z ##[debug]task result: Failed
2026-12-23T12:44:03.6839011Z ##[debug]Processed: ##vso[task.complete result=Failed;done=true;]
2026-12-23T12:44:03.6840941Z ##[section]Finishing: Configurando Monitoração



[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.116.196.109
p585600@10.116.196.109's password:
Last login: Tue Jul 21 16:29:16 2026 from 10.122.150.31
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ps -ef | grep [j]java
-sh-4.2$
-sh-4.2$
-sh-4.2$



me ajdua a resovler esse problema ja esotu logando na amaquina
