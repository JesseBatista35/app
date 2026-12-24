awk '/<server-group /{g=tolower($0)~/fec/} g && /<server-group |<deployment /' /opt/jboss/jboss-eap/dc/configuration/domain.xml

for h in sbrdeapllx0009 cbrdeapllx242 sbrdeapllx0011; do echo "$h: $(getent hosts $h)"; done


2. Entre na sbrdeapllx0009 e depois na cbrdeapllx242, e rode em cada uma:

bash
hostname; uptime; df -h | grep -E "Filesystem|logs|opt|/$"

echo "== Rodando"
ps -ef | grep -oE "D\[Server:[^]]+" | sort -u

echo "== Configuradas"
find /opt/jboss -name "host*.xml" -not -path "*history*" 2>/dev/null \
  | xargs grep -HE "<server name=" | grep -i fec

As instâncias do SIFEC que aparecerem em Configuradas, mas não em Rodando, são as paradas. Se elas não estiverem em nenhuma das duas VMs, o próximo alvo é a sbrdeapllx0011, que está fora do domain. Antes de religar essa, confirme se ela não foi isolada pela segurança.

3. Se quiser usar o CLI, cole só esta linha e espere o login:

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999

Só depois de entrar, digite ls /host e os demais comandos, um por vez.

Me mande as saídas dos passos 1 e 2. Não inicie nada ainda: primeiro vamos ver no server.log por que a instância parou.
