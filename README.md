modulo SIOPI-Web esta com erro no deploy config no jboss 

https://devops.caixa/Legado/SIOPI/_releaseProgress?_a=release-environment-logs&releaseId=10816&environmentId=109614

2026-12-21T10:36:46.4528742Z fatal: [caddeapllx1501.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.480543", "end": "2026-12-21 07:36:46.432469", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 07:36:45.951926", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 10:36:46 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 10:36:46 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}



Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082737791
Criado em	 22/12/2026 16:20:58
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,
 
Informamos que, em decorrência da crise de segurança iniciada algumas semanas, diversas medidas emergenciais precisaram ser adotadas, incluindo bloqueios preventivos de máquinas, participação em salas de crise e execução de migrações emergenciais dos sistemas impactados.
 
Como consequência, houve um aumento significativo na demanda de WOs direcionadas à equipe, além da mobilização contínua dos analistas em múltiplas frentes críticas para mitigação dos impactos e restabelecimento dos ambientes afetados.
 
Esse cenário tem impactado diretamente nossa capacidade de atendimento das demandas regulares dentro do SLA de 24 horas.
 
Dessa forma, até que a situação seja normalizada, solicitamos a compreensão de todos em relação a eventuais atrasos nos atendimentos e entregas.
 
Ressaltamos que a equipe permanece empenhada em tratar as demandas com a maior brevidade possível, conciliando as atividades operacionais regulares com as ações emergenciais em andamento.
 
Desde já, agradecemos a compreensão e o apoio de todos.
 
Atenciosamente,
 
Patricia Vourakis
Preposta Sênior
Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082737791
Criado em	 22/12/2026 09:07:13
Criado por	 P779479
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo ''Notas'' ajustado pela Operação Datacenter conforme abaixo:

Realizar analise e correção do modulo SIOPI-Web o no deploy config no jboss, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082737791
Criado em	 22/12/2026 09:06:03
Criado por	 P779479
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial sem viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que não esteja na iminência de tornar-se incidente. Previsto atendimento em até 24 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082737791
Criado em	 21/12/2026 20:44:41
Criado por	 P558217
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,

Informamos que, em decorrência da crise de segurança iniciada a duas semanas, diversas medidas emergenciais precisaram ser adotadas, incluindo bloqueios preventivos de máquinas, participação em salas de crise e execução de migrações emergenciais dos sistemas impactados.

Como consequência, houve um aumento significativo na demanda de WOs direcionadas à equipe, além da mobilização contínua dos analistas em múltiplas frentes críticas para mitigação dos impactos e restabelecimento dos ambientes afetados.

Esse cenário tem impactado diretamente nossa capacidade de atendimento das demandas regulares dentro do SLA de 24 horas.

Dessa forma, até que a situação seja normalizada, solicitamos a compreensão de todos em relação a eventuais atrasos nos atendimentos e entregas.

Ressaltamos que a equipe permanece empenhada em tratar as demandas com a maior brevidade possível, conciliando as atividades operacionais regulares com as ações emergenciais em andamento.

Desde já, agradecemos a compreensão e o apoio de todos.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082737791
Criado em	 21/12/2026 12:02:23
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quinta-feira, 24/12/2026 11:25:52



