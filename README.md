2026-12-21T10:35:43.5849453Z ##[section]Starting: Recupera Pacote
2026-12-21T10:35:43.5853048Z ==============================================================================
2026-12-21T10:35:43.5853140Z Task         : Bash
2026-12-21T10:35:43.5853190Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T10:35:43.5853270Z Version      : 3.227.0
2026-12-21T10:35:43.5853321Z Author       : Microsoft Corporation
2026-12-21T10:35:43.5853387Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T10:35:43.5853466Z ==============================================================================
2026-12-21T10:35:43.7337098Z Generating script.
2026-12-21T10:35:43.7350957Z ========================== Starting Command Output ===========================
2026-12-21T10:35:43.7359872Z [command]/bin/bash /opt/ads-agent/_work/_temp/85082c01-6ac3-461d-8a69-bd8ede7a15e9.sh
2026-12-21T10:35:43.7444105Z + mkdir binario
2026-12-21T10:35:43.7468335Z + cd binario
2026-12-21T10:35:43.7468553Z + pwd
2026-12-21T10:35:43.7470004Z + ls
2026-12-21T10:35:43.7483110Z /opt/ads-agent/_work/r20164/a/binario
2026-12-21T10:35:43.7495926Z + echo http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.7496427Z + URL_DEPLOY=http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.7496725Z + deploys=(${URL_DEPLOY//,/ })
2026-12-21T10:35:43.7497127Z http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.7497464Z + for deploy in '"${deploys[@]}"'
2026-12-21T10:35:43.7497719Z + deploy_name=SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.7498104Z + curl http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear -o SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.7558429Z   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2026-12-21T10:35:43.7558677Z                                  Dload  Upload   Total   Spent    Left  Speed
2026-12-21T10:35:43.7558774Z 
2026-12-21T10:35:43.9806480Z   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
2026-12-21T10:35:43.9806840Z 100  125M  100  125M    0     0   558M      0 --:--:-- --:--:-- --:--:--  560M
2026-12-21T10:35:43.9819464Z ++ md5sum -b SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:44.2201283Z + HASH_RELEASE='b5ead995b0818ac59805fdbb5dd1124f *SIOPIWeb-hisocial9.0019.ear'
2026-12-21T10:35:44.2201848Z + HASH_RELEASE=b5ead995b0818ac59805fdbb5dd1124f
2026-12-21T10:35:44.2202697Z + echo b5ead995b0818ac59805fdbb5dd1124f
2026-12-21T10:35:44.2202888Z + ls
2026-12-21T10:35:44.2203021Z b5ead995b0818ac59805fdbb5dd1124f
2026-12-21T10:35:44.2227057Z SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:44.2304411Z ##[section]Finishing: Recupera Pacote


2026-12-21T10:35:43.4222563Z ##[section]Starting: Recuperando URL Pacote Nexus
2026-12-21T10:35:43.4226781Z ==============================================================================
2026-12-21T10:35:43.4226867Z Task         : Bash
2026-12-21T10:35:43.4226929Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-21T10:35:43.4227017Z Version      : 3.227.0
2026-12-21T10:35:43.4227077Z Author       : Microsoft Corporation
2026-12-21T10:35:43.4227134Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-21T10:35:43.4227221Z ==============================================================================
2026-12-21T10:35:43.5639704Z Generating script.
2026-12-21T10:35:43.5654998Z ========================== Starting Command Output ===========================
2026-12-21T10:35:43.5663762Z [command]/bin/bash /opt/ads-agent/_work/_temp/f8d09eb6-c78b-4257-93fe-bc17c3de5f34.sh
2026-12-21T10:35:43.5735064Z http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.5735544Z http://binario.caixa:8081/repository/caixa-habitacao-maven-releases/br/gov/caixa/siopi/SIOPIWeb/hisocial9.0019/SIOPIWeb-hisocial9.0019.ear
2026-12-21T10:35:43.5819812Z ##[section]Finishing: Recuperando URL Pacote Nexus



a que eu rodei agora due esse erro 


2026-12-24T14:28:00.8735668Z ##[section]Starting: Recuperando URL Pacote Nexus
2026-12-24T14:28:00.8739600Z ==============================================================================
2026-12-24T14:28:00.8739707Z Task         : Bash
2026-12-24T14:28:00.8739759Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T14:28:00.8739869Z Version      : 3.227.0
2026-12-24T14:28:00.8739925Z Author       : Microsoft Corporation
2026-12-24T14:28:00.8740000Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T14:28:00.8740084Z ==============================================================================
2026-12-24T14:28:01.0273100Z Generating script.
2026-12-24T14:28:01.0286887Z ========================== Starting Command Output ===========================
2026-12-24T14:28:01.0293397Z [command]/bin/bash /opt/ads-agent/_work/_temp/278a73bb-e8a8-41dd-a13a-8b01576f02b1.sh
2026-12-24T14:28:01.0361461Z Favor informar valor na variável VERSION_APP
2026-12-24T14:28:01.0405870Z ##[error]Bash exited with code '1'.
2026-12-24T14:28:01.0416179Z ##[section]Finishing: Recuperando URL Pacote Nexus



<img width="600" height="706" alt="image" src="https://github.com/user-attachments/assets/d93c2698-f1f5-4e0d-9ed4-69ffc537df7d" />


qual version_app clooco aqui
