
[p585600@caddeapllx1713 ~]$
[p585600@caddeapllx1713 ~]$ sudo -i

XML=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml

cat /opt/jboss-eap/version.txt
ls -l --time-style=long-iso $XML
ps -eo user:20,lstart,cmd | grep '[j]boss.home.dir' | cut -c1-60

echo "--- vault no XML"
grep -nE '<vault|</vault>|VAULT::|credential-store|<system-properties|</system-properties>|<management>' $XML | sed -E 's/MASK-[^"]+/MASK-***/g; s/(clear-text=")[^"]*/\1***/g'

echo "--- arquivos do vault"
find / \( -path /proc -o -path /sys -o -path /dev \) -prune -o \
  -type f \( -iname 'VAULT.dat' -o -iname '*vault*' -o -iname '*.jceks' -o -iname '*.keystore' \) -print 2>/dev/null \
  | grep -vE '/modules/|/usr/(lib|share)|\.(jar|pyc?|adoc|html)$' | xargs -r -d '\n' ls -l

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]# XML=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml

cat /opt/jboss-eap/version.txt
ls -l --time-style=long-iso $XML
ps -eo user:20,lstart,cmd | grep '[j]boss.home.dir' | cut -c1-60

echo "--- vault no XML"
grep -nE '<vault|</vault>|VAULT::|credential-store|<system-properties|</system-properties>|<management>' $XML | sed -E 's/MASK-[^"]+/MASK-***/g; s/(clear-text=")[^"]*/\1***/g'

echo "--- arquivos do vault"
find / \( -path /proc -o -path /sys -o -path /dev \) -prune -o \
  -type f \( -iname 'VAULT.dat' -o -iname '*vault*' -o -iname '*.jceks' -o -iname '*.keystore' \) -print 2>/dev/null \
  | grep -vE '/modules/|/usr/(lib|share)|\.(jar|pyc?|adoc|html)$' | xargs -r -d '\n' ls -l