2026-12-21T10:36:40.0838948Z ##[section]Starting: Deploy Config no JBOSS
2026-12-21T10:36:40.0843369Z ==============================================================================
2026-12-21T10:36:40.0843465Z Task         : Bash
2026-12-21T10:36:40.0843531Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T10:36:40.0843612Z Version      : 3.227.0
2026-12-21T10:36:40.0843680Z Author       : Microsoft Corporation
2026-12-21T10:36:40.0843761Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T10:36:40.0843895Z ==============================================================================
2026-12-21T10:36:40.2288013Z Generating script.
2026-12-21T10:36:40.2302373Z ========================== Starting Command Output ===========================
2026-12-21T10:36:40.2311814Z [command]/bin/bash /opt/ads-agent/_work/_temp/8dbfb5d3-b36f-4b08-ae01-c7b8424c29da.sh
2026-12-21T10:36:40.2435030Z /opt/ads-agent/_work/_temp/8dbfb5d3-b36f-4b08-ae01-c7b8424c29da.sh: line 2: quantidade_vm: comando não encontrado
2026-12-21T10:36:40.2460181Z /opt/ads-agent/_work/_temp/8dbfb5d3-b36f-4b08-ae01-c7b8424c29da.sh: line 2: USE_WMQ: comando não encontrado
2026-12-21T10:36:42.7225415Z 
2026-12-21T10:36:42.7226144Z PLAY [local] *******************************************************************
2026-12-21T10:36:42.7826425Z 
2026-12-21T10:36:42.7827011Z PLAY [Configurando o DNS] ******************************************************
2026-12-21T10:36:42.9972318Z 
2026-12-21T10:36:42.9972917Z PLAY [local] *******************************************************************
2026-12-21T10:36:43.0012188Z 
2026-12-21T10:36:43.0012739Z PLAY [Verificando serviços] ****************************************************
2026-12-21T10:36:43.0122076Z 
2026-12-21T10:36:43.0123237Z PLAY [Configuração LDAP] *******************************************************
2026-12-21T10:36:43.0155848Z [WARNING]: Found variable using reserved name: when
2026-12-21T10:36:43.0174480Z 
2026-12-21T10:36:43.0175226Z PLAY [jboss] *******************************************************************
2026-12-21T10:36:43.0277671Z 
2026-12-21T10:36:43.0278124Z PLAY [Stack Jboss] *************************************************************
2026-12-21T10:36:43.0538999Z Monday 21 December 2026  07:36:43 -0300 (0:00:00.391)       0:00:00.392 ******* 
2026-12-21T10:36:43.5408612Z 
2026-12-21T10:36:43.5409428Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-21T10:36:43.5409623Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-21T10:36:43.5410053Z caddeapllx1501.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-21T10:36:43.5410388Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-21T10:36:43.5410646Z releases. A future Ansible release will default to using the discovered 
2026-12-21T10:36:43.5410830Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-21T10:36:43.5411010Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-21T10:36:43.5411213Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-21T10:36:43.5411395Z setting deprecation_warnings=False in ansible.cfg.
2026-12-21T10:36:43.5412276Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:43.5441405Z 
2026-12-21T10:36:43.5441601Z PLAY [jboss] *******************************************************************
2026-12-21T10:36:43.5534566Z Monday 21 December 2026  07:36:43 -0300 (0:00:00.499)       0:00:00.891 ******* 
2026-12-21T10:36:44.0000667Z 
2026-12-21T10:36:44.0001245Z TASK [Verifica se o arquivo nfs_config.json existe] ****************************
2026-12-21T10:36:44.0001444Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:44.0059166Z Monday 21 December 2026  07:36:44 -0300 (0:00:00.452)       0:00:01.344 ******* 
2026-12-21T10:36:44.6207934Z 
2026-12-21T10:36:44.6208506Z TASK [nfs : Remover arquivo exportado de volumes NFS stale] ********************
2026-12-21T10:36:44.6209118Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:44.6245241Z Monday 21 December 2026  07:36:44 -0300 (0:00:00.618)       0:00:01.962 ******* 
2026-12-21T10:36:44.6743373Z included: /opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/tasks/get_nfs.yml for caddeapllx1501.agil.nprd.caixa.gov.br
2026-12-21T10:36:44.6800501Z Monday 21 December 2026  07:36:44 -0300 (0:00:00.055)       0:00:02.018 ******* 
2026-12-21T10:36:44.7423480Z 
2026-12-21T10:36:44.7424227Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T10:36:44.7426564Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:44.7487412Z Monday 21 December 2026  07:36:44 -0300 (0:00:00.068)       0:00:02.087 ******* 
2026-12-21T10:36:45.3710727Z 
2026-12-21T10:36:45.3711554Z TASK [nfs : Coletar variáveis de ambiente] *************************************
2026-12-21T10:36:45.3711775Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:45.3763692Z Monday 21 December 2026  07:36:45 -0300 (0:00:00.627)       0:00:02.714 ******* 
2026-12-21T10:36:45.4239461Z Monday 21 December 2026  07:36:45 -0300 (0:00:00.047)       0:00:02.762 ******* 
2026-12-21T10:36:45.4870759Z 
2026-12-21T10:36:45.4871168Z TASK [nfs : Criar variáveis] ***************************************************
2026-12-21T10:36:45.4871757Z ok: [caddeapllx1501.agil.nprd.caixa.gov.br]
2026-12-21T10:36:45.4923792Z Monday 21 December 2026  07:36:45 -0300 (0:00:00.068)       0:00:02.830 ******* 
2026-12-21T10:36:46.4519234Z 
2026-12-21T10:36:46.4519875Z TASK [nfs : execute montagem script] *******************************************
2026-12-21T10:36:46.4528742Z fatal: [caddeapllx1501.agil.nprd.caixa.gov.br]: FAILED! => {"changed": true, "cmd": ["python", "/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py", "montagem"], "delta": "0:00:00.480543", "end": "2026-12-21 07:36:46.432469", "msg": "non-zero return code", "rc": 1, "start": "2026-12-21 07:36:45.951926", "stderr": "Traceback (most recent call last):\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>\n    mount(nfs_endpoints,nfs_mount_points)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount\n    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao\n    nfs_export_id = getExportId(zone,path)\n  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId\n    return api_response_id.exports[0].id\nUnboundLocalError: local variable 'api_response_id' referenced before assignment", "stderr_lines": ["Traceback (most recent call last):", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 665, in <module>", "    mount(nfs_endpoints,nfs_mount_points)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 528, in mount", "    configuracao_nfs, nfs_id = getConfiguracao(zona, endpoint)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 584, in getConfiguracao", "    nfs_export_id = getExportId(zone,path)", "  File \"/opt/ads-agent/_work/r20164/a/esteira-jboss-vm-v2/roles/nfs/files/nfs.py\", line 581, in getExportId", "    return api_response_id.exports[0].id", "UnboundLocalError: local variable 'api_response_id' referenced before assignment"], "stdout": "[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]\nNome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           \n------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\nnfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                \nException when callin ProtocolsApi->list_nfs_exports: (401)\nReason: Unauthorized\nHTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 10:36:46 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})\nHTTP response body: {\"message\":\"Username or password is incorrect.\"}", "stdout_lines": ["[{u'NFS_MOUNT_POINT_ISILON': u'/opt/sistemas', u'NFS_ENDPOINT_ISILON': u'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI'}]", "Nome                                Endpoint                            Mountpoint                          Tipo                                Ip                                  Ambiente                           ", "------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------", "nfsctcnprd.ctc.caixa                /ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI /opt/sistemas                       ISILON                              nfsctcnprd.ctc.caixa                des                                ", "Exception when callin ProtocolsApi->list_nfs_exports: (401)", "Reason: Unauthorized", "HTTP response headers: HTTPHeaderDict({'Date': 'Mon, 21 Dec 2026 10:36:46 GMT', 'X-Frame-Options': 'sameorigin', 'Content-Type': 'application/json', 'Content-Length': '49', 'Server': 'Apache'})", "HTTP response body: {\"message\":\"Username or password is incorrect.\"}"]}
2026-12-21T10:36:46.4542173Z 
2026-12-21T10:36:46.4542406Z PLAY RECAP *********************************************************************
2026-12-21T10:36:46.4542940Z caddeapllx1501.agil.nprd.caixa.gov.br : ok=7    changed=0    unreachable=0    failed=1    skipped=1    rescued=0    ignored=0   
2026-12-21T10:36:46.4543180Z 
2026-12-21T10:36:46.4545599Z Monday 21 December 2026  07:36:46 -0300 (0:00:00.962)       0:00:03.792 ******* 
2026-12-21T10:36:46.4545858Z =============================================================================== 
2026-12-21T10:36:46.4547741Z nfs : execute montagem script ------------------------------------------- 0.96s
2026-12-21T10:36:46.4548048Z nfs : Coletar variáveis de ambiente ------------------------------------- 0.63s
2026-12-21T10:36:46.4548297Z nfs : Remover arquivo exportado de volumes NFS stale -------------------- 0.62s
2026-12-21T10:36:46.4548547Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.50s
2026-12-21T10:36:46.4548797Z Verifica se o arquivo nfs_config.json existe ---------------------------- 0.45s
2026-12-21T10:36:46.4549033Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T10:36:46.4549261Z nfs : Criar variáveis --------------------------------------------------- 0.07s
2026-12-21T10:36:46.4549518Z nfs : include_tasks ----------------------------------------------------- 0.06s
2026-12-21T10:36:46.4549757Z nfs : Exibir resultado em JSON ------------------------------------------ 0.05s
2026-12-21T10:36:46.4550603Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-21T10:36:46.5576531Z ##[error]Bash exited with code '2'.
2026-12-21T10:36:46.5592216Z ##[section]Finishing: Deploy Config no JBOSS
