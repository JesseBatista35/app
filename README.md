2026-11-30T20:44:01.0318423Z ##[section]Starting: Check Deployments [JBOSS]
2026-11-30T20:44:01.0321778Z ==============================================================================
2026-11-30T20:44:01.0321866Z Task         : Bash
2026-11-30T20:44:01.0321910Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-11-30T20:44:01.0321984Z Version      : 3.227.0
2026-11-30T20:44:01.0322028Z Author       : Microsoft Corporation
2026-11-30T20:44:01.0322077Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-11-30T20:44:01.0322159Z ==============================================================================
2026-11-30T20:44:01.8150036Z Generating script.
2026-11-30T20:44:01.8158478Z Script contents:
2026-11-30T20:44:01.8158989Z ansible-playbook /opt/ads-agent/_work/r18544/a/esteira-jboss-vm-v2/site.yml --tags check_deployments -e sistema_ambiente=des -e sistema_nome=sirta-legado-esteira -e site=ctc_nprd
2026-11-30T20:44:01.8163380Z ========================== Starting Command Output ===========================
2026-11-30T20:44:01.8186712Z [command]/bin/bash /opt/ads-agent/_work/_temp/70857b5f-498d-4f9f-ab22-128c20a3d194.sh
2026-11-30T20:44:04.0767158Z 
2026-11-30T20:44:04.0768087Z PLAY [local] *******************************************************************
2026-11-30T20:44:04.1065519Z 
2026-11-30T20:44:04.1066027Z PLAY [Configurando o DNS] ******************************************************
2026-11-30T20:44:04.2998050Z 
2026-11-30T20:44:04.2998526Z PLAY [local] *******************************************************************
2026-11-30T20:44:04.3032751Z 
2026-11-30T20:44:04.3033279Z PLAY [Verificando serviços] ****************************************************
2026-11-30T20:44:04.3120061Z 
2026-11-30T20:44:04.3120697Z PLAY [Configuração LDAP] *******************************************************
2026-11-30T20:44:04.3162501Z [WARNING]: Found variable using reserved name: when
2026-11-30T20:44:04.3166491Z 
2026-11-30T20:44:04.3166631Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.3529976Z 
2026-11-30T20:44:04.3530483Z PLAY [Stack Jboss] *************************************************************
2026-11-30T20:44:04.3759662Z Monday 30 November 2026  17:44:04 -0300 (0:00:00.360)       0:00:00.360 ******* 
2026-11-30T20:44:04.9222694Z 
2026-11-30T20:44:04.9223563Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-11-30T20:44:04.9225078Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-11-30T20:44:04.9225611Z caddeapllx2898.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-11-30T20:44:04.9225892Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-11-30T20:44:04.9226186Z releases. A future Ansible release will default to using the discovered 
2026-11-30T20:44:04.9226443Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-11-30T20:44:04.9226726Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-11-30T20:44:04.9227026Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-11-30T20:44:04.9227288Z setting deprecation_warnings=False in ansible.cfg.
2026-11-30T20:44:04.9228720Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:44:04.9251963Z 
2026-11-30T20:44:04.9252253Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9299829Z 
2026-11-30T20:44:04.9300256Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9342746Z 
2026-11-30T20:44:04.9343109Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9368451Z 
2026-11-30T20:44:04.9369039Z PLAY [Copiando deployments adicionais] *****************************************
2026-11-30T20:44:04.9397301Z 
2026-11-30T20:44:04.9397757Z PLAY [Copiando modules adicionais] *********************************************
2026-11-30T20:44:04.9422242Z 
2026-11-30T20:44:04.9423173Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9460153Z 
2026-11-30T20:44:04.9460736Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9488366Z 
2026-11-30T20:44:04.9488740Z PLAY [jboss] *******************************************************************
2026-11-30T20:44:04.9529546Z Monday 30 November 2026  17:44:04 -0300 (0:00:00.577)       0:00:00.937 ******* 
2026-11-30T20:44:05.3338900Z 
2026-11-30T20:44:05.3339848Z TASK [Wait for Jboss Management port] ******************************************
2026-11-30T20:44:05.3340058Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:44:05.3371490Z Monday 30 November 2026  17:44:05 -0300 (0:00:00.384)       0:00:01.322 ******* 
2026-11-30T20:44:06.2582468Z 
2026-11-30T20:44:06.2582965Z TASK [Check if Jboss is Running] ***********************************************
2026-11-30T20:44:06.2585098Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:44:06.2615933Z Monday 30 November 2026  17:44:06 -0300 (0:00:00.924)       0:00:02.246 ******* 
2026-11-30T20:44:06.6854416Z FAILED - RETRYING: Check Deployment details looking for status OK (60 retries left).
2026-11-30T20:44:12.0514400Z FAILED - RETRYING: Check Deployment details looking for status OK (59 retries left).
2026-11-30T20:44:17.4146828Z FAILED - RETRYING: Check Deployment details looking for status OK (58 retries left).
2026-11-30T20:44:22.7733100Z FAILED - RETRYING: Check Deployment details looking for status OK (57 retries left).
2026-11-30T20:44:28.1326406Z FAILED - RETRYING: Check Deployment details looking for status OK (56 retries left).
2026-11-30T20:44:33.5067098Z FAILED - RETRYING: Check Deployment details looking for status OK (55 retries left).
2026-11-30T20:44:38.8824320Z FAILED - RETRYING: Check Deployment details looking for status OK (54 retries left).
2026-11-30T20:44:44.2411120Z FAILED - RETRYING: Check Deployment details looking for status OK (53 retries left).
2026-11-30T20:44:49.6034048Z FAILED - RETRYING: Check Deployment details looking for status OK (52 retries left).
2026-11-30T20:44:54.9804366Z FAILED - RETRYING: Check Deployment details looking for status OK (51 retries left).
2026-11-30T20:45:00.3478465Z FAILED - RETRYING: Check Deployment details looking for status OK (50 retries left).
2026-11-30T20:45:05.7296584Z FAILED - RETRYING: Check Deployment details looking for status OK (49 retries left).
2026-11-30T20:45:11.1553060Z FAILED - RETRYING: Check Deployment details looking for status OK (48 retries left).
2026-11-30T20:45:16.5422257Z FAILED - RETRYING: Check Deployment details looking for status OK (47 retries left).
2026-11-30T20:45:21.9524348Z FAILED - RETRYING: Check Deployment details looking for status OK (46 retries left).
2026-11-30T20:45:27.3950068Z FAILED - RETRYING: Check Deployment details looking for status OK (45 retries left).
2026-11-30T20:45:32.8027136Z FAILED - RETRYING: Check Deployment details looking for status OK (44 retries left).
2026-11-30T20:45:38.2020458Z FAILED - RETRYING: Check Deployment details looking for status OK (43 retries left).
2026-11-30T20:45:43.5904028Z FAILED - RETRYING: Check Deployment details looking for status OK (42 retries left).
2026-11-30T20:45:48.9513020Z FAILED - RETRYING: Check Deployment details looking for status OK (41 retries left).
2026-11-30T20:45:54.3396095Z FAILED - RETRYING: Check Deployment details looking for status OK (40 retries left).
2026-11-30T20:45:59.7166514Z FAILED - RETRYING: Check Deployment details looking for status OK (39 retries left).
2026-11-30T20:46:05.0799353Z FAILED - RETRYING: Check Deployment details looking for status OK (38 retries left).
2026-11-30T20:46:10.4444253Z FAILED - RETRYING: Check Deployment details looking for status OK (37 retries left).
2026-11-30T20:46:15.8706037Z FAILED - RETRYING: Check Deployment details looking for status OK (36 retries left).
2026-11-30T20:46:21.2571502Z FAILED - RETRYING: Check Deployment details looking for status OK (35 retries left).
2026-11-30T20:46:26.6373584Z FAILED - RETRYING: Check Deployment details looking for status OK (34 retries left).
2026-11-30T20:46:31.9996872Z FAILED - RETRYING: Check Deployment details looking for status OK (33 retries left).
2026-11-30T20:46:37.3517134Z FAILED - RETRYING: Check Deployment details looking for status OK (32 retries left).
2026-11-30T20:46:42.7061362Z FAILED - RETRYING: Check Deployment details looking for status OK (31 retries left).
2026-11-30T20:46:48.0787952Z FAILED - RETRYING: Check Deployment details looking for status OK (30 retries left).
2026-11-30T20:46:53.4277053Z FAILED - RETRYING: Check Deployment details looking for status OK (29 retries left).
2026-11-30T20:46:58.7831102Z FAILED - RETRYING: Check Deployment details looking for status OK (28 retries left).
2026-11-30T20:47:04.1555173Z FAILED - RETRYING: Check Deployment details looking for status OK (27 retries left).
2026-11-30T20:47:09.5287920Z FAILED - RETRYING: Check Deployment details looking for status OK (26 retries left).
2026-11-30T20:47:14.9013141Z FAILED - RETRYING: Check Deployment details looking for status OK (25 retries left).
2026-11-30T20:47:20.5072837Z FAILED - RETRYING: Check Deployment details looking for status OK (24 retries left).
2026-11-30T20:47:25.8814945Z FAILED - RETRYING: Check Deployment details looking for status OK (23 retries left).
2026-11-30T20:47:31.2332030Z FAILED - RETRYING: Check Deployment details looking for status OK (22 retries left).
2026-11-30T20:47:36.6054937Z FAILED - RETRYING: Check Deployment details looking for status OK (21 retries left).
2026-11-30T20:47:41.9558108Z FAILED - RETRYING: Check Deployment details looking for status OK (20 retries left).
2026-11-30T20:47:47.3222429Z FAILED - RETRYING: Check Deployment details looking for status OK (19 retries left).
2026-11-30T20:47:52.6841791Z FAILED - RETRYING: Check Deployment details looking for status OK (18 retries left).
2026-11-30T20:47:58.0471372Z FAILED - RETRYING: Check Deployment details looking for status OK (17 retries left).
2026-11-30T20:48:03.4149079Z FAILED - RETRYING: Check Deployment details looking for status OK (16 retries left).
2026-11-30T20:48:08.7775731Z FAILED - RETRYING: Check Deployment details looking for status OK (15 retries left).
2026-11-30T20:48:14.1401454Z FAILED - RETRYING: Check Deployment details looking for status OK (14 retries left).
2026-11-30T20:48:19.5021523Z FAILED - RETRYING: Check Deployment details looking for status OK (13 retries left).
2026-11-30T20:48:24.8713862Z FAILED - RETRYING: Check Deployment details looking for status OK (12 retries left).
2026-11-30T20:48:30.2490683Z FAILED - RETRYING: Check Deployment details looking for status OK (11 retries left).
2026-11-30T20:48:35.6136223Z FAILED - RETRYING: Check Deployment details looking for status OK (10 retries left).
2026-11-30T20:48:40.9894394Z FAILED - RETRYING: Check Deployment details looking for status OK (9 retries left).
2026-11-30T20:48:46.3887684Z 
2026-11-30T20:48:46.3888544Z TASK [Check Deployment details looking for status OK] **************************
2026-11-30T20:48:46.3889496Z fatal: [caddeapllx2898.agil.nprd.caixa.gov.br]: FAILED! => {"msg": "The conditional check ''FAILED' not in is_ok.json | json_query(query)' failed. The error was: Error in jmespath.search in json_query filter plugin:\n'dict object' has no attribute 'json'"}
2026-11-30T20:48:46.3911849Z Monday 30 November 2026  17:48:46 -0300 (0:04:40.129)       0:04:42.376 ******* 
2026-11-30T20:48:53.5526697Z 
2026-11-30T20:48:53.5527303Z TASK [systemd] *****************************************************************
2026-11-30T20:48:53.5527480Z changed: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:48:53.5567903Z Monday 30 November 2026  17:48:53 -0300 (0:00:07.165)       0:04:49.541 ******* 
2026-11-30T20:49:00.8207271Z 
2026-11-30T20:49:00.8207803Z TASK [Wait for Jboss Management port] ******************************************
2026-11-30T20:49:00.8207969Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:49:00.8237450Z Monday 30 November 2026  17:49:00 -0300 (0:00:07.267)       0:04:56.808 ******* 
2026-11-30T20:49:01.6356007Z FAILED - RETRYING: Check if Jboss is Running (120 retries left).
2026-11-30T20:49:07.0968511Z FAILED - RETRYING: Check if Jboss is Running (119 retries left).
2026-11-30T20:49:12.5040896Z FAILED - RETRYING: Check if Jboss is Running (118 retries left).
2026-11-30T20:49:17.8847441Z 
2026-11-30T20:49:17.8848317Z TASK [Check if Jboss is Running] ***********************************************
2026-11-30T20:49:17.8848554Z ok: [caddeapllx2898.agil.nprd.caixa.gov.br]
2026-11-30T20:49:17.8879180Z Monday 30 November 2026  17:49:17 -0300 (0:00:17.064)       0:05:13.872 ******* 
2026-11-30T20:49:18.3196507Z FAILED - RETRYING: Check Deployment details looking for status OK (60 retries left).
2026-11-30T20:49:23.6804699Z FAILED - RETRYING: Check Deployment details looking for status OK (59 retries left).
2026-11-30T20:49:29.0272220Z FAILED - RETRYING: Check Deployment details looking for status OK (58 retries left).
2026-11-30T20:49:34.4236044Z FAILED - RETRYING: Check Deployment details looking for status OK (57 retries left).
2026-11-30T20:49:39.7695638Z FAILED - RETRYING: Check Deployment details looking for status OK (56 retries left).
2026-11-30T20:49:45.1259335Z FAILED - RETRYING: Check Deployment details looking for status OK (55 retries left).
2026-11-30T20:49:50.5363376Z FAILED - RETRYING: Check Deployment details looking for status OK (54 retries left).
2026-11-30T20:49:55.9072814Z FAILED - RETRYING: Check Deployment details looking for status OK (53 retries left).
2026-11-30T20:50:01.3086218Z FAILED - RETRYING: Check Deployment details looking for status OK (52 retries left).
2026-11-30T20:50:06.7072569Z FAILED - RETRYING: Check Deployment details looking for status OK (51 retries left).
2026-11-30T20:50:12.1222820Z FAILED - RETRYING: Check Deployment details looking for status OK (50 retries left).
2026-11-30T20:50:17.5065566Z FAILED - RETRYING: Check Deployment details looking for status OK (49 retries left).
2026-11-30T20:50:22.8985966Z FAILED - RETRYING: Check Deployment details looking for status OK (48 retries left).
2026-11-30T20:50:28.2910163Z FAILED - RETRYING: Check Deployment details looking for status OK (47 retries left).
2026-11-30T20:50:33.6641981Z FAILED - RETRYING: Check Deployment details looking for status OK (46 retries left).
2026-11-30T20:50:39.0426190Z FAILED - RETRYING: Check Deployment details looking for status OK (45 retries left).
2026-11-30T20:50:44.4128922Z FAILED - RETRYING: Check Deployment details looking for status OK (44 retries left).
2026-11-30T20:50:49.7739319Z FAILED - RETRYING: Check Deployment details looking for status OK (43 retries left).
2026-11-30T20:50:55.1547028Z FAILED - RETRYING: Check Deployment details looking for status OK (42 retries left).
2026-11-30T20:51:00.5702753Z FAILED - RETRYING: Check Deployment details looking for status OK (41 retries left).
2026-11-30T20:51:05.9488287Z FAILED - RETRYING: Check Deployment details looking for status OK (40 retries left).
2026-11-30T20:51:11.3937632Z FAILED - RETRYING: Check Deployment details looking for status OK (39 retries left).
2026-11-30T20:51:16.7678393Z FAILED - RETRYING: Check Deployment details looking for status OK (38 retries left).
2026-11-30T20:51:22.1404031Z FAILED - RETRYING: Check Deployment details looking for status OK (37 retries left).
2026-11-30T20:51:27.5169000Z FAILED - RETRYING: Check Deployment details looking for status OK (36 retries left).
2026-11-30T20:51:32.8697296Z FAILED - RETRYING: Check Deployment details looking for status OK (35 retries left).
2026-11-30T20:51:38.2434085Z FAILED - RETRYING: Check Deployment details looking for status OK (34 retries left).
2026-11-30T20:51:43.6057295Z FAILED - RETRYING: Check Deployment details looking for status OK (33 retries left).
2026-11-30T20:51:48.9668145Z FAILED - RETRYING: Check Deployment details looking for status OK (32 retries left).
2026-11-30T20:51:54.3484962Z FAILED - RETRYING: Check Deployment details looking for status OK (31 retries left).
2026-11-30T20:51:59.7196045Z FAILED - RETRYING: Check Deployment details looking for status OK (30 retries left).
2026-11-30T20:52:05.0962248Z FAILED - RETRYING: Check Deployment details looking for status OK (29 retries left).
2026-11-30T20:52:10.6623829Z FAILED - RETRYING: Check Deployment details looking for status OK (28 retries left).
2026-11-30T20:52:16.0285561Z FAILED - RETRYING: Check Deployment details looking for status OK (27 retries left).
2026-11-30T20:52:21.4063870Z FAILED - RETRYING: Check Deployment details looking for status OK (26 retries left).
2026-11-30T20:52:26.7560270Z FAILED - RETRYING: Check Deployment details looking for status OK (25 retries left).
2026-11-30T20:52:32.1467528Z FAILED - RETRYING: Check Deployment details looking for status OK (24 retries left).
2026-11-30T20:52:37.5056876Z FAILED - RETRYING: Check Deployment details looking for status OK (23 retries left).
2026-11-30T20:52:42.8607456Z FAILED - RETRYING: Check Deployment details looking for status OK (22 retries left).
2026-11-30T20:52:48.2273998Z FAILED - RETRYING: Check Deployment details looking for status OK (21 retries left).
2026-11-30T20:52:53.5802867Z FAILED - RETRYING: Check Deployment details looking for status OK (20 retries left).
2026-11-30T20:52:58.9323398Z FAILED - RETRYING: Check Deployment details looking for status OK (19 retries left).
2026-11-30T20:53:04.3535620Z FAILED - RETRYING: Check Deployment details looking for status OK (18 retries left).
2026-11-30T20:53:09.7211130Z FAILED - RETRYING: Check Deployment details looking for status OK (17 retries left).
2026-11-30T20:53:15.0768634Z FAILED - RETRYING: Check Deployment details looking for status OK (16 retries left).
2026-11-30T20:53:20.4593615Z FAILED - RETRYING: Check Deployment details looking for status OK (15 retries left).
2026-11-30T20:53:25.8120365Z FAILED - RETRYING: Check Deployment details looking for status OK (14 retries left).
2026-11-30T20:53:31.1740757Z FAILED - RETRYING: Check Deployment details looking for status OK (13 retries left).
2026-11-30T20:53:36.6094891Z FAILED - RETRYING: Check Deployment details looking for status OK (12 retries left).
2026-11-30T20:53:41.9851374Z FAILED - RETRYING: Check Deployment details looking for status OK (11 retries left).
2026-11-30T20:53:47.3710059Z FAILED - RETRYING: Check Deployment details looking for status OK (10 retries left).
2026-11-30T20:53:52.7495786Z FAILED - RETRYING: Check Deployment details looking for status OK (9 retries left).
2026-11-30T20:53:58.1016930Z FAILED - RETRYING: Check Deployment details looking for status OK (8 retries left).
2026-11-30T20:54:03.4587584Z FAILED - RETRYING: Check Deployment details looking for status OK (7 retries left).
2026-11-30T20:54:08.8192838Z FAILED - RETRYING: Check Deployment details looking for status OK (6 retries left).
2026-11-30T20:54:14.1717189Z FAILED - RETRYING: Check Deployment details looking for status OK (5 retries left).
2026-11-30T20:54:19.5544660Z FAILED - RETRYING: Check Deployment details looking for status OK (4 retries left).
2026-11-30T20:54:24.9346879Z FAILED - RETRYING: Check Deployment details looking for status OK (3 retries left).
2026-11-30T20:54:30.2949222Z FAILED - RETRYING: Check Deployment details looking for status OK (2 retries left).
2026-11-30T20:54:35.6553820Z FAILED - RETRYING: Check Deployment details looking for status OK (1 retries left).
2026-11-30T20:54:41.0300705Z 
2026-11-30T20:54:41.0301238Z TASK [Check Deployment details looking for status OK] **************************
2026-11-30T20:54:41.0307411Z fatal: [caddeapllx2898.agil.nprd.caixa.gov.br]: FAILED! => {"attempts": 60, "changed": false, "connection": "close", "content": "{\"outcome\" : \"success\", \"result\" : {\"sirta-ear.ear\" : {\"content\" : [{\"hash\" : { \"BYTES_VALUE\" : \"qHz3jv2PZPZdrv4W9E59jQ+UCik=\" }}], \"disabled-time\" : null, \"disabled-timestamp\" : null, \"enabled\" : true, \"enabled-time\" : 1796071739113, \"enabled-timestamp\" : \"2026-11-30 17:48:59,113 BRT\", \"managed\" : true, \"name\" : \"sirta-ear.ear\", \"owner\" : [{ \"subsystem\" : \"deployment-scanner\" },{ \"scanner\" : \"default\" }], \"persistent\" : false, \"runtime-name\" : \"sirta-ear.ear\", \"status\" : \"FAILED\", \"subdeployment\" : {\"sirta-web-06.68.01.04.war\" : null, \"sirta-api-06.68.01.04.war\" : null, \"sirta-api-tarifa-06.68.01.04.war\" : null, \"sirta-api-pix-06.68.01.04.war\" : null, \"sirta-api-ura-06.68.01.04.war\" : null, \"sirta-ejb-06.68.01.04.jar\" : null, \"sibar-ejb-06.68.01.04.jar\" : null}, \"subsystem\" : {\"logging\" : null}}}}", "content_encoding": "identity", "content_length": "809", "content_type": "application/json; charset=utf-8", "cookies": {}, "cookies_string": "", "date": "Mon, 30 Nov 2026 20:54:40 GMT", "elapsed": 0, "json": {"outcome": "success", "result": {"sirta-ear.ear": {"content": [{"hash": {"BYTES_VALUE": "qHz3jv2PZPZdrv4W9E59jQ+UCik="}}], "disabled-time": null, "disabled-timestamp": null, "enabled": true, "enabled-time": 1796071739113, "enabled-timestamp": "2026-11-30 17:48:59,113 BRT", "managed": true, "name": "sirta-ear.ear", "owner": [{"subsystem": "deployment-scanner"}, {"scanner": "default"}], "persistent": false, "runtime-name": "sirta-ear.ear", "status": "FAILED", "subdeployment": {"sibar-ejb-06.68.01.04.jar": null, "sirta-api-06.68.01.04.war": null, "sirta-api-pix-06.68.01.04.war": null, "sirta-api-tarifa-06.68.01.04.war": null, "sirta-api-ura-06.68.01.04.war": null, "sirta-ejb-06.68.01.04.jar": null, "sirta-web-06.68.01.04.war": null}, "subsystem": {"logging": null}}}}, "msg": "OK (809 bytes)", "redirected": false, "status": 200, "url": "http://10.116.202.84:9990/management/", "x_content_type_options": "nosniff", "x_frame_options": "SAMEORIGIN"}
2026-11-30T20:54:41.0322357Z 
2026-11-30T20:54:41.0322852Z PLAY RECAP *********************************************************************
2026-11-30T20:54:41.0357543Z caddeapllx2898.agil.nprd.caixa.gov.br : ok=6    changed=1    unreachable=0    failed=1    skipped=0    rescued=1    ignored=0   
2026-11-30T20:54:41.0357662Z 
2026-11-30T20:54:41.0357988Z Monday 30 November 2026  17:54:41 -0300 (0:05:23.144)       0:10:37.017 ******* 
2026-11-30T20:54:41.0358185Z =============================================================================== 
2026-11-30T20:54:41.0358425Z Check Deployment details looking for status OK ------------------------ 323.14s
2026-11-30T20:54:41.0359507Z Check Deployment details looking for status OK ------------------------ 280.13s
2026-11-30T20:54:41.0359742Z Check if Jboss is Running ---------------------------------------------- 17.06s
2026-11-30T20:54:41.0359953Z Wait for Jboss Management port ------------------------------------------ 7.27s
2026-11-30T20:54:41.0360181Z systemd ----------------------------------------------------------------- 7.17s
2026-11-30T20:54:41.0360471Z Check if Jboss is Running ----------------------------------------------- 0.92s
2026-11-30T20:54:41.0361573Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.58s
2026-11-30T20:54:41.0361861Z Wait for Jboss Management port ------------------------------------------ 0.38s
2026-11-30T20:54:41.0362047Z Playbook run took 0 days, 0 hours, 10 minutes, 36 seconds
2026-11-30T20:54:41.0904428Z ##[error]Bash exited with code '2'.
2026-11-30T20:54:41.0941492Z ##[section]Finishing: Check Deployments [JBOSS]




