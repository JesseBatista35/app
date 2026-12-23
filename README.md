oc exec -i -n siavl-des siavl-backend-des-86-b6w5b -- sh <<'EOF'
echo "== Arquivos"
grep -rlisE 'rocketchat|sicpu|client.?secret|<datasource ' "$JBOSS_HOME" --include=*.xml --include=*.properties --include=*.conf --include=*.cli
echo "== Propriedades no XML"
grep -rhosE '<property name="[^"]+"' "$JBOSS_HOME/standalone/configuration" --include=*.xml | sort -u | grep -iE 'siavl|sicpu|rocket|secret|senha|pass|chave'
echo "== Propriedades via -D"
for f in /proc/[0-9]*/cmdline; do tr '\0' '\n' < $f 2>/dev/null; done | grep '^-D' | cut -d= -f1 | sort -u
EOF


oc exec -i -n siavl-des siavl-backend-des-86-b6w5b -- sh <<'EOF'
grep -rnisE 'client.?secret|rocketchat.{0,5}pass|sicpu.{0,30}(pass|chave)|email.{0,10}senha|<user-name>|<password>|password=' "$JBOSS_HOME/standalone/configuration" --include=*.xml --include=*.properties
EOF

oc describe secret siavl-atdremoto-backend-des siavl-gerencial-backend-des -n siavl-des
