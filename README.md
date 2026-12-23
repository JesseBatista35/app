Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082707146
Criado em	 19/12/2026 04:28:09
Criado por	 P550113
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Conforme validação, o Vault foi criado com o bloco SITRF_DES e o alias CLIENT_SECRET_CLI_SER_TRF.

A referência gerada é:

${VAULT::SITRF_DES::CLIENT_SECRET_CLI_SER_TRF::1}

Ressaltamos que cabe ao solicitante realizar as verificações necessárias no arquivo standalone.xml do servidor JBoss de destino, garantindo que o Vault esteja devidamente configurado e que os arquivos necessários estejam disponíveis.

Atenciosamente,  
José Wellison - P550113  - Plataforma Intermediária
HITSS/CEPRO20 - Gestão de Identidade e acesso
ID da Ordem de Trabalho	 WO0000082707146
Criado em	 18/12/2026 12:30:06
Criado por	 C159574
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Boa tarde! Só fiquei na dúvida de qual seria o alias que deverá ser utilizado. Para referenciar no standalone.xml, seria ${VAULT::SITRF_DES::CLIENT_SECRET_CLI_SER_TRF} ?
ID da Ordem de Trabalho	 WO0000082707146
Criado em	 18/12/2026 02:15:32
Criado por	 P762512
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado,

1. O VAULT foi criado, conforme solicitado. Foi criado no servidor CADDEAPLLX1713-10.116.197.245(com o Jboss 7.4), pois o 10.116.181.4 não estava fechando conexão.

2. Os arquivos VAULT.dat e vaultcaixa.keystore foram incluídos na pasta sitrf-des, dentro do repositório solicitado.

Atenciosamente,
P762512 - Plataforma Intermediária
HITSS/CEPRO20 - Identidade e acesso
ID da Ordem de Trabalho	 WO0000082707146
Criado em	 17/12/2026 14:56:58
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quarta-feira, 23/12/2026 12:38:33


[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]# D=/opt/jboss-eap/modules/security/WO0000082707146
ip -4 -br a
ls -la --time-style=long-iso $D
grep -rInE 'vault-option|KEYSTORE_|SALT|ITERATION|ENC_FILE_DIR' $D 2>/dev/null | sed -E 's/MASK-[^"<[:space:]]+/MASK-***/g'
lo               UNKNOWN        127.0.0.1/8
ens192           UP             10.116.197.245/19
ens224           UP             192.168.237.24/19
ens256           UP             10.188.15.74/16
total 16
drwxr-xr-x  2 root root   87 2026-12-18 01:52 .
drwxr-xr-x 23 root root 4096 2026-12-18 15:35 ..
-rw-r--r--  1 root root 1482 2026-12-18 01:52 saidaVaultWO0000082707146.txt
-rw-r--r--  1 root root  500 2026-12-18 01:50 vaultcaixa.keystore
-rw-r--r--  1 root root 1252 2026-12-18 01:52 VAULT.dat
/opt/jboss-eap/modules/security/WO0000082707146/saidaVaultWO0000082707146.txt:22:/core-service=vault:add(vault-options=[("KEYSTORE_URL" => "/opt/jboss-eap/modules/security/WO0000082707146/vaultcaixa.keystore"),("KEYSTORE_PASSWORD" => "MASK-***"),("KEYSTORE_ALIAS" => "jboss"),("SALT" => "F3d3r4d0"),("ITERATION_COUNT" => "33"),("ENC_FILE_DIR" => "/opt/jboss-eap/modules/security/WO0000082707146/")])
/opt/jboss-eap/modules/security/WO0000082707146/saidaVaultWO0000082707146.txt:25:/host=the_host/core-service=vault:add(vault-options=[("KEYSTORE_URL" => "/opt/jboss-eap/modules/security/WO0000082707146/vaultcaixa.keystore"),("KEYSTORE_PASSWORD" => "MASK-***"),("KEYSTORE_ALIAS" => "jboss"),("SALT" => "F3d3r4d0"),("ITERATION_COUNT" => "33"),("ENC_FILE_DIR" => "/opt/jboss-eap/modules/security/WO0000082707146/")])
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]# hostname; ip -4 -br a
ls -l --time-style=long-iso /opt/jboss-eap/standalone/deployments/ | grep -iE 'trf|war|ear'
caddeapllx1713.agil.nprd.caixa.gov.br
lo               UNKNOWN        127.0.0.1/8
ens192           UP             10.116.197.245/19
ens224           UP             192.168.237.24/19
ens256           UP             10.188.15.74/16
-rwxrw-rw- 1 jboss jboss 27116471 2026-07-22 15:23 opi-arquivo.war
-rw-r--r-- 1 jboss jboss       15 2026-07-22 15:23 opi-arquivo.war.deployed
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
