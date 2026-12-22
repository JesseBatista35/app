Erro no terraform ao tentar subir versão para bateria de testes.
sigec-portabilidade2-batch

2026-12-22T19:53:21.5825295Z ##[section]Starting: Terraform-BT
2026-12-22T19:53:21.5828583Z ==============================================================================
2026-12-22T19:53:21.5828667Z Task         : Bash
2026-12-22T19:53:21.5828726Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T19:53:21.5828793Z Version      : 3.227.0
2026-12-22T19:53:21.5828939Z Author       : Microsoft Corporation
2026-12-22T19:53:21.5829004Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T19:53:21.5829081Z ==============================================================================
2026-12-22T19:53:22.3048258Z Generating script.
2026-12-22T19:53:22.3060725Z ========================== Starting Command Output ===========================
2026-12-22T19:53:22.3069848Z [command]/bin/bash /opt/ads-agent/_work/_temp/d91afbcb-fa5e-4cf2-861c-c59ad91a282c.sh
2026-12-22T19:53:22.8458215Z [WARNING]: Unable to parse /opt/ads-agent/_work/r2477/a/localhost as an
2026-12-22T19:53:22.8458469Z inventory source
2026-12-22T19:53:22.8458961Z [WARNING]: No inventory was parsed, only implicit localhost is available
2026-12-22T19:53:22.8459164Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2026-12-22T19:53:22.8459377Z the implicit localhost does not match 'all'
2026-12-22T19:53:24.4606284Z [WARNING]: Could not match supplied host pattern, ignoring: local
2026-12-22T19:53:24.4609066Z 
2026-12-22T19:53:24.4609704Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.4610003Z skipping: no hosts matched
2026-12-22T19:53:24.5109146Z [WARNING]: Could not match supplied host pattern, ignoring: dns_nprd
2026-12-22T19:53:24.5109350Z 
2026-12-22T19:53:24.5109763Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:53:24.5110101Z skipping: no hosts matched
2026-12-22T19:53:24.5112706Z 
2026-12-22T19:53:24.5113270Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.5113660Z skipping: no hosts matched
2026-12-22T19:53:24.5114467Z [WARNING]: Could not match supplied host pattern, ignoring: jboss
2026-12-22T19:53:24.5118667Z 
2026-12-22T19:53:24.5119171Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:53:24.5119396Z skipping: no hosts matched
2026-12-22T19:53:24.5122055Z 
2026-12-22T19:53:24.5122381Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:53:24.5124480Z skipping: no hosts matched
2026-12-22T19:53:24.5127464Z 
2026-12-22T19:53:24.5127937Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5128976Z skipping: no hosts matched
2026-12-22T19:53:24.5130355Z 
2026-12-22T19:53:24.5130796Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:53:24.5131272Z skipping: no hosts matched
2026-12-22T19:53:24.5133875Z 
2026-12-22T19:53:24.5134179Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5134395Z skipping: no hosts matched
2026-12-22T19:53:24.5137213Z 
2026-12-22T19:53:24.5137622Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5137904Z skipping: no hosts matched
2026-12-22T19:53:24.5140437Z 
2026-12-22T19:53:24.5140744Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5141095Z skipping: no hosts matched
2026-12-22T19:53:24.5143595Z 
2026-12-22T19:53:24.5144141Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T19:53:24.5144440Z skipping: no hosts matched
2026-12-22T19:53:24.5148549Z 
2026-12-22T19:53:24.5148912Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T19:53:24.5151293Z skipping: no hosts matched
2026-12-22T19:53:24.5151428Z 
2026-12-22T19:53:24.5151702Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5152539Z skipping: no hosts matched
2026-12-22T19:53:24.5154358Z 
2026-12-22T19:53:24.5154659Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5154931Z skipping: no hosts matched
2026-12-22T19:53:24.5157042Z 
2026-12-22T19:53:24.5157519Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5158099Z skipping: no hosts matched
2026-12-22T19:53:24.5160192Z 
2026-12-22T19:53:24.5160586Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5162589Z skipping: no hosts matched
2026-12-22T19:53:24.5163126Z 
2026-12-22T19:53:24.5163421Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5163713Z skipping: no hosts matched
2026-12-22T19:53:24.5166337Z 
2026-12-22T19:53:24.5166804Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.5167113Z skipping: no hosts matched
2026-12-22T19:53:24.5169532Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-22T19:53:24.5173745Z 
2026-12-22T19:53:24.5174017Z PLAY [instance_restart] ********************************************************
2026-12-22T19:53:24.5174206Z skipping: no hosts matched
2026-12-22T19:53:24.5176682Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-22T19:53:24.5178783Z 
2026-12-22T19:53:24.5179370Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:24.5179673Z skipping: no hosts matched
2026-12-22T19:53:24.5181839Z 
2026-12-22T19:53:24.5182050Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.5182233Z skipping: no hosts matched
2026-12-22T19:53:24.5184285Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-22T19:53:24.5186311Z 
2026-12-22T19:53:24.5186697Z PLAY [instance_stop] ***********************************************************
2026-12-22T19:53:24.5187008Z skipping: no hosts matched
2026-12-22T19:53:24.5189273Z 
2026-12-22T19:53:24.5189548Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:24.5189731Z skipping: no hosts matched
2026-12-22T19:53:24.5192051Z 
2026-12-22T19:53:24.5192415Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.5192705Z skipping: no hosts matched
2026-12-22T19:53:24.5195122Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-22T19:53:24.5197317Z 
2026-12-22T19:53:24.5197523Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-22T19:53:24.5197701Z skipping: no hosts matched
2026-12-22T19:53:24.5202016Z 
2026-12-22T19:53:24.5202294Z PLAY [local] *******************************************************************
2026-12-22T19:53:24.5202470Z skipping: no hosts matched
2026-12-22T19:53:24.5205081Z 
2026-12-22T19:53:24.5205322Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-22T19:53:24.5205498Z skipping: no hosts matched
2026-12-22T19:53:24.5208370Z 
2026-12-22T19:53:24.5208734Z PLAY [Configura TSM] ***********************************************************
2026-12-22T19:53:24.5209126Z skipping: no hosts matched
2026-12-22T19:53:24.5211129Z 
2026-12-22T19:53:24.5211509Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5211810Z skipping: no hosts matched
2026-12-22T19:53:24.5214485Z 
2026-12-22T19:53:24.5214954Z PLAY [Configura Control-M] *****************************************************
2026-12-22T19:53:24.5215233Z skipping: no hosts matched
2026-12-22T19:53:24.5217712Z 
2026-12-22T19:53:24.5218057Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5218373Z skipping: no hosts matched
2026-12-22T19:53:24.5220746Z 
2026-12-22T19:53:24.5221180Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5221695Z skipping: no hosts matched
2026-12-22T19:53:24.5224262Z 
2026-12-22T19:53:24.5224559Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:24.5224833Z skipping: no hosts matched
2026-12-22T19:53:24.5234548Z 
2026-12-22T19:53:24.5235105Z PLAY [localhost] ***************************************************************
2026-12-22T19:53:24.5548912Z Tuesday 22 December 2026  16:53:24 -0300 (0:00:00.154)       0:00:00.154 ****** 
2026-12-22T19:53:24.6158797Z included: /opt/ads-agent/_work/r2477/a/esteira-jboss-vm-v2/roles/beyondtrust/tasks/main.yml for localhost
2026-12-22T19:53:24.6180483Z Tuesday 22 December 2026  16:53:24 -0300 (0:00:00.063)       0:00:00.217 ****** 
2026-12-22T19:53:25.2388382Z 
2026-12-22T19:53:25.2389362Z TASK [Consultar credencial no BeyondTrust] *************************************
2026-12-22T19:53:25.2390426Z fatal: [localhost]: FAILED! => {"changed": false, "cleanup_errors": [], "msg": "Erro ao obter token BeyondTrust: 400 Client Error: Bad Request for url: ***/auth/connect/token", "request_id": null}
2026-12-22T19:53:25.2403029Z 
2026-12-22T19:53:25.2403847Z PLAY RECAP *********************************************************************
2026-12-22T19:53:25.2404117Z localhost                  : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T19:53:25.2404223Z 
2026-12-22T19:53:25.2404797Z Tuesday 22 December 2026  16:53:25 -0300 (0:00:00.622)       0:00:00.839 ****** 
2026-12-22T19:53:25.2405020Z =============================================================================== 
2026-12-22T19:53:25.2405518Z Consultar credencial no BeyondTrust ------------------------------------- 0.62s
2026-12-22T19:53:25.2405787Z include_tasks ----------------------------------------------------------- 0.06s
2026-12-22T19:53:25.2406175Z Playbook run took 0 days, 0 hours, 0 minutes, 0 seconds
2026-12-22T19:53:25.2973357Z ERRO: Arquivo de credencial inexistente ou sem permissao de leitura
2026-12-22T19:53:25.3039144Z ##[error]Bash exited with code '1'.
2026-12-22T19:53:25.3054172Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 10) after 1000 ms
2026-12-22T19:53:26.4098541Z Generating script.
2026-12-22T19:53:26.4115606Z ========================== Starting Command Output ===========================
2026-12-22T19:53:26.4124781Z [command]/bin/bash /opt/ads-agent/_work/_temp/428ee54a-8f56-4053-b3d8-50d065e05319.sh
2026-12-22T19:53:26.9600959Z [WARNING]: Unable to parse /opt/ads-agent/_work/r2477/a/localhost as an
2026-12-22T19:53:26.9601581Z inventory source
2026-12-22T19:53:26.9602003Z [WARNING]: No inventory was parsed, only implicit localhost is available
2026-12-22T19:53:26.9602215Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2026-12-22T19:53:26.9602426Z the implicit localhost does not match 'all'
2026-12-22T19:53:28.5992669Z [WARNING]: Could not match supplied host pattern, ignoring: local
2026-12-22T19:53:28.5995488Z 
2026-12-22T19:53:28.5996525Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.5996857Z skipping: no hosts matched
2026-12-22T19:53:28.6509344Z [WARNING]: Could not match supplied host pattern, ignoring: dns_nprd
2026-12-22T19:53:28.6509499Z 
2026-12-22T19:53:28.6509852Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:53:28.6510033Z skipping: no hosts matched
2026-12-22T19:53:28.6511963Z 
2026-12-22T19:53:28.6512642Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.6512927Z skipping: no hosts matched
2026-12-22T19:53:28.6513423Z [WARNING]: Could not match supplied host pattern, ignoring: jboss
2026-12-22T19:53:28.6518449Z 
2026-12-22T19:53:28.6519085Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:53:28.6519396Z skipping: no hosts matched
2026-12-22T19:53:28.6522104Z 
2026-12-22T19:53:28.6522578Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:53:28.6524431Z skipping: no hosts matched
2026-12-22T19:53:28.6527553Z 
2026-12-22T19:53:28.6527753Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6529346Z skipping: no hosts matched
2026-12-22T19:53:28.6530914Z 
2026-12-22T19:53:28.6531398Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:53:28.6531595Z skipping: no hosts matched
2026-12-22T19:53:28.6534934Z 
2026-12-22T19:53:28.6535560Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6535764Z skipping: no hosts matched
2026-12-22T19:53:28.6538343Z 
2026-12-22T19:53:28.6538584Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6538773Z skipping: no hosts matched
2026-12-22T19:53:28.6541738Z 
2026-12-22T19:53:28.6541990Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6542166Z skipping: no hosts matched
2026-12-22T19:53:28.6545393Z 
2026-12-22T19:53:28.6545875Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T19:53:28.6546078Z skipping: no hosts matched
2026-12-22T19:53:28.6551534Z 
2026-12-22T19:53:28.6551909Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T19:53:28.6552120Z skipping: no hosts matched
2026-12-22T19:53:28.6554278Z 
2026-12-22T19:53:28.6555011Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6556977Z skipping: no hosts matched
2026-12-22T19:53:28.6557096Z 
2026-12-22T19:53:28.6557332Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6557502Z skipping: no hosts matched
2026-12-22T19:53:28.6559900Z 
2026-12-22T19:53:28.6560671Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6560969Z skipping: no hosts matched
2026-12-22T19:53:28.6563459Z 
2026-12-22T19:53:28.6563783Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6564054Z skipping: no hosts matched
2026-12-22T19:53:28.6565984Z 
2026-12-22T19:53:28.6566441Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6566725Z skipping: no hosts matched
2026-12-22T19:53:28.6568819Z 
2026-12-22T19:53:28.6569100Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.6569278Z skipping: no hosts matched
2026-12-22T19:53:28.6572775Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-22T19:53:28.6577120Z 
2026-12-22T19:53:28.6577462Z PLAY [instance_restart] ********************************************************
2026-12-22T19:53:28.6577834Z skipping: no hosts matched
2026-12-22T19:53:28.6580522Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-22T19:53:28.6583207Z 
2026-12-22T19:53:28.6583478Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:28.6583655Z skipping: no hosts matched
2026-12-22T19:53:28.6586318Z 
2026-12-22T19:53:28.6586587Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.6586775Z skipping: no hosts matched
2026-12-22T19:53:28.6589434Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-22T19:53:28.6591663Z 
2026-12-22T19:53:28.6592240Z PLAY [instance_stop] ***********************************************************
2026-12-22T19:53:28.6592674Z skipping: no hosts matched
2026-12-22T19:53:28.6594922Z 
2026-12-22T19:53:28.6595310Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:28.6595627Z skipping: no hosts matched
2026-12-22T19:53:28.6597647Z 
2026-12-22T19:53:28.6597955Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.6598621Z skipping: no hosts matched
2026-12-22T19:53:28.6600968Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-22T19:53:28.6603761Z 
2026-12-22T19:53:28.6604179Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-22T19:53:28.6604584Z skipping: no hosts matched
2026-12-22T19:53:28.6610094Z 
2026-12-22T19:53:28.6610493Z PLAY [local] *******************************************************************
2026-12-22T19:53:28.6610795Z skipping: no hosts matched
2026-12-22T19:53:28.6613235Z 
2026-12-22T19:53:28.6613536Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-22T19:53:28.6613822Z skipping: no hosts matched
2026-12-22T19:53:28.6616733Z 
2026-12-22T19:53:28.6617020Z PLAY [Configura TSM] ***********************************************************
2026-12-22T19:53:28.6617203Z skipping: no hosts matched
2026-12-22T19:53:28.6619519Z 
2026-12-22T19:53:28.6619897Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6620193Z skipping: no hosts matched
2026-12-22T19:53:28.6623008Z 
2026-12-22T19:53:28.6623420Z PLAY [Configura Control-M] *****************************************************
2026-12-22T19:53:28.6623609Z skipping: no hosts matched
2026-12-22T19:53:28.6625988Z 
2026-12-22T19:53:28.6626285Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6626552Z skipping: no hosts matched
2026-12-22T19:53:28.6629618Z 
2026-12-22T19:53:28.6629974Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6630162Z skipping: no hosts matched
2026-12-22T19:53:28.6633822Z 
2026-12-22T19:53:28.6634080Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:28.6634260Z skipping: no hosts matched
2026-12-22T19:53:28.6645312Z 
2026-12-22T19:53:28.6645490Z PLAY [localhost] ***************************************************************
2026-12-22T19:53:28.6903137Z Tuesday 22 December 2026  16:53:28 -0300 (0:00:00.153)       0:00:00.153 ****** 
2026-12-22T19:53:28.7325402Z included: /opt/ads-agent/_work/r2477/a/esteira-jboss-vm-v2/roles/beyondtrust/tasks/main.yml for localhost
2026-12-22T19:53:28.7346642Z Tuesday 22 December 2026  16:53:28 -0300 (0:00:00.044)       0:00:00.197 ****** 
2026-12-22T19:53:29.3095889Z 
2026-12-22T19:53:29.3096483Z TASK [Consultar credencial no BeyondTrust] *************************************
2026-12-22T19:53:29.3096922Z fatal: [localhost]: FAILED! => {"changed": false, "cleanup_errors": [], "msg": "Erro ao obter token BeyondTrust: 400 Client Error: Bad Request for url: ***/auth/connect/token", "request_id": null}
2026-12-22T19:53:29.3107907Z 
2026-12-22T19:53:29.3108329Z PLAY RECAP *********************************************************************
2026-12-22T19:53:29.3109631Z localhost                  : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T19:53:29.3109769Z 
2026-12-22T19:53:29.3110280Z Tuesday 22 December 2026  16:53:29 -0300 (0:00:00.576)       0:00:00.774 ****** 
2026-12-22T19:53:29.3110574Z =============================================================================== 
2026-12-22T19:53:29.3111817Z Consultar credencial no BeyondTrust ------------------------------------- 0.58s
2026-12-22T19:53:29.3112103Z include_tasks ----------------------------------------------------------- 0.04s
2026-12-22T19:53:29.3112290Z Playbook run took 0 days, 0 hours, 0 minutes, 0 seconds
2026-12-22T19:53:29.3625341Z ERRO: Arquivo de credencial inexistente ou sem permissao de leitura
2026-12-22T19:53:29.3671782Z ##[error]Bash exited with code '1'.
2026-12-22T19:53:29.3704565Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 10) after 4000 ms
2026-12-22T19:53:33.4656282Z Generating script.
2026-12-22T19:53:33.4669978Z ========================== Starting Command Output ===========================
2026-12-22T19:53:33.4678260Z [command]/bin/bash /opt/ads-agent/_work/_temp/f7734028-fd0d-444e-af9c-07b16fafba34.sh
2026-12-22T19:53:34.0614662Z [WARNING]: Unable to parse /opt/ads-agent/_work/r2477/a/localhost as an
2026-12-22T19:53:34.0615042Z inventory source
2026-12-22T19:53:34.0615336Z [WARNING]: No inventory was parsed, only implicit localhost is available
2026-12-22T19:53:34.0616128Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2026-12-22T19:53:34.0616483Z the implicit localhost does not match 'all'
2026-12-22T19:53:35.6777400Z [WARNING]: Could not match supplied host pattern, ignoring: local
2026-12-22T19:53:35.6779818Z 
2026-12-22T19:53:35.6780213Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.6780552Z skipping: no hosts matched
2026-12-22T19:53:35.7262145Z [WARNING]: Could not match supplied host pattern, ignoring: dns_nprd
2026-12-22T19:53:35.7262431Z 
2026-12-22T19:53:35.7262611Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:53:35.7262812Z skipping: no hosts matched
2026-12-22T19:53:35.7263918Z 
2026-12-22T19:53:35.7264683Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.7264923Z skipping: no hosts matched
2026-12-22T19:53:35.7265848Z [WARNING]: Could not match supplied host pattern, ignoring: jboss
2026-12-22T19:53:35.7270606Z 
2026-12-22T19:53:35.7271299Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:53:35.7271502Z skipping: no hosts matched
2026-12-22T19:53:35.7273488Z 
2026-12-22T19:53:35.7273759Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:53:35.7276234Z skipping: no hosts matched
2026-12-22T19:53:35.7278755Z 
2026-12-22T19:53:35.7279017Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7280593Z skipping: no hosts matched
2026-12-22T19:53:35.7281809Z 
2026-12-22T19:53:35.7282317Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:53:35.7282501Z skipping: no hosts matched
2026-12-22T19:53:35.7285491Z 
2026-12-22T19:53:35.7285687Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7285866Z skipping: no hosts matched
2026-12-22T19:53:35.7289092Z 
2026-12-22T19:53:35.7289354Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7289547Z skipping: no hosts matched
2026-12-22T19:53:35.7292626Z 
2026-12-22T19:53:35.7292816Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7292983Z skipping: no hosts matched
2026-12-22T19:53:35.7295625Z 
2026-12-22T19:53:35.7295833Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T19:53:35.7296014Z skipping: no hosts matched
2026-12-22T19:53:35.7300765Z 
2026-12-22T19:53:35.7301087Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T19:53:35.7303732Z skipping: no hosts matched
2026-12-22T19:53:35.7303859Z 
2026-12-22T19:53:35.7304128Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7304646Z skipping: no hosts matched
2026-12-22T19:53:35.7306852Z 
2026-12-22T19:53:35.7307112Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7307744Z skipping: no hosts matched
2026-12-22T19:53:35.7309673Z 
2026-12-22T19:53:35.7310069Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7310269Z skipping: no hosts matched
2026-12-22T19:53:35.7312512Z 
2026-12-22T19:53:35.7312783Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7313036Z skipping: no hosts matched
2026-12-22T19:53:35.7315391Z 
2026-12-22T19:53:35.7315596Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7316175Z skipping: no hosts matched
2026-12-22T19:53:35.7318348Z 
2026-12-22T19:53:35.7318550Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.7318726Z skipping: no hosts matched
2026-12-22T19:53:35.7321535Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-22T19:53:35.7325639Z 
2026-12-22T19:53:35.7325825Z PLAY [instance_restart] ********************************************************
2026-12-22T19:53:35.7326014Z skipping: no hosts matched
2026-12-22T19:53:35.7328556Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-22T19:53:35.7330738Z 
2026-12-22T19:53:35.7330931Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:35.7331181Z skipping: no hosts matched
2026-12-22T19:53:35.7333885Z 
2026-12-22T19:53:35.7334159Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.7334338Z skipping: no hosts matched
2026-12-22T19:53:35.7336676Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-22T19:53:35.7338717Z 
2026-12-22T19:53:35.7338898Z PLAY [instance_stop] ***********************************************************
2026-12-22T19:53:35.7339070Z skipping: no hosts matched
2026-12-22T19:53:35.7341781Z 
2026-12-22T19:53:35.7342038Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:35.7342237Z skipping: no hosts matched
2026-12-22T19:53:35.7344701Z 
2026-12-22T19:53:35.7344902Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.7345086Z skipping: no hosts matched
2026-12-22T19:53:35.7347944Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-22T19:53:35.7350119Z 
2026-12-22T19:53:35.7350432Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-22T19:53:35.7350709Z skipping: no hosts matched
2026-12-22T19:53:35.7355866Z 
2026-12-22T19:53:35.7356138Z PLAY [local] *******************************************************************
2026-12-22T19:53:35.7356380Z skipping: no hosts matched
2026-12-22T19:53:35.7358640Z 
2026-12-22T19:53:35.7359025Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-22T19:53:35.7359366Z skipping: no hosts matched
2026-12-22T19:53:35.7362372Z 
2026-12-22T19:53:35.7362769Z PLAY [Configura TSM] ***********************************************************
2026-12-22T19:53:35.7363085Z skipping: no hosts matched
2026-12-22T19:53:35.7364960Z 
2026-12-22T19:53:35.7365313Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7365706Z skipping: no hosts matched
2026-12-22T19:53:35.7368499Z 
2026-12-22T19:53:35.7369061Z PLAY [Configura Control-M] *****************************************************
2026-12-22T19:53:35.7369302Z skipping: no hosts matched
2026-12-22T19:53:35.7372070Z 
2026-12-22T19:53:35.7372437Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7372639Z skipping: no hosts matched
2026-12-22T19:53:35.7374957Z 
2026-12-22T19:53:35.7375136Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7375317Z skipping: no hosts matched
2026-12-22T19:53:35.7378527Z 
2026-12-22T19:53:35.7378860Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:35.7379116Z skipping: no hosts matched
2026-12-22T19:53:35.7389660Z 
2026-12-22T19:53:35.7389907Z PLAY [localhost] ***************************************************************
2026-12-22T19:53:35.7650109Z Tuesday 22 December 2026  16:53:35 -0300 (0:00:00.147)       0:00:00.147 ****** 
2026-12-22T19:53:35.8076749Z included: /opt/ads-agent/_work/r2477/a/esteira-jboss-vm-v2/roles/beyondtrust/tasks/main.yml for localhost
2026-12-22T19:53:35.8098537Z Tuesday 22 December 2026  16:53:35 -0300 (0:00:00.045)       0:00:00.192 ****** 
2026-12-22T19:53:36.4313486Z 
2026-12-22T19:53:36.4314449Z TASK [Consultar credencial no BeyondTrust] *************************************
2026-12-22T19:53:36.4315406Z fatal: [localhost]: FAILED! => {"changed": false, "cleanup_errors": [], "msg": "Erro ao obter token BeyondTrust: 400 Client Error: Bad Request for url: ***/auth/connect/token", "request_id": null}
2026-12-22T19:53:36.4323292Z 
2026-12-22T19:53:36.4324053Z PLAY RECAP *********************************************************************
2026-12-22T19:53:36.4324328Z localhost                  : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T19:53:36.4324413Z 
2026-12-22T19:53:36.4324854Z Tuesday 22 December 2026  16:53:36 -0300 (0:00:00.622)       0:00:00.815 ****** 
2026-12-22T19:53:36.4325097Z =============================================================================== 
2026-12-22T19:53:36.4325373Z Consultar credencial no BeyondTrust ------------------------------------- 0.62s
2026-12-22T19:53:36.4325655Z include_tasks ----------------------------------------------------------- 0.05s
2026-12-22T19:53:36.4325960Z Playbook run took 0 days, 0 hours, 0 minutes, 0 seconds
2026-12-22T19:53:36.4868829Z ERRO: Arquivo de credencial inexistente ou sem permissao de leitura
2026-12-22T19:53:36.4910276Z ##[error]Bash exited with code '1'.
2026-12-22T19:53:36.4942018Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 3 out of 10) after 9000 ms
2026-12-22T19:53:45.5860109Z Generating script.
2026-12-22T19:53:45.5871736Z ========================== Starting Command Output ===========================
2026-12-22T19:53:45.5882100Z [command]/bin/bash /opt/ads-agent/_work/_temp/ee821101-39db-435a-9e9b-e5a29eb18ac0.sh
2026-12-22T19:53:46.1121674Z [WARNING]: Unable to parse /opt/ads-agent/_work/r2477/a/localhost as an
2026-12-22T19:53:46.1121929Z inventory source
2026-12-22T19:53:46.1122472Z [WARNING]: No inventory was parsed, only implicit localhost is available
2026-12-22T19:53:46.1122699Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2026-12-22T19:53:46.1122913Z the implicit localhost does not match 'all'
2026-12-22T19:53:47.7293032Z [WARNING]: Could not match supplied host pattern, ignoring: local
2026-12-22T19:53:47.7296298Z 
2026-12-22T19:53:47.7296777Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7297002Z skipping: no hosts matched
2026-12-22T19:53:47.7790311Z [WARNING]: Could not match supplied host pattern, ignoring: dns_nprd
2026-12-22T19:53:47.7790462Z 
2026-12-22T19:53:47.7790700Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T19:53:47.7790879Z skipping: no hosts matched
2026-12-22T19:53:47.7793157Z 
2026-12-22T19:53:47.7793337Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7793524Z skipping: no hosts matched
2026-12-22T19:53:47.7793704Z [WARNING]: Could not match supplied host pattern, ignoring: jboss
2026-12-22T19:53:47.7797611Z 
2026-12-22T19:53:47.7798603Z PLAY [Verificando serviços] ****************************************************
2026-12-22T19:53:47.7798850Z skipping: no hosts matched
2026-12-22T19:53:47.7800608Z 
2026-12-22T19:53:47.7800873Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T19:53:47.7802833Z skipping: no hosts matched
2026-12-22T19:53:47.7805953Z 
2026-12-22T19:53:47.7806218Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7807640Z skipping: no hosts matched
2026-12-22T19:53:47.7808777Z 
2026-12-22T19:53:47.7809374Z PLAY [Stack Jboss] *************************************************************
2026-12-22T19:53:47.7809648Z skipping: no hosts matched
2026-12-22T19:53:47.7812241Z 
2026-12-22T19:53:47.7812462Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7812649Z skipping: no hosts matched
2026-12-22T19:53:47.7815679Z 
2026-12-22T19:53:47.7815948Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7816142Z skipping: no hosts matched
2026-12-22T19:53:47.7818936Z 
2026-12-22T19:53:47.7819143Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7819696Z skipping: no hosts matched
2026-12-22T19:53:47.7822033Z 
2026-12-22T19:53:47.7822314Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T19:53:47.7822498Z skipping: no hosts matched
2026-12-22T19:53:47.7827636Z 
2026-12-22T19:53:47.7827968Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T19:53:47.7829507Z skipping: no hosts matched
2026-12-22T19:53:47.7830560Z 
2026-12-22T19:53:47.7831233Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7831410Z skipping: no hosts matched
2026-12-22T19:53:47.7834137Z 
2026-12-22T19:53:47.7834431Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7834642Z skipping: no hosts matched
2026-12-22T19:53:47.7836857Z 
2026-12-22T19:53:47.7837133Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7837313Z skipping: no hosts matched
2026-12-22T19:53:47.7839610Z 
2026-12-22T19:53:47.7839938Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7840115Z skipping: no hosts matched
2026-12-22T19:53:47.7842698Z 
2026-12-22T19:53:47.7842909Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7843095Z skipping: no hosts matched
2026-12-22T19:53:47.7845560Z 
2026-12-22T19:53:47.7845813Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7846019Z skipping: no hosts matched
2026-12-22T19:53:47.7848775Z [WARNING]: Could not match supplied host pattern, ignoring: instance_restart
2026-12-22T19:53:47.7853023Z 
2026-12-22T19:53:47.7853315Z PLAY [instance_restart] ********************************************************
2026-12-22T19:53:47.7853498Z skipping: no hosts matched
2026-12-22T19:53:47.7855849Z [WARNING]: Could not match supplied host pattern, ignoring: machine_reboot
2026-12-22T19:53:47.7858830Z 
2026-12-22T19:53:47.7859170Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:47.7859352Z skipping: no hosts matched
2026-12-22T19:53:47.7861511Z 
2026-12-22T19:53:47.7861728Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7861903Z skipping: no hosts matched
2026-12-22T19:53:47.7864119Z [WARNING]: Could not match supplied host pattern, ignoring: instance_stop
2026-12-22T19:53:47.7866350Z 
2026-12-22T19:53:47.7866881Z PLAY [instance_stop] ***********************************************************
2026-12-22T19:53:47.7867174Z skipping: no hosts matched
2026-12-22T19:53:47.7869338Z 
2026-12-22T19:53:47.7869562Z PLAY [machine_reboot] **********************************************************
2026-12-22T19:53:47.7869764Z skipping: no hosts matched
2026-12-22T19:53:47.7872097Z 
2026-12-22T19:53:47.7872446Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7872669Z skipping: no hosts matched
2026-12-22T19:53:47.7875069Z [WARNING]: Could not match supplied host pattern, ignoring: escopo_execucao
2026-12-22T19:53:47.7877680Z 
2026-12-22T19:53:47.7877869Z PLAY [Executar o Start do Sirot Connector no escopo definido] ******************
2026-12-22T19:53:47.7878047Z skipping: no hosts matched
2026-12-22T19:53:47.7890101Z 
2026-12-22T19:53:47.7890607Z PLAY [local] *******************************************************************
2026-12-22T19:53:47.7890897Z skipping: no hosts matched
2026-12-22T19:53:47.7891068Z 
2026-12-22T19:53:47.7891314Z PLAY [Executar o Stop do Sirot Connector] **************************************
2026-12-22T19:53:47.7892419Z skipping: no hosts matched
2026-12-22T19:53:47.7897182Z 
2026-12-22T19:53:47.7897746Z PLAY [Configura TSM] ***********************************************************
2026-12-22T19:53:47.7898323Z skipping: no hosts matched
2026-12-22T19:53:47.7899195Z 
2026-12-22T19:53:47.7899635Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7900170Z skipping: no hosts matched
2026-12-22T19:53:47.7903976Z 
2026-12-22T19:53:47.7904527Z PLAY [Configura Control-M] *****************************************************
2026-12-22T19:53:47.7904809Z skipping: no hosts matched
2026-12-22T19:53:47.7908550Z 
2026-12-22T19:53:47.7908827Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7909086Z skipping: no hosts matched
2026-12-22T19:53:47.7913003Z 
2026-12-22T19:53:47.7913387Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7913631Z skipping: no hosts matched
2026-12-22T19:53:47.7916618Z 
2026-12-22T19:53:47.7916822Z PLAY [jboss] *******************************************************************
2026-12-22T19:53:47.7917058Z skipping: no hosts matched
2026-12-22T19:53:47.7927062Z 
2026-12-22T19:53:47.7927295Z PLAY [localhost] ***************************************************************
2026-12-22T19:53:47.8172735Z Tuesday 22 December 2026  16:53:47 -0300 (0:00:00.146)       0:00:00.146 ****** 
2026-12-22T19:53:47.8605730Z included: /opt/ads-agent/_work/r2477/a/esteira-jboss-vm-v2/roles/beyondtrust/tasks/main.yml for localhost
2026-12-22T19:53:47.8628881Z Tuesday 22 December 2026  16:53:47 -0300 (0:00:00.045)       0:00:00.192 ****** 
2026-12-22T19:53:48.4646987Z 
2026-12-22T19:53:48.4647555Z TASK [Consultar credencial no BeyondTrust] *************************************
2026-12-22T19:53:48.4648288Z fatal: [localhost]: FAILED! => {"changed": false, "cleanup_errors": [], "msg": "Erro ao obter token BeyondTrust: 400 Client Error: Bad Request for url: ***/auth/connect/token", "request_id": null}
2026-12-22T19:53:48.4661413Z 
2026-12-22T19:53:48.4662087Z PLAY RECAP *********************************************************************
2026-12-22T19:53:48.4662404Z localhost                  : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T19:53:48.4662544Z 
2026-12-22T19:53:48.4662940Z Tuesday 22 December 2026  16:53:48 -0300 (0:00:00.603)       0:00:00.796 ****** 
2026-12-22T19:53:48.4663151Z =============================================================================== 
2026-12-22T19:53:48.4663427Z Consultar credencial no BeyondTrust ------------------------------------- 0.60s
2026-12-22T19:53:48.4663694Z include_tasks ----------------------------------------------------------- 0.05s
2026-12-22T19:53:48.4665519Z Playbook run took 0 days, 0 hours, 0 minutes, 0 seconds
2026-12-22T19:53:48.5192066Z ERRO: Arquivo de credencial inexistente ou sem permissao de leitura
2026-12-22T19:53:48.5233611Z ##[error]Bash exited with code '1'.
2026-12-22T19:53:48.5264925Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 4 out of 10) after 16000 ms
2026-12-22T19:54:01.6330708Z ##[error]A task was canceled.
2026-12-22T19:54:01.6333263Z ##[section]Finishing: Terraform-BT
