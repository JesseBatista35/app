2026-12-24T12:50:39.7283364Z ##[section]Starting: Definir size como executado
2026-12-24T12:50:39.7287306Z ==============================================================================
2026-12-24T12:50:39.7287545Z Task         : Bash
2026-12-24T12:50:39.7287599Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T12:50:39.7287683Z Version      : 3.227.0
2026-12-24T12:50:39.7287736Z Author       : Microsoft Corporation
2026-12-24T12:50:39.7287798Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T12:50:39.7287893Z ==============================================================================
2026-12-24T12:50:39.8659294Z Generating script.
2026-12-24T12:50:39.8672630Z ========================== Starting Command Output ===========================
2026-12-24T12:50:39.8681822Z [command]/bin/bash /opt/ads-agent/_work/_temp/06b21d71-6d22-425e-bfbe-8985e9f8374c.sh
2026-12-24T12:50:39.8761660Z ++ echo _SIGEC-Comercial
2026-12-24T12:50:39.8761878Z ++ sed s/_//
2026-12-24T12:50:39.8785396Z + REPO=SIGEC-Comercial
2026-12-24T12:50:39.8787932Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:50:42.4066657Z 
2026-12-24T12:50:42.4067229Z PLAY [local] *******************************************************************
2026-12-24T12:50:42.4657661Z 
2026-12-24T12:50:42.4658288Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:50:42.6808363Z 
2026-12-24T12:50:42.6809117Z PLAY [local] *******************************************************************
2026-12-24T12:50:42.6847612Z 
2026-12-24T12:50:42.6848443Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:50:42.6951195Z 
2026-12-24T12:50:42.6952150Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:50:42.6983632Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:50:42.7001256Z 
2026-12-24T12:50:42.7001458Z PLAY [jboss] *******************************************************************
2026-12-24T12:50:42.7086780Z 
2026-12-24T12:50:42.7087341Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:50:42.7345956Z Thursday 24 December 2026  09:50:42 -0300 (0:00:00.393)       0:00:00.393 ***** 
2026-12-24T12:50:45.2150357Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:50:45.2150685Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:50:45.2150892Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:50:45.2151686Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:50:45.2152136Z please try again.
2026-12-24T12:50:47.1177588Z 
2026-12-24T12:50:47.1178404Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:50:47.1178969Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:50:47.1185078Z 
2026-12-24T12:50:47.1185585Z PLAY RECAP *********************************************************************
2026-12-24T12:50:47.1185823Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:50:47.1185939Z 
2026-12-24T12:50:47.1186891Z Thursday 24 December 2026  09:50:47 -0300 (0:00:04.384)       0:00:04.777 ***** 
2026-12-24T12:50:47.1187163Z =============================================================================== 
2026-12-24T12:50:47.1187977Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.38s
2026-12-24T12:50:47.1189395Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-24T12:50:47.1900607Z ##[error]Bash exited with code '4'.
2026-12-24T12:50:47.1917585Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 5) after 1000 ms
2026-12-24T12:50:48.2912043Z Generating script.
2026-12-24T12:50:48.2925220Z ========================== Starting Command Output ===========================
2026-12-24T12:50:48.2935158Z [command]/bin/bash /opt/ads-agent/_work/_temp/0bf9df58-e1d7-4eee-8e0d-1ec4c40f1153.sh
2026-12-24T12:50:48.3013495Z ++ echo _SIGEC-Comercial
2026-12-24T12:50:48.3014604Z ++ sed s/_//
2026-12-24T12:50:48.3039684Z + REPO=SIGEC-Comercial
2026-12-24T12:50:48.3040316Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:50:50.8029172Z 
2026-12-24T12:50:50.8029931Z PLAY [local] *******************************************************************
2026-12-24T12:50:50.8632669Z 
2026-12-24T12:50:50.8633255Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:50:51.0805599Z 
2026-12-24T12:50:51.0806181Z PLAY [local] *******************************************************************
2026-12-24T12:50:51.0846960Z 
2026-12-24T12:50:51.0847638Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:50:51.0952421Z 
2026-12-24T12:50:51.0953170Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:50:51.0986203Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:50:51.1005069Z 
2026-12-24T12:50:51.1005449Z PLAY [jboss] *******************************************************************
2026-12-24T12:50:51.1094084Z 
2026-12-24T12:50:51.1094852Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:50:51.1359797Z Thursday 24 December 2026  09:50:51 -0300 (0:00:00.397)       0:00:00.397 ***** 
2026-12-24T12:50:53.1863094Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:50:53.1863372Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:50:53.1863589Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:50:53.1863994Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:50:53.1864161Z please try again.
2026-12-24T12:50:55.1876733Z 
2026-12-24T12:50:55.1877529Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:50:55.1878993Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:50:55.1883137Z 
2026-12-24T12:50:55.1883531Z PLAY RECAP *********************************************************************
2026-12-24T12:50:55.1884104Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:50:55.1884291Z 
2026-12-24T12:50:55.1885228Z Thursday 24 December 2026  09:50:55 -0300 (0:00:04.052)       0:00:04.450 ***** 
2026-12-24T12:50:55.1885560Z =============================================================================== 
2026-12-24T12:50:55.1886156Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.05s
2026-12-24T12:50:55.1886395Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-24T12:50:55.2589328Z ##[error]Bash exited with code '4'.
2026-12-24T12:50:55.2627390Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 5) after 4000 ms
2026-12-24T12:50:59.3823811Z Generating script.
2026-12-24T12:50:59.3837337Z ========================== Starting Command Output ===========================
2026-12-24T12:50:59.3846431Z [command]/bin/bash /opt/ads-agent/_work/_temp/a8304aa2-0d92-45a1-8165-a3bc85daf757.sh
2026-12-24T12:50:59.3932196Z ++ echo _SIGEC-Comercial
2026-12-24T12:50:59.3933258Z ++ sed s/_//
2026-12-24T12:50:59.3955039Z + REPO=SIGEC-Comercial
2026-12-24T12:50:59.3958911Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:51:01.9067879Z 
2026-12-24T12:51:01.9068651Z PLAY [local] *******************************************************************
2026-12-24T12:51:01.9721204Z 
2026-12-24T12:51:01.9721819Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:51:02.1969918Z 
2026-12-24T12:51:02.1970484Z PLAY [local] *******************************************************************
2026-12-24T12:51:02.2010463Z 
2026-12-24T12:51:02.2011299Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:51:02.2115611Z 
2026-12-24T12:51:02.2116378Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:51:02.2148069Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:51:02.2165792Z 
2026-12-24T12:51:02.2165977Z PLAY [jboss] *******************************************************************
2026-12-24T12:51:02.2250685Z 
2026-12-24T12:51:02.2251128Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:51:02.2531741Z Thursday 24 December 2026  09:51:02 -0300 (0:00:00.413)       0:00:00.413 ***** 
2026-12-24T12:51:04.4715621Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:51:04.4716046Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:51:04.4716366Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:51:04.4716790Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:51:04.4717089Z please try again.
2026-12-24T12:51:06.4512652Z 
2026-12-24T12:51:06.4513865Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:51:06.4514461Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:51:06.4521114Z 
2026-12-24T12:51:06.4521424Z PLAY RECAP *********************************************************************
2026-12-24T12:51:06.4522409Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:51:06.4522527Z 
2026-12-24T12:51:06.4522818Z Thursday 24 December 2026  09:51:06 -0300 (0:00:04.199)       0:00:04.612 ***** 
2026-12-24T12:51:06.4523030Z =============================================================================== 
2026-12-24T12:51:06.4523297Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.20s
2026-12-24T12:51:06.4523504Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-24T12:51:06.5214324Z ##[error]Bash exited with code '4'.
2026-12-24T12:51:06.5254032Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 3 out of 5) after 9000 ms
2026-12-24T12:51:15.6253794Z Generating script.
2026-12-24T12:51:15.6267238Z ========================== Starting Command Output ===========================
2026-12-24T12:51:15.6276387Z [command]/bin/bash /opt/ads-agent/_work/_temp/93238f37-57ca-486c-a4eb-ba2f806e6c5f.sh
2026-12-24T12:51:15.6359623Z ++ echo _SIGEC-Comercial
2026-12-24T12:51:15.6360243Z ++ sed s/_//
2026-12-24T12:51:15.6382238Z + REPO=SIGEC-Comercial
2026-12-24T12:51:15.6384424Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:51:18.1519255Z 
2026-12-24T12:51:18.1519916Z PLAY [local] *******************************************************************
2026-12-24T12:51:18.2129109Z 
2026-12-24T12:51:18.2129707Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:51:18.4176486Z 
2026-12-24T12:51:18.4177107Z PLAY [local] *******************************************************************
2026-12-24T12:51:18.4216587Z 
2026-12-24T12:51:18.4217370Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:51:18.4319665Z 
2026-12-24T12:51:18.4320315Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:51:18.4351631Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:51:18.4368995Z 
2026-12-24T12:51:18.4369252Z PLAY [jboss] *******************************************************************
2026-12-24T12:51:18.4453966Z 
2026-12-24T12:51:18.4454392Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:51:18.4713765Z Thursday 24 December 2026  09:51:18 -0300 (0:00:00.380)       0:00:00.380 ***** 
2026-12-24T12:51:21.2261343Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:51:21.2261642Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:51:21.2261860Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:51:21.2262386Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:51:21.2262547Z please try again.
2026-12-24T12:51:22.8769647Z 
2026-12-24T12:51:22.8770428Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:51:22.8770981Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:51:22.8777337Z 
2026-12-24T12:51:22.8777548Z PLAY RECAP *********************************************************************
2026-12-24T12:51:22.8777841Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:51:22.8778009Z 
2026-12-24T12:51:22.8779056Z Thursday 24 December 2026  09:51:22 -0300 (0:00:04.406)       0:00:04.787 ***** 
2026-12-24T12:51:22.8779263Z =============================================================================== 
2026-12-24T12:51:22.8779815Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.41s
2026-12-24T12:51:22.8780299Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-24T12:51:22.9484222Z ##[error]Bash exited with code '4'.
2026-12-24T12:51:22.9523448Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 4 out of 5) after 16000 ms
2026-12-24T12:51:39.0766522Z Generating script.
2026-12-24T12:51:39.0783342Z ========================== Starting Command Output ===========================
2026-12-24T12:51:39.0794630Z [command]/bin/bash /opt/ads-agent/_work/_temp/6ef7a0a7-fc13-416c-8f10-21d5a1b25cbf.sh
2026-12-24T12:51:39.0886384Z ++ echo _SIGEC-Comercial
2026-12-24T12:51:39.0888053Z ++ sed s/_//
2026-12-24T12:51:39.0909317Z + REPO=SIGEC-Comercial
2026-12-24T12:51:39.0911550Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:51:41.5372968Z 
2026-12-24T12:51:41.5373578Z PLAY [local] *******************************************************************
2026-12-24T12:51:41.5978675Z 
2026-12-24T12:51:41.5979272Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:51:41.8023589Z 
2026-12-24T12:51:41.8024234Z PLAY [local] *******************************************************************
2026-12-24T12:51:41.8068592Z 
2026-12-24T12:51:41.8069342Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:51:41.8174769Z 
2026-12-24T12:51:41.8175473Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:51:41.8206676Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:51:41.8225004Z 
2026-12-24T12:51:41.8225428Z PLAY [jboss] *******************************************************************
2026-12-24T12:51:41.8304989Z 
2026-12-24T12:51:41.8305589Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:51:41.8557578Z Thursday 24 December 2026  09:51:41 -0300 (0:00:00.381)       0:00:00.381 ***** 
2026-12-24T12:51:44.4256808Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:51:44.4257225Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:51:44.4257574Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:51:44.4258188Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:51:44.4258471Z please try again.
2026-12-24T12:51:46.5723649Z 
2026-12-24T12:51:46.5724473Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:51:46.5726724Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:51:46.5736104Z 
2026-12-24T12:51:46.5736306Z PLAY RECAP *********************************************************************
2026-12-24T12:51:46.5737341Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:51:46.5737551Z 
2026-12-24T12:51:46.5737933Z Thursday 24 December 2026  09:51:46 -0300 (0:00:04.718)       0:00:05.099 ***** 
2026-12-24T12:51:46.5738158Z =============================================================================== 
2026-12-24T12:51:46.5738592Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.72s
2026-12-24T12:51:46.5739218Z Playbook run took 0 days, 0 hours, 0 minutes, 5 seconds
2026-12-24T12:51:46.6494275Z ##[error]Bash exited with code '4'.
2026-12-24T12:51:46.6545703Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 5 out of 5) after 25000 ms
2026-12-24T12:52:11.7574021Z Generating script.
2026-12-24T12:52:11.7587745Z ========================== Starting Command Output ===========================
2026-12-24T12:52:11.7597432Z [command]/bin/bash /opt/ads-agent/_work/_temp/60ff5879-3854-4b4d-a4fa-a84519a1f09e.sh
2026-12-24T12:52:11.7679568Z ++ echo _SIGEC-Comercial
2026-12-24T12:52:11.7681218Z ++ sed s/_//
2026-12-24T12:52:11.7703572Z + REPO=SIGEC-Comercial
2026-12-24T12:52:11.7705857Z + ansible-playbook /opt/ads-agent/_work/r20316/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r20316/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-24T12:52:14.2161548Z 
2026-12-24T12:52:14.2162343Z PLAY [local] *******************************************************************
2026-12-24T12:52:14.2783178Z 
2026-12-24T12:52:14.2783801Z PLAY [Configurando o DNS] ******************************************************
2026-12-24T12:52:14.4965118Z 
2026-12-24T12:52:14.4965723Z PLAY [local] *******************************************************************
2026-12-24T12:52:14.5008608Z 
2026-12-24T12:52:14.5009676Z PLAY [Verificando serviços] ****************************************************
2026-12-24T12:52:14.5116741Z 
2026-12-24T12:52:14.5117478Z PLAY [Configuração LDAP] *******************************************************
2026-12-24T12:52:14.5150267Z [WARNING]: Found variable using reserved name: when
2026-12-24T12:52:14.5167768Z 
2026-12-24T12:52:14.5168571Z PLAY [jboss] *******************************************************************
2026-12-24T12:52:14.5253772Z 
2026-12-24T12:52:14.5254359Z PLAY [Stack Jboss] *************************************************************
2026-12-24T12:52:14.5521556Z Thursday 24 December 2026  09:52:14 -0300 (0:00:00.398)       0:00:00.398 ***** 
2026-12-24T12:52:16.6559174Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-24T12:52:16.6559449Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-24T12:52:16.6559654Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-24T12:52:16.6562951Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-24T12:52:16.6563190Z please try again.
2026-12-24T12:52:18.8567770Z 
2026-12-24T12:52:18.8568777Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-24T12:52:18.8569608Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-24T12:52:18.8573824Z 
2026-12-24T12:52:18.8574031Z PLAY RECAP *********************************************************************
2026-12-24T12:52:18.8574631Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T12:52:18.8574731Z 
2026-12-24T12:52:18.8575265Z Thursday 24 December 2026  09:52:18 -0300 (0:00:04.305)       0:00:04.704 ***** 
2026-12-24T12:52:18.8575562Z =============================================================================== 
2026-12-24T12:52:18.8576487Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.31s
2026-12-24T12:52:18.8576754Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-24T12:52:18.9325173Z ##[error]Bash exited with code '4'.
2026-12-24T12:52:18.9379033Z ##[section]Finishing: Definir size como executado



Eu rodei denovo,

vamos amadna essa demanda par ainfraestrutura. né?
