2026-12-22T20:21:22.0742454Z ##[section]Starting: Check Deployments [JBOSS]
2026-12-22T20:21:22.0746211Z ==============================================================================
2026-12-22T20:21:22.0746298Z Task         : Bash
2026-12-22T20:21:22.0746355Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T20:21:22.0746426Z Version      : 3.227.0
2026-12-22T20:21:22.0746495Z Author       : Microsoft Corporation
2026-12-22T20:21:22.0746551Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T20:21:22.0746642Z ==============================================================================
2026-12-22T20:21:22.2111040Z Generating script.
2026-12-22T20:21:22.2118972Z Script contents:
2026-12-22T20:21:22.2119566Z ansible-playbook /opt/ads-agent/_work/r19936/a/esteira-jboss-vm-v2/site.yml --tags check_deployments -e sistema_ambiente=des -e sistema_nome=sigec-portabilidade2-batch -e site=ctc_nprd
2026-12-22T20:21:22.2124915Z ========================== Starting Command Output ===========================
2026-12-22T20:21:22.2132843Z [command]/bin/bash /opt/ads-agent/_work/_temp/ab3ed8bd-448f-416b-864e-28f0c506d8a8.sh
2026-12-22T20:21:24.7822456Z 
2026-12-22T20:21:24.7823044Z PLAY [local] *******************************************************************
2026-12-22T20:21:24.8414279Z 
2026-12-22T20:21:24.8414857Z PLAY [Configurando o DNS] ******************************************************
2026-12-22T20:21:25.0495497Z 
2026-12-22T20:21:25.0496182Z PLAY [local] *******************************************************************
2026-12-22T20:21:25.0540471Z 
2026-12-22T20:21:25.0540994Z PLAY [Verificando serviços] ****************************************************
2026-12-22T20:21:25.0646998Z 
2026-12-22T20:21:25.0647688Z PLAY [Configuração LDAP] *******************************************************
2026-12-22T20:21:25.0680190Z [WARNING]: Found variable using reserved name: when
2026-12-22T20:21:25.0696464Z 
2026-12-22T20:21:25.0697246Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.0788417Z 
2026-12-22T20:21:25.0788977Z PLAY [Stack Jboss] *************************************************************
2026-12-22T20:21:25.1052788Z Tuesday 22 December 2026  17:21:25 -0300 (0:00:00.386)       0:00:00.386 ****** 
2026-12-22T20:21:25.7495766Z 
2026-12-22T20:21:25.7496841Z TASK [Verifica ser o Jboss já foi instalado] ***********************************
2026-12-22T20:21:25.7497627Z [DEPRECATION WARNING]: Distribution rhel 9.9 on host 
2026-12-22T20:21:25.7497967Z caddeapllx2899.agil.nprd.caixa.gov.br should use /usr/libexec/platform-python, 
2026-12-22T20:21:25.7498227Z but is using /usr/bin/python for backward compatibility with prior Ansible 
2026-12-22T20:21:25.7498488Z releases. A future Ansible release will default to using the discovered 
2026-12-22T20:21:25.7498748Z platform python for this host. See https://docs.ansible.com/ansible/2.9/referen
2026-12-22T20:21:25.7498932Z ce_appendices/interpreter_discovery.html for more information. This feature 
2026-12-22T20:21:25.7499120Z will be removed in version 2.12. Deprecation warnings can be disabled by 
2026-12-22T20:21:25.7499330Z setting deprecation_warnings=False in ansible.cfg.
2026-12-22T20:21:25.7501475Z ok: [caddeapllx2899.agil.nprd.caixa.gov.br]
2026-12-22T20:21:25.7530680Z 
2026-12-22T20:21:25.7531251Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7587809Z 
2026-12-22T20:21:25.7588277Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7637896Z 
2026-12-22T20:21:25.7638338Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7666492Z 
2026-12-22T20:21:25.7666996Z PLAY [Copiando deployments adicionais] *****************************************
2026-12-22T20:21:25.7693086Z 
2026-12-22T20:21:25.7693332Z PLAY [Copiando modules adicionais] *********************************************
2026-12-22T20:21:25.7722218Z 
2026-12-22T20:21:25.7723244Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7758346Z 
2026-12-22T20:21:25.7758646Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7794958Z 
2026-12-22T20:21:25.7795473Z PLAY [jboss] *******************************************************************
2026-12-22T20:21:25.7847280Z Tuesday 22 December 2026  17:21:25 -0300 (0:00:00.679)       0:00:01.066 ****** 
2026-12-22T20:21:26.2178315Z 
2026-12-22T20:21:26.2179409Z TASK [Wait for Jboss Management port] ******************************************
2026-12-22T20:21:26.2179654Z ok: [caddeapllx2899.agil.nprd.caixa.gov.br]
2026-12-22T20:21:26.2214470Z Tuesday 22 December 2026  17:21:26 -0300 (0:00:00.436)       0:00:01.503 ****** 
2026-12-22T20:21:27.0961707Z 
2026-12-22T20:21:27.0962825Z TASK [Check if Jboss is Running] ***********************************************
2026-12-22T20:21:27.0965514Z ok: [caddeapllx2899.agil.nprd.caixa.gov.br]
2026-12-22T20:21:27.1000235Z Tuesday 22 December 2026  17:21:27 -0300 (0:00:00.878)       0:00:02.381 ****** 
2026-12-22T20:21:27.7020873Z 
2026-12-22T20:21:27.7021461Z TASK [Check Deployment details looking for status OK] **************************
2026-12-22T20:21:27.7022285Z ok: [caddeapllx2899.agil.nprd.caixa.gov.br]
2026-12-22T20:21:27.7058005Z Tuesday 22 December 2026  17:21:27 -0300 (0:00:00.605)       0:00:02.987 ****** 
2026-12-22T20:21:28.2071588Z 
2026-12-22T20:21:28.2072331Z TASK [Procura pacotes com falha ou undeployed] *********************************
2026-12-22T20:21:28.2072516Z ok: [caddeapllx2899.agil.nprd.caixa.gov.br]
2026-12-22T20:21:28.2113215Z Tuesday 22 December 2026  17:21:28 -0300 (0:00:00.505)       0:00:03.493 ****** 
2026-12-22T20:21:28.2729951Z 
2026-12-22T20:21:28.2730971Z TASK [Valida deployments] ******************************************************
2026-12-22T20:21:28.2731207Z fatal: [caddeapllx2899.agil.nprd.caixa.gov.br]: FAILED! => {
2026-12-22T20:21:28.2731373Z     "assertion": "files_failed.matched == 0", 
2026-12-22T20:21:28.2731530Z     "changed": false, 
2026-12-22T20:21:28.2731658Z     "evaluated_to": false, 
2026-12-22T20:21:28.2732160Z     "msg": "Deployments com problema: [u'/opt/jboss-eap/standalone/deployments/gec-ear.ear.undeployed']"
2026-12-22T20:21:28.2732343Z }
2026-12-22T20:21:28.2737649Z 
2026-12-22T20:21:28.2738255Z PLAY RECAP *********************************************************************
2026-12-22T20:21:28.2738535Z caddeapllx2899.agil.nprd.caixa.gov.br : ok=5    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
2026-12-22T20:21:28.2738701Z 
2026-12-22T20:21:28.2739531Z Tuesday 22 December 2026  17:21:28 -0300 (0:00:00.062)       0:00:03.555 ****** 
2026-12-22T20:21:28.2740076Z =============================================================================== 
2026-12-22T20:21:28.2740534Z Check if Jboss is Running ----------------------------------------------- 0.88s
2026-12-22T20:21:28.2740824Z Verifica ser o Jboss já foi instalado ----------------------------------- 0.68s
2026-12-22T20:21:28.2741096Z Check Deployment details looking for status OK -------------------------- 0.61s
2026-12-22T20:21:28.2741351Z Procura pacotes com falha ou undeployed --------------------------------- 0.51s
2026-12-22T20:21:28.2741600Z Wait for Jboss Management port ------------------------------------------ 0.44s
2026-12-22T20:21:28.2741994Z Valida deployments ------------------------------------------------------ 0.06s
2026-12-22T20:21:28.2742398Z Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
2026-12-22T20:21:28.3511624Z ##[error]Bash exited with code '2'.
2026-12-22T20:21:28.3523667Z ##[section]Finishing: Check Deployments [JBOSS]