[p585600@caddeapllx2898 ~]$
[p585600@caddeapllx2898 ~]$
[p585600@caddeapllx2898 ~]$ ps -ef | grep jboss
root      237569       1  0 18:27 ?        00:00:00 runuser jboss -c LAUNCH_JBOSS_IN_BACKGROUND=1 JBOSS_PIDFILE=/opt/jboss-eap/standalone/tmp/jboss-eap-standalone.pid /opt/jboss-eap/bin/standalone.sh                -b 0.0.0.0                -bmanagement 0.0.0.0                -Djboss.server.base.dir=/opt/jboss-eap/standalone                -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
jboss     237572  237569  0 18:27 ?        00:00:00 /bin/sh /opt/jboss-eap/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0 -Djboss.server.base.dir=/opt/jboss-eap/standalone -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
jboss     237766  237572  4 18:27 ?        00:00:38 java -D[Standalone] -verbose:gc -Xloggc:/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/gc.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=3M -XX:-TraceClassUnloading -Djdk.serialFilter=maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000 -Xms1024m -Xmx2048m -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman,org.jboss.logmanager -Djava.awt.headless=true -Djavax.net.ssl.trustStore=/opt/jboss-eap/standalone/configuration/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djboss.modules.policy-permissions=true -server -XX:+ExplicitGCInvokesConcurrent -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -Xbootclasspath/a:/opt/jboss-eap/modules/system/layers/base/org/wildfly/common/main/wildfly-common-1.5.4.Final-redhat-00001.jar -Xbootclasspath/a:/opt/jboss-eap/modules/system/layers/base/org/jboss/logmanager/main/jboss-logmanager-2.1.18.Final-redhat-00001.jar -Dsun.util.logging.disableCallerCheck=true -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/opt/jmx_exporter/jmx_prometheus.jar=8778:/opt/jmx_exporter/jmx_prometheus.yaml -javaagent:/opt/apm_agent/elastic-apm-agent-1.15.0.jar -Delastic.apm.config_file=/opt/apm_agent/elasticapm-1.15.0.properties -Delastic.apm.service_name=sirta-legado-esteira -Delastic.apm.environment=DES -Delastic.apm.application_packages=br.gov.caixa -Delastic.apm.server_urls=https://apm-server-devops.apps.produtos4.caixa/ -Delastic.apm.global_labels=deployment=sirta-legado-esteira-des-esteiras -Dorg.jboss.boot.log.file=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log -Dlogging.configuration=file:/opt/jboss-eap/standalone/configuration/logging.properties -jar /opt/jboss-eap/jboss-modules.jar -mp /opt/jboss-eap/modules org.jboss.as.standalone -Djboss.home.dir=/opt/jboss-eap -Djboss.server.base.dir=/opt/jboss-eap/standalone -b 0.0.0.0 -bmanagement 0.0.0.0 -Djboss.server.base.dir=/opt/jboss-eap/standalone -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
p585600   238502  238472  0 18:41 pts/5    00:00:00 grep --color=auto jboss
[p585600@caddeapllx2898 ~]$




