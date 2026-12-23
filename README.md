[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]#
[root@caddeapllx1713 ~]# XML=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml

echo "--- vault do SITRF?"
for f in $(find /opt /tmp -type f -iname '*VAULT.dat' 2>/dev/null); do
  echo "$f => $(grep -aoiE 'SITRF_[A-Z]+::[A-Z_]+' "$f" | sort -u | tr '\n' ' ')"
done

echo "--- nomes das properties (sem valores)"
sed -n '41,75p' $XML | grep -oE 'name="[^"]+"'

echo "--- a release de hoje chegou aqui?"
ls -l --time-style=long-iso /opt/jboss-eap/standalone/deployments/
find /opt/jboss-eap/standalone/data/content -type f -newermt '2026-12-23' -ls 2>/dev/null | tail -5
--- vault do SITRF?
/opt/jboss-eap/modules/security/WO0000079868504/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000079931920/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000080001245/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000080024994/VAULT.dat =>
/opt/jboss-eap/modules/security/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000080274737/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000080418315/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000080586782/vault-prd/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081197056/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081197057/VAULT.dat =>
/opt/jboss-eap/modules/security/TAS000049291902/VAULT.dat =>
/opt/jboss-eap/modules/security/SITRR/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081308190/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081564718/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081760109/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081915313/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000081915313_bkp/VAULT.dat =>
/opt/jboss-eap/modules/security/WO0000082707146/VAULT.dat => SITRF_DES::CLIENT_SECRET_CLI_SER_TRFur
/opt/jboss-eap/modules/security/SIGEC/VAULT.dat =>
/opt/keystore/VAULT.dat =>
/opt/sinda_jboss/BKP.VAULT.dat =>
/opt/sinda_jboss/jboss/VAULT.dat =>
/opt/sinda_jboss/VAULT.dat =>
/tmp/sigec/VAULT.dat =>
/tmp/VAULT.dat =>
--- nomes das properties (sem valores)
name="siopi.ambiente"
name="siopi.opi.configuracao.uri"
name="siopi.opi.apoio.uri"
name="siopi.opi-arquivo.uri"
name="siopi.opi.contrato.uri"
name="siopi.opi.orcamento.uri"
name="siopi.opi.proposta.uri"
name="siopi.ged.url.base"
name="siopi.ged.local.armazenamento.cliente"
name="siopi.ged.local.armazenamento"
name="siopi.ged.usuario"
name="siopi.ged.timeout"
name="siopi.sicli.server.url"
name="siopi.sicli.timeout"
name="siopi.siric.server.url"
name="siopi.siric.timeout"
name="siopi.siaci.server.url"
name="siopi.siaci.s2.des.origem"
name="siopi.siaci.s4.des.origem"
name="siopi.sso.intranet.issuer"
name="siopi.sso.internet.issuer"
name="siopi.sso.client.service"
name="siopi.sso.client.service.secret"
name="siopi.apikey"
name="siopi.ws.host"
name="siopi.ws.schemes"
name="siopi.arquivos"
name="org.apache.james.mime4j.defaultStorageProvider"
--- a release de hoje chegou aqui?
total 83296
-rw-r--r-- 1 jboss jboss 37660416 2026-04-15 15:31 applicationinsights-agent.jar
-rw-r--r-- 1 jboss jboss       29 2026-04-15 15:31 applicationinsights-agent.jar.deployed
-rw-r--r-- 1 jboss jboss     9700 2026-07-22 15:23 applicationinsights.log
-rw-r--r-- 1 jboss jboss    63527 2026-03-26 11:56 framework.jar
-rw-r--r-- 1 jboss jboss       13 2026-03-26 11:56 framework.jar.deployed
-rwxrw-rw- 1 jboss jboss 27116471 2026-07-22 15:23 opi-arquivo.war
-rw-r--r-- 1 jboss jboss       15 2026-07-22 15:23 opi-arquivo.war.deployed
-rwxrwxr-x 1 jboss jboss     8888 2021-06-23 08:26 README.txt
-rw-r--r-- 1 jboss jboss 20404161 2026-03-26 11:56 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 2026-03-26 11:56 wmq.jmsra.rar.deployed
[root@caddeapllx1713 ~]#
