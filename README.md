NS=siavl-des
POD=siavl-backend-des-86-b6w5b

echo "== 1. Variaveis no pod e no processo Java"
oc exec -i -n $NS $POD -- sh <<'EOF' | sort -u
for f in /proc/[0-9]*/environ; do
  tr '\0' '\n' < $f 2>/dev/null
done | grep -E '^[A-Za-z_][A-Za-z0-9_.]*=' | cut -d= -f1
EOF

echo "== 2. Variaveis que vem de Secret"
oc get pod $POD -n $NS -o jsonpath='{range .spec.containers[*].env[*]}{.name}{" <- "}{.valueFrom.secretKeyRef.name}{"/"}{.valueFrom.secretKeyRef.key}{"\n"}{end}' | grep -v ' <- /$'

echo "== 3. envFrom e Secrets montados"
oc get pod $POD -n $NS -o jsonpath='{.spec.containers[*].envFrom}{"\n"}{.spec.volumes[*].secret.secretName}{"\n"}'

echo "== 4. Secrets do SIAVL"
oc get secrets -n $NS | grep -i siavl


oc describe secret <nome-do-secret> -n siavl-des


oc get secret <nome-do-secret> -n siavl-des -o jsonpath='{.data.INTRANET_CLIENT_SECRET}' | base64 -d; echo