deu pau

2026-12-22T20:17:58.3037819Z ##[section]Starting: Recuperando URL Pacote Nexus
2026-12-22T20:17:58.3041557Z ==============================================================================
2026-12-22T20:17:58.3041653Z Task         : Bash
2026-12-22T20:17:58.3041714Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-22T20:17:58.3041785Z Version      : 3.227.0
2026-12-22T20:17:58.3041846Z Author       : Microsoft Corporation
2026-12-22T20:17:58.3041996Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-22T20:17:58.3042093Z ==============================================================================
2026-12-22T20:17:58.4364200Z Generating script.
2026-12-22T20:17:58.4377372Z ========================== Starting Command Output ===========================
2026-12-22T20:17:58.4386145Z [command]/bin/bash /opt/ads-agent/_work/_temp/ef2efb1c-5533-45b4-9b6a-e1605168acab.sh
2026-12-22T20:17:58.4460976Z http://binario.caixa:8081/repository/releases/br/gov/caixa/sigec/gec-ear/4.54.2-batch-SNAPSHOT/gec-ear-4.54.2-batch-SNAPSHOT.ear
2026-12-22T20:17:58.4461589Z http://binario.caixa:8081/repository/releases/br/gov/caixa/sigec/gec-ear/4.54.2-batch-SNAPSHOT/gec-ear-4.54.2-batch-SNAPSHOT.ear
2026-12-22T20:17:58.4545232Z ##[section]Finishing: Recuperando URL Pacote Nexus



fou o diego que rodu qual a versao ele preencheu la para poder dar cert?

