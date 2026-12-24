1. Na janela do DC, saia do CLI com quit e rode como root:

bash
cd /opt/jboss/jboss-eap/bin
C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"

for h in $($C --command="ls /host" </dev/null | tr -s ' \t' '\n'); do
  $C --command="/host=$h/server-config=*:read-resource(include-runtime=true)" </dev/null \
  | awk -F'"' -v h="$h" '$2=="server-config"{n=$4} $2=="auto-start"{a=$3} $2=="group"{g=$4} $2=="status"{print h" | "n" | "g" | auto-start"a" | "$4}'
done > /tmp/status_domain.txt

wc -l /tmp/status_domain.txt
grep -i fec /tmp/status_domain.txt
echo "== Todas as que não estão no ar"
grep -v "STARTED" /tmp/status_domain.txt

2. Veja quais grupos têm o EAR do SIFEC:

bash
awk '/<server-group /{g=tolower($0)~/fec/} g && /<server-group |<deployment /' /opt/jboss/jboss-eap/dc/configuration/domain.xml

Próximo passo conforme o resultado

Resultado	Próximo passo
Instâncias do SIFEC 2 a 5 em STOPPED/FAILED	Ver o server.log delas e depois iniciar pelo CLI, sem SSH
Todas em STARTED	Conferir se o EAR está enabled e depois o Apache
Grupo do SIFEC existe, mas sem instância na lista
