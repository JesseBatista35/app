2026-12-23T23:41:08.3753630Z ##[section]Starting: Definir size como executado
2026-12-23T23:41:08.3762611Z ==============================================================================
2026-12-23T23:41:08.3762714Z Task         : Bash
2026-12-23T23:41:08.3762919Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T23:41:08.3762997Z Version      : 3.227.0
2026-12-23T23:41:08.3763065Z Author       : Microsoft Corporation
2026-12-23T23:41:08.3763128Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T23:41:08.3763367Z ==============================================================================
2026-12-23T23:41:08.5202776Z Generating script.
2026-12-23T23:41:08.5216809Z ========================== Starting Command Output ===========================
2026-12-23T23:41:08.5225515Z [command]/bin/bash /opt/ads-agent/_work/_temp/c707f654-9fb9-4d82-a964-603006c36bb8.sh
2026-12-23T23:41:08.5304120Z ++ echo _SIGEC-Comercial
2026-12-23T23:41:08.5305136Z ++ sed s/_//
2026-12-23T23:41:08.5330362Z + REPO=SIGEC-Comercial
2026-12-23T23:41:08.5331449Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:41:10.7510916Z 
2026-12-23T23:41:10.7511512Z PLAY [local] *******************************************************************
2026-12-23T23:41:10.8051138Z 
2026-12-23T23:41:10.8052011Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:41:10.9937727Z 
2026-12-23T23:41:10.9938294Z PLAY [local] *******************************************************************
2026-12-23T23:41:10.9969687Z 
2026-12-23T23:41:10.9970192Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:41:11.0064123Z 
2026-12-23T23:41:11.0065153Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:41:11.0094199Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:41:11.0110012Z 
2026-12-23T23:41:11.0110390Z PLAY [jboss] *******************************************************************
2026-12-23T23:41:11.0183453Z 
2026-12-23T23:41:11.0183773Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:41:11.0417674Z Wednesday 23 December 2026  20:41:11 -0300 (0:00:00.349)       0:00:00.349 **** 
2026-12-23T23:41:13.1539694Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:41:13.1539966Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:41:13.1540178Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:41:13.1540588Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:41:13.1540784Z please try again.
2026-12-23T23:41:14.7025710Z 
2026-12-23T23:41:14.7026506Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:41:14.7027191Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:41:14.7032425Z 
2026-12-23T23:41:14.7032966Z PLAY RECAP *********************************************************************
2026-12-23T23:41:14.7033475Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:41:14.7033773Z 
2026-12-23T23:41:14.7034385Z Wednesday 23 December 2026  20:41:14 -0300 (0:00:03.661)       0:00:04.011 **** 
2026-12-23T23:41:14.7034622Z =============================================================================== 
2026-12-23T23:41:14.7035398Z Verifica ser o Jboss já foi instalado ----------------------------------- 3.66s
2026-12-23T23:41:14.7035595Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-23T23:41:14.7638766Z ##[error]Bash exited with code '4'.
2026-12-23T23:41:14.7649740Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 5) after 1000 ms
2026-12-23T23:41:15.8683944Z Generating script.
2026-12-23T23:41:15.8699868Z ========================== Starting Command Output ===========================
2026-12-23T23:41:15.8704892Z [command]/bin/bash /opt/ads-agent/_work/_temp/c64d6362-b3c3-4a39-9ddb-cd768a9c701e.sh
2026-12-23T23:41:15.8778479Z ++ echo _SIGEC-Comercial
2026-12-23T23:41:15.8780296Z ++ sed s/_//
2026-12-23T23:41:15.8796978Z + REPO=SIGEC-Comercial
2026-12-23T23:41:15.8799419Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:41:18.0673550Z 
2026-12-23T23:41:18.0674132Z PLAY [local] *******************************************************************
2026-12-23T23:41:18.1194537Z 
2026-12-23T23:41:18.1195313Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:41:18.3040258Z 
2026-12-23T23:41:18.3040839Z PLAY [local] *******************************************************************
2026-12-23T23:41:18.3075002Z 
2026-12-23T23:41:18.3075687Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:41:18.3168650Z 
2026-12-23T23:41:18.3169158Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:41:18.3200439Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:41:18.3214915Z 
2026-12-23T23:41:18.3215361Z PLAY [jboss] *******************************************************************
2026-12-23T23:41:18.3291256Z 
2026-12-23T23:41:18.3291645Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:41:18.3525262Z Wednesday 23 December 2026  20:41:18 -0300 (0:00:00.345)       0:00:00.345 **** 
2026-12-23T23:41:20.4128791Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:41:20.4129057Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:41:20.4129295Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:41:20.4129705Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:41:20.4129873Z please try again.
2026-12-23T23:41:21.9199577Z 
2026-12-23T23:41:21.9200386Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:41:21.9201007Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:41:21.9205990Z 
2026-12-23T23:41:21.9206288Z PLAY RECAP *********************************************************************
2026-12-23T23:41:21.9206596Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:41:21.9206910Z 
2026-12-23T23:41:21.9207511Z Wednesday 23 December 2026  20:41:21 -0300 (0:00:03.568)       0:00:03.913 **** 
2026-12-23T23:41:21.9207731Z =============================================================================== 
2026-12-23T23:41:21.9208231Z Verifica ser o Jboss já foi instalado ----------------------------------- 3.57s
2026-12-23T23:41:21.9208798Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-23T23:41:21.9805479Z ##[error]Bash exited with code '4'.
2026-12-23T23:41:21.9839230Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 5) after 4000 ms
2026-12-23T23:41:26.0773157Z Generating script.
2026-12-23T23:41:26.0785319Z ========================== Starting Command Output ===========================
2026-12-23T23:41:26.0793758Z [command]/bin/bash /opt/ads-agent/_work/_temp/717bea85-8ec8-4a04-83f3-b379835cf6ea.sh
2026-12-23T23:41:26.0867340Z ++ echo _SIGEC-Comercial
2026-12-23T23:41:26.0868273Z ++ sed s/_//
2026-12-23T23:41:26.0887263Z + REPO=SIGEC-Comercial
2026-12-23T23:41:26.0889437Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:41:28.2578583Z 
2026-12-23T23:41:28.2579206Z PLAY [local] *******************************************************************
2026-12-23T23:41:28.3114205Z 
2026-12-23T23:41:28.3114839Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:41:28.5012697Z 
2026-12-23T23:41:28.5013265Z PLAY [local] *******************************************************************
2026-12-23T23:41:28.5050728Z 
2026-12-23T23:41:28.5051171Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:41:28.5150149Z 
2026-12-23T23:41:28.5150498Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:41:28.5183563Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:41:28.5201205Z 
2026-12-23T23:41:28.5201477Z PLAY [jboss] *******************************************************************
2026-12-23T23:41:28.5286519Z 
2026-12-23T23:41:28.5287239Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:41:28.5535876Z Wednesday 23 December 2026  20:41:28 -0300 (0:00:00.355)       0:00:00.355 **** 
2026-12-23T23:41:30.4654016Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:41:30.4654485Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:41:30.4655156Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:41:30.4655618Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:41:30.4655816Z please try again.
2026-12-23T23:41:32.3431865Z 
2026-12-23T23:41:32.3433091Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:41:32.3434195Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:41:32.3438420Z 
2026-12-23T23:41:32.3439077Z PLAY RECAP *********************************************************************
2026-12-23T23:41:32.3439375Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:41:32.3439480Z 
2026-12-23T23:41:32.3440859Z Wednesday 23 December 2026  20:41:32 -0300 (0:00:03.790)       0:00:04.146 **** 
2026-12-23T23:41:32.3441142Z =============================================================================== 
2026-12-23T23:41:32.3441416Z Verifica ser o Jboss já foi instalado ----------------------------------- 3.79s
2026-12-23T23:41:32.3441613Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-23T23:41:32.4104052Z ##[error]Bash exited with code '4'.
2026-12-23T23:41:32.4136939Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 3 out of 5) after 9000 ms
2026-12-23T23:41:41.5083254Z Generating script.
2026-12-23T23:41:41.5094920Z ========================== Starting Command Output ===========================
2026-12-23T23:41:41.5103317Z [command]/bin/bash /opt/ads-agent/_work/_temp/48841ded-dd6c-4c92-be00-a4e171bbfe04.sh
2026-12-23T23:41:41.5175564Z ++ echo _SIGEC-Comercial
2026-12-23T23:41:41.5176585Z ++ sed s/_//
2026-12-23T23:41:41.5195607Z + REPO=SIGEC-Comercial
2026-12-23T23:41:41.5196508Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:41:43.6968536Z 
2026-12-23T23:41:43.6969603Z PLAY [local] *******************************************************************
2026-12-23T23:41:43.7471046Z 
2026-12-23T23:41:43.7472024Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:41:43.9346498Z 
2026-12-23T23:41:43.9347416Z PLAY [local] *******************************************************************
2026-12-23T23:41:43.9380594Z 
2026-12-23T23:41:43.9381053Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:41:43.9466968Z 
2026-12-23T23:41:43.9467821Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:41:43.9500437Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:41:43.9515636Z 
2026-12-23T23:41:43.9516055Z PLAY [jboss] *******************************************************************
2026-12-23T23:41:43.9590358Z 
2026-12-23T23:41:43.9590720Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:41:43.9822807Z Wednesday 23 December 2026  20:41:43 -0300 (0:00:00.344)       0:00:00.344 **** 
2026-12-23T23:41:45.9497889Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:41:45.9498507Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:41:45.9499156Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:41:45.9499608Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:41:45.9499780Z please try again.
2026-12-23T23:41:47.6941695Z 
2026-12-23T23:41:47.6942697Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:41:47.6943572Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:41:47.6947592Z 
2026-12-23T23:41:47.6948313Z PLAY RECAP *********************************************************************
2026-12-23T23:41:47.6948621Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:41:47.6948803Z 
2026-12-23T23:41:47.6949167Z Wednesday 23 December 2026  20:41:47 -0300 (0:00:03.712)       0:00:04.056 **** 
2026-12-23T23:41:47.6949452Z =============================================================================== 
2026-12-23T23:41:47.6949726Z Verifica ser o Jboss já foi instalado ----------------------------------- 3.71s
2026-12-23T23:41:47.6949987Z Playbook run took 0 days, 0 hours, 0 minutes, 4 seconds
2026-12-23T23:41:47.7531152Z ##[error]Bash exited with code '4'.
2026-12-23T23:41:47.7564209Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 4 out of 5) after 16000 ms
2026-12-23T23:42:03.8452549Z Generating script.
2026-12-23T23:42:03.8465176Z ========================== Starting Command Output ===========================
2026-12-23T23:42:03.8474145Z [command]/bin/bash /opt/ads-agent/_work/_temp/03b3b923-d24f-4861-9fa5-b37cfe8ea7f0.sh
2026-12-23T23:42:03.8544524Z ++ echo _SIGEC-Comercial
2026-12-23T23:42:03.8546018Z ++ sed s/_//
2026-12-23T23:42:03.8566050Z + REPO=SIGEC-Comercial
2026-12-23T23:42:03.8568625Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:42:06.0729307Z 
2026-12-23T23:42:06.0729835Z PLAY [local] *******************************************************************
2026-12-23T23:42:06.1221145Z 
2026-12-23T23:42:06.1221697Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:42:06.3152516Z 
2026-12-23T23:42:06.3153080Z PLAY [local] *******************************************************************
2026-12-23T23:42:06.3187019Z 
2026-12-23T23:42:06.3187764Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:42:06.3273609Z 
2026-12-23T23:42:06.3273966Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:42:06.3302997Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:42:06.3318372Z 
2026-12-23T23:42:06.3318892Z PLAY [jboss] *******************************************************************
2026-12-23T23:42:06.3392144Z 
2026-12-23T23:42:06.3392726Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:42:06.3629140Z Wednesday 23 December 2026  20:42:06 -0300 (0:00:00.348)       0:00:00.348 **** 
2026-12-23T23:42:09.0130591Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:42:09.0131286Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:42:09.0131790Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:42:09.0132814Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:42:09.0133044Z please try again.
2026-12-23T23:42:11.2529094Z 
2026-12-23T23:42:11.2530137Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:42:11.2530997Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:42:11.2535688Z 
2026-12-23T23:42:11.2536078Z PLAY RECAP *********************************************************************
2026-12-23T23:42:11.2536937Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:42:11.2537287Z 
2026-12-23T23:42:11.2537672Z Wednesday 23 December 2026  20:42:11 -0300 (0:00:04.891)       0:00:05.239 **** 
2026-12-23T23:42:11.2537897Z =============================================================================== 
2026-12-23T23:42:11.2538410Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.89s
2026-12-23T23:42:11.2538883Z Playbook run took 0 days, 0 hours, 0 minutes, 5 seconds
2026-12-23T23:42:11.3102730Z ##[error]Bash exited with code '4'.
2026-12-23T23:42:11.3141973Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 5 out of 5) after 25000 ms
2026-12-23T23:42:36.4097529Z Generating script.
2026-12-23T23:42:36.4110283Z ========================== Starting Command Output ===========================
2026-12-23T23:42:36.4120102Z [command]/bin/bash /opt/ads-agent/_work/_temp/71853e66-f5db-4336-b123-bcb7f4d8e607.sh
2026-12-23T23:42:36.4190582Z ++ echo _SIGEC-Comercial
2026-12-23T23:42:36.4191811Z ++ sed s/_//
2026-12-23T23:42:36.4210711Z + REPO=SIGEC-Comercial
2026-12-23T23:42:36.4213798Z + ansible-playbook /opt/ads-agent/_work/r18864/a/esteira-jboss-vm-v2/site.yml --tags size_executado -e sistema_ambiente=tqs -e sistema_nome=sigec-comercial-web -e site=ctc_nprd -e quantidade_vm=1 -e centralizadora_operacoes=7259 -e centralizadora_desenvolvimento=7390 -e default_working_directory_tfs=/opt/ads-agent/_work/r18864/a -e build_repository_name_tfs=SIGEC-Comercial
2026-12-23T23:42:38.6316320Z 
2026-12-23T23:42:38.6317036Z PLAY [local] *******************************************************************
2026-12-23T23:42:38.6817280Z 
2026-12-23T23:42:38.8681096Z PLAY [Configurando o DNS] ******************************************************
2026-12-23T23:42:38.8681246Z 
2026-12-23T23:42:38.8681431Z PLAY [local] *******************************************************************
2026-12-23T23:42:38.8713874Z 
2026-12-23T23:42:38.8714640Z PLAY [Verificando serviços] ****************************************************
2026-12-23T23:42:38.8801713Z 
2026-12-23T23:42:38.8802233Z PLAY [Configuração LDAP] *******************************************************
2026-12-23T23:42:38.8831384Z [WARNING]: Found variable using reserved name: when
2026-12-23T23:42:38.8847087Z 
2026-12-23T23:42:38.8847386Z PLAY [jboss] *******************************************************************
2026-12-23T23:42:38.8922769Z 
2026-12-23T23:42:38.8923300Z PLAY [Stack Jboss] *************************************************************
2026-12-23T23:42:38.9157387Z Wednesday 23 December 2026  20:42:38 -0300 (0:00:00.344)       0:00:00.344 **** 
2026-12-23T23:42:41.4345440Z [WARNING]: Unhandled error in Python interpreter discovery for host
2026-12-23T23:42:41.4346014Z caddeapllx1893.agil.nprd.caixa.gov.br: Invalid/incorrect username/password.
2026-12-23T23:42:41.4346801Z Skipping remaining 3 retries to prevent account lockout: Warning: Permanently
2026-12-23T23:42:41.4347275Z added '10.116.198.157' (ECDSA) to the list of known hosts.  Permission denied,
2026-12-23T23:42:41.4347455Z please try again.
2026-12-23T23:42:43.7282925Z 
2026-12-23T23:42:43.7284028Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-23T23:42:43.7285151Z fatal: [caddeapllx1893.agil.nprd.caixa.gov.br]: UNREACHABLE! => {"changed": false, "msg": "Invalid/incorrect username/password. Skipping remaining 3 retries to prevent account lockout: Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.\r\nPermission denied, please try again.", "unreachable": true}
2026-12-23T23:42:43.7289887Z 
2026-12-23T23:42:43.7291372Z PLAY RECAP *********************************************************************
2026-12-23T23:42:43.7291908Z caddeapllx1893.agil.nprd.caixa.gov.br : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T23:42:43.7292180Z 
2026-12-23T23:42:43.7292706Z Wednesday 23 December 2026  20:42:43 -0300 (0:00:04.813)       0:00:05.157 **** 
2026-12-23T23:42:43.7293176Z =============================================================================== 
2026-12-23T23:42:43.7293748Z Verifica ser o Jboss já foi instalado ----------------------------------- 4.81s
2026-12-23T23:42:43.7294183Z Playbook run took 0 days, 0 hours, 0 minutes, 5 seconds
2026-12-23T23:42:43.7847461Z ##[error]Bash exited with code '4'.
2026-12-23T23:42:43.7881027Z ##[section]Finishing: Definir size como executado
