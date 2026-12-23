NS=siavl-des
PAT='client[_.-]?secret|rocket|email[A-Za-z_.-]*(senha|pass)'

echo "== 1. Keycloak no SIAVL-backend"
oc exec -i -n $NS siavl-backend-des-86-b6w5b -- sh <<'EOF'
grep -nE '<secure-deployment|<resource>|<credential ' "$JBOSS_HOME/standalone/configuration/standalone-okd.xml" | sed -E 's/(<credential [^>]*>).*/\1***/; s/(value|secret)="[^"]*"/\1="***"/g'
find "$JBOSS_HOME/standalone" -name 'keycloak*.json' 2>/dev/null
EOF

echo "== 2. Variaveis nos outros pods"
for p in $(oc get pods -n $NS --field-selector=status.phase=Running -o name); do
  r=$(oc exec -n $NS ${p#*/} -- env 2>/dev/null | grep -E '^[A-Za-z_][A-Za-z0-9_.]*=' | cut -d= -f1 | grep -iE "$PAT")
  [ -n "$r" ] && echo "-- ${p#*/}" && echo "$r"
done

echo "== 3. Chaves dos Secrets"
for s in $(oc get secrets -n $NS -o name | grep siavl); do
  echo "-- $s"
  oc describe -n $NS $s | grep -E ':[[:space:]]+[0-9]+ bytes'
done

echo "== 4. ConfigMaps"
for c in $(oc get cm -n $NS -o name); do
  r=$(oc get -n $NS $c -o yaml | grep -oiE "[A-Za-z0-9_.-]*($PAT)[A-Za-z0-9_.-]*" | sort -u)
  [ -n "$r" ] && echo "-- $c" && echo "$r"
done