Red Hat JBoss Enterprise Application Platform - Version 7.4.23.GA
-rw-r--r-- 1 jboss jboss 37557 2026-05-20 15:13 /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
jboss                Wed Jul 22 15:23:35 2026 java -D[Standa
--- vault no XML
41:    <system-properties>
75:    </system-properties>
76:    <management>
--- arquivos do vault
-rw-r--r-- 1 a134169 secadmin    1305 nov 12 20:22 /home/a134169/atendidas/CHG00020197/VAULT.dat
-rw-r--r-- 1 a134169 secadmin     506 nov 12 20:19 /home/a134169/atendidas/CHG00020197/vault-siico-prd.keystore
-rw-r--r-- 1 a134169 secadmin    1253 ago 24 19:59 /home/a134169/atendidas/CTASK00016315_vault/VAULT.dat
-rw-r--r-- 1 a134169 secadmin     506 ago 24 19:55 /home/a134169/atendidas/CTASK00016315_vault/vault-simkt-prd.keystore
-rw-r--r-- 1 a134169 secadmin     415 ago 24 19:56 /home/a134169/atendidas/CTASK00016315_vault/vault-simkt-prd.keystore.pkcs
-rw-r--r-- 1 a134169 secadmin    1486 out 21 00:15 /home/a134169/atendidas/CTASK00023415_SIRTF/Inter/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1397 out 21 00:13 /home/a134169/atendidas/CTASK00023415_SIRTF/Intra/VAULT.dat
-rw-r--r-- 1 a134169 secadmin     506 out 21 00:08 /home/a134169/atendidas/CTASK00023415_SIRTF/vault-sirtf-prd.keystore
-rw-r--r-- 1 jboss   jboss       1199 out  6 19:59 /home/a134169/atendidas/CTASK00031240_Vault/VAULT.dat
-rw-r--rw- 1 a134169 secadmin     506 out  6 19:52 /home/a134169/atendidas/CTASK00031240_Vault/vault-sicow-prd.keystore
-rw-r--r-- 1 a134169 secadmin     498 dez  2 23:56 /home/a134169/CHG00012377_SINDA_SP/jboss.keystore
-rw-r--r-- 1 a134169 secadmin    2915 dez  2 23:31 /home/a134169/CHG00012377_SINDA_SP/VAULT.dat
-rw------- 1 a134169 secadmin    1432 dez 19 05:21 /home/a134169/CHG00026154_SIMTX/backups/VAULT.dat_retorno_20261219_052305
-rw------- 1 a134169 secadmin    1464 dez 19 03:48 /home/a134169/CHG00026154_SIMTX/backups/VAULT.dat_teste_20261219_052116
-rw------- 1 a134169 secadmin    1464 dez 19 05:23 /home/a134169/CHG00026154_SIMTX/backups/VAULT.dat_teste_20261219_073553
-rw------- 1 a134169 secadmin    1464 dez 19 07:36 /home/a134169/CHG00026154_SIMTX/backups/VAULT.dat_teste2_20261219_073619
-rwxr--r-- 1 a134169 secadmin   11997 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     498 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez 19 03:47 /home/a134169/CHG00026154_SIMTX/old/VAULT.dat.bkp_20261203_210254
-rw------- 1 a134169 secadmin    1432 dez 19 07:36 /home/a134169/CHG00026154_SIMTX/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1603 dez 19 04:42 /home/a134169/CHG00026154_SIMTX/VAULT.dat_des
-rw-r--r-- 1 a134169 secadmin     545 dez 11 22:17 /home/a134169/CTASK00069926_elytron_simtc/dskeystore-prd-simtc.jceks
-rw-r--r-- 1 a134169 secadmin     498 dez 18 21:26 /home/a134169/CTASK00073470_SIMTX/jboss.keystore
-rw-r--r-- 1 a134169 secadmin    1510 dez 18 21:26 /home/a134169/CTASK00073470_SIMTX/VAULT.dat
-rw------- 1 a134169 secadmin    1397 dez 21 23:36 /home/a134169/CTASK00073576_SIRFT/backups/VAULT.dat_CHG00009810_20261221_233627
-rw------- 1 a134169 secadmin    1397 dez 21 23:36 /home/a134169/CTASK00073576_SIRFT/backups/VAULT.dat_CHG00009810_20261221_233719
-rw-r--r-- 1 a134169 secadmin   12003 dez 21 23:12 /home/a134169/CTASK00073576_SIRFT/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     506 dez 21 23:12 /home/a134169/CTASK00073576_SIRFT/jboss.keystore
-rw-r--r-- 1 a134169 secadmin    1397 dez 21 23:37 /home/a134169/CTASK00073576_SIRFT/VAULT.dat
-rw-r--r-- 1 a134169 secadmin   12003 dez  4 03:16 /home/a134169/gera_vault/bsb/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     506 dez  3 20:21 /home/a134169/gera_vault/bsb/jboss.keystore
-rw-r--r-- 1 a134169 secadmin    6631 dez  3 20:21 /home/a134169/gera_vault/gera_vault.sh
-rw------- 1 a134169 secadmin    1283 dez  9 03:03 /home/a134169/gera_vault/sp/backups/VAULT.dat_4125_20261209_030405
-rw------- 1 a134169 secadmin    1241 dez  9 03:01 /home/a134169/gera_vault/sp/backups/VAULT.dat_456_20261209_030242
-rw------- 1 a134169 secadmin    1283 dez  9 03:02 /home/a134169/gera_vault/sp/backups/VAULT.dat_789_20261209_030339
-rwxr--r-- 1 a134169 secadmin   11997 dez  4 03:11 /home/a134169/gera_vault/sp/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     498 dez  3 20:21 /home/a134169/gera_vault/sp/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez  3 20:59 /home/a134169/gera_vault/sp/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez  3 22:50 /home/a134169/gera_vault/sp/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez  4 03:11 /home/a134169/gera_vault/sp/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez  3 21:03 /home/a134169/gera_vault/sp/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez  3 20:32 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez  3 20:51 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez  3 20:51 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez  3 20:53 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez  3 21:00 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez  3 21:01 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez  3 21:01 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez  3 21:01 /home/a134169/gera_vault/sp/old/VAULT.dat.bkp_20261203_210254
-rw------- 1 a134169 secadmin    1283 dez  9 03:04 /home/a134169/gera_vault/sp/VAULT.dat
-rw------- 1 a134169 secadmin    1510 dez  4 23:33 /home/a134169/SIMTX/backups/VAULT.dat_CHG00023579_20261205_011906
-rw------- 1 a134169 secadmin    1510 dez  5 01:19 /home/a134169/SIMTX/backups/VAULT.dat_CHG00026236_20261219_023331
-rw------- 1 a134169 secadmin    1510 dez 19 02:33 /home/a134169/SIMTX/backups/VAULT.dat_teste_20261219_023938
-rw------- 1 a134169 secadmin    1510 dez 19 02:40 /home/a134169/SIMTX/backups/VAULT.dat_teste_2_20261219_024058
-rw------- 1 a134169 secadmin    1510 dez 19 03:08 /home/a134169/SIMTX/backups/VAULT.dat_Teste_3_20261219_030909
-rwxr--r-- 1 a134169 secadmin   11997 dez  4 23:32 /home/a134169/SIMTX/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     498 dez 19 02:38 /home/a134169/SIMTX/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez  4 23:32 /home/a134169/SIMTX/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez  4 23:32 /home/a134169/SIMTX/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez  4 23:32 /home/a134169/SIMTX/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez  4 23:32 /home/a134169/SIMTX/old/VAULT.dat.bkp_20261203_210254
-rw------- 1 a134169 secadmin    1510 dez 19 09:00 /home/a134169/SIMTX_teste/backups/VAULT.dat_Adiciona_SSO_Login1_20261219_090125
-rw------- 1 a134169 secadmin    1510 dez 19 08:48 /home/a134169/SIMTX_teste/backups/VAULT.dat_outro_teste_20261219_084915
-rw------- 1 a134169 secadmin    1510 dez 19 08:59 /home/a134169/SIMTX_teste/backups/VAULT.dat_Replicacao_Original_20261219_090029
-rw------- 1 a134169 secadmin    1432 dez 19 08:20 /home/a134169/SIMTX_teste/backups/VAULT.dat_retorno_20261219_052305
-rw------- 1 a134169 secadmin    1464 dez 19 08:20 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste_20261219_052116
-rw------- 1 a134169 secadmin    1464 dez 19 08:20 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste_20261219_073553
-rw------- 1 a134169 secadmin    1464 dez 19 08:20 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste2_20261219_073619
-rw------- 1 a134169 secadmin    1510 dez 19 08:33 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste2_20261219_083344
-rw------- 1 a134169 secadmin    1510 dez 19 08:35 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste_atendimento_anterior_20261219_084042
-rw------- 1 a134169 secadmin    1510 dez 19 08:26 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste_igual_20261219_082904
-rw------- 1 a134169 secadmin    1510 dez 19 08:43 /home/a134169/SIMTX_teste/backups/VAULT.dat_teste_original_completo_20261219_084414
-rw------- 1 a134169 secadmin    1510 dez 19 08:21 /home/a134169/SIMTX_teste/backups/VAULT.dat_Teste_Vault_original_20261219_082131
-rwxr--r-- 1 a134169 secadmin   11997 dez 19 08:20 /home/a134169/SIMTX_teste/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     498 dez 19 08:48 /home/a134169/SIMTX_teste/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez 19 08:20 /home/a134169/SIMTX_teste/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez 19 08:20 /home/a134169/SIMTX_teste/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez 19 08:20 /home/a134169/SIMTX_teste/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez 19 08:20 /home/a134169/SIMTX_teste/old/VAULT.dat.bkp_20261203_210254
-rw------- 1 a134169 secadmin    1510 dez 19 09:01 /home/a134169/SIMTX_teste/VAULT.dat
-rw------- 1 a134169 secadmin    1510 dez 19 08:19 /home/a134169/SIMTX_teste/VAULT.dat_antigo_prd
-rw------- 1 a134169 secadmin    1432 dez 19 08:20 /home/a134169/SIMTX_teste/VAULT.dat_atualizado
-rw-r--r-- 1 a134169 secadmin    1603 dez 19 08:20 /home/a134169/SIMTX_teste/VAULT.dat_des
-rw------- 1 a134169 secadmin    1510 dez 19 08:20 /home/a134169/SIMTX_teste/VAULT_original
-rw------- 1 a134169 secadmin    1599 dez 19 03:09 /home/a134169/SIMTX/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1486 dez 12 01:36 /home/a134169/SIRFT/CTASK00023415_SIRTF/Inter/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1397 dez 12 01:36 /home/a134169/SIRFT/CTASK00023415_SIRTF/Intra/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez 14 22:09 /home/a134169/SIRFT/CTASK00023415_SIRTF/VAULT.dat
-rw-r--r-- 1 a134169 secadmin     506 dez 12 01:36 /home/a134169/SIRFT/CTASK00023415_SIRTF/vault-sirtf-prd.keystore
-rw------- 1 a134169 secadmin    2125 dez 22 23:11 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_alteracao_processamento_SSPLBP27_20261222_231145
-rw------- 1 a134169 secadmin    2125 dez 22 19:40 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_bsb_20261222_194055
-rw------- 1 a134169 secadmin    2125 dez 22 19:40 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_BSB_20261222_194121
-rw------- 1 a134169 secadmin    2125 dez 22 22:27 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_keystore_old_20261222_222805
-rw------- 1 a134169 secadmin    2125 dez 22 19:37 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_SP_20261222_193953
-rw------- 1 a134169 secadmin    2125 dez 22 19:31 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_SSPLBP04_20261222_193257
-rw------- 1 a134169 secadmin    2125 dez 22 19:33 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_SSPLBP04_20261222_193738
-rw------- 1 a134169 secadmin    2125 dez 22 22:28 /home/a134169/SPL_Canal_processamento/backups/VAULT.dat_teste_keystore_20261222_231111
-rwxr--r-- 1 a134169 secadmin   12003 dez 22 19:36 /home/a134169/SPL_Canal_processamento/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     506 dez 22 22:26 /home/a134169/SPL_Canal_processamento/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez 22 19:18 /home/a134169/SPL_Canal_processamento/old/VAULT.dat.bkp_20261203_210254
-rw------- 1 a134169 secadmin    2125 dez 22 23:12 /home/a134169/SPL_Canal_processamento/VAULT.dat
-rw------- 1 a134169 secadmin    2125 dez 22 23:12 /home/a134169/SPL_Canal_processamento/VAULT.dat_processamento
-rw------- 1 a134169 secadmin    2125 dez 22 22:56 /home/a134169/SPL_Canal_webhook/backups/VAULT.dat_Alteracao_Canal_webhook_20261222_230825
-rw------- 1 a134169 secadmin    2125 dez 22 22:45 /home/a134169/SPL_Canal_webhook/backups/VAULT.dat_SSPLBP04_20261222_225602
-rwxr--r-- 1 a134169 secadmin   12003 dez 22 22:38 /home/a134169/SPL_Canal_webhook/gera_vault.sh
-rw-r--r-- 1 a134169 secadmin     506 dez 22 22:45 /home/a134169/SPL_Canal_webhook/jboss.keystore
-rwxr--r-- 1 a134169 secadmin    6485 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/bkp_gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    7769 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/gera_vault.sh
-rwxr--r-- 1 a134169 secadmin    8817 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/gera_vault.sh.1.0
-rw-r--r-- 1 a134169 secadmin    1242 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_203519
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_203732
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_204116
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_204713
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_204825
-rw-r--r-- 1 a134169 secadmin    1142 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_205138
-rw-r--r-- 1 a134169 secadmin    1202 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_205216
-rw-r--r-- 1 a134169 secadmin    1202 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_205255
-rw------- 1 a134169 secadmin    1202 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_205954
-rw------- 1 a134169 secadmin    1202 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_210054
-rw------- 1 a134169 secadmin    1242 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_210121
-rw------- 1 a134169 secadmin    1242 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_210227
-rw------- 1 a134169 secadmin    1242 dez 22 22:38 /home/a134169/SPL_Canal_webhook/old/VAULT.dat.bkp_20261203_210254
-rw-r--r-- 1 a134169 secadmin    2125 dez 22 23:08 /home/a134169/SPL_Canal_webhook/VAULT.dat
-rw-r--r-- 1 a134169 secadmin    2125 dez 22 23:12 /home/a134169/SPL_Canal_webhook/VAULT.dat_webhook
-rw-r--r-- 1 a134169 secadmin    1510 dez 19 07:57 /home/a134169/teste_tmp/VAULT.dat_ok
-rw-r--r-- 1 a134169 secadmin     506 dez  3 00:10 /home/a134169/vault.keystore_bsb
-rw-r--r-- 1 a134169 secadmin    3324 dez 19 09:23 /home/a134169/VAULT_prd.dat
-rw-r--r-- 1 a134169 secadmin     506 nov  3 22:56 /home/a134169/vault_tools/vaultcaixa.keystore
-rw-r--r-- 1 a134169 secadmin    1675 nov  3 22:56 /home/a134169/vault_tools/VAULT.dat
-rw-r--r-- 1 a151305 secadmin     506 out  6 14:08 /home/a151305/SIPCV/vaultcaixa.keystore
-rw-r--r-- 1 a151305 secadmin    1242 out  6 14:08 /home/a151305/SIPCV/VAULT.dat
-rw-r--r-- 1 a151305 secadmin     506 ago  6 15:12 /home/a151305/vaultcaixa.keystore
-rw-r--r-- 1 a151305 secadmin    3680 ago  6 15:13 /home/a151305/VAULT.dat
-rw-r--r-- 1 a151305 secadmin 2120955 ago  6 15:09 /home/a151305/vaultjbosstool.zip
-rw-r--r-- 1 a535178 secadmin    1732 set  2 23:37 /home/a535178/VAULT.dat
-rw-r--r-- 1 jboss   jboss        500 dez  6 10:15 /opt/jboss-eap/bin/jboss.keystore
-rwxrwxr-x 1 jboss   jboss       2311 jun 23  2021 /opt/jboss-eap/bin/vault.bat
-rwxrwxr-x 1 jboss   jboss        725 jun 23  2021 /opt/jboss-eap/bin/vault.ps1
-rwxrwxr-x 1 jboss   jboss       2362 jun 23  2021 /opt/jboss-eap/bin/vault.sh
-rw-r--r-- 1 jboss   jboss       2071 mar 30  2026 /opt/jboss-eap/standalone/configuration/application.keystore
-rw-r--r-- 1 jboss   jboss       2758 mai  7  2026 /opt/keystore/jboss.keystore
-rw-r--r-- 1 jboss   jboss       1142 dez  6 10:15 /opt/keystore/VAULT.dat
-rw-r--r-- 1 root    root        2915 dez  6 09:39 /opt/sinda_jboss/BKP.VAULT.dat
-rw-r--r-- 1 jboss   jboss       2758 dez  6 10:20 /opt/sinda_jboss/jboss/jboss.keystore
-rw-r--r-- 1 root    root         500 dez  6 14:42 /opt/sinda_jboss/jboss.keystore
-rwxrwxrwx 1 jboss   jboss       2915 dez  6 10:56 /opt/sinda_jboss/jboss/VAULT.dat
-rw-r--r-- 1 jboss   jboss       2622 dez  6 14:44 /opt/sinda_jboss/VAULT.dat
-rw-r--r-- 1 jboss   jboss        506 dez 18 16:02 /tmp/sigec/vaultcaixa.keystore
-rw-r--r-- 1 jboss   jboss       3134 dez 22 16:52 /tmp/sigec/VAULT.dat
-rwxrwxrwx 1 root    root         634 dez 15 17:52 /tmp/vaultcaixa.keystore
-rwxrwxrwx 1 root    root        1450 dez 15 18:03 /tmp/VAULT.dat
[root@caddeapllx1713 ~]#
