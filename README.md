umask 077; T=$(mktemp -d)
for m in unidades basicas; do
  S=bt-client-secret-siico-infocorp-privadas-$m-des
  oc get secret $S -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d > $T/id
  oc get secret $S -o jsonpath='{.data.BT_CLIENT_SECRET}' | base64 -d > $T/sec
  echo "== $m"
  curl -sk -m 30 -o $T/r -w 'HTTP %{http_code}\n' -d grant_type=client_credentials \
    --data-urlencode client_id@$T/id --data-urlencode client_secret@$T/sec \
    https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/connect/token
  grep -o '"error":"[^"]*"' $T/r
done
rm -rf $T
