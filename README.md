XML=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml

echo "--- vault do SITRF?"
for f in $(find /opt /tmp -type f -iname '*VAULT.dat' 2>/dev/null); do
  echo "$f => $(grep -aoiE 'SITRF_[A-Z]+::[A-Z_]+' "$f" | sort -u | tr '\n' ' ')"
done

echo "--- nomes das properties (sem valores)"
sed -n '41,75p' $XML | grep -oE 'name="[^"]+"'

echo "--- a release de hoje chegou aqui?"
ls -l --time-style=long-iso /opt/jboss-eap/standalone/deployments/
find /opt/jboss-eap/standalone/data/content -type f -newermt '2026-12-23' -ls 2>/dev/null | tail -5
