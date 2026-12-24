
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ umask 077; T=$(mktemp -d)
-sh-4.2$ for m in unidades basicas; do
>   S=bt-client-secret-siico-infocorp-privadas-$m-des
>   oc get secret $S -o jsonpath='{.data.BT_CLIENT_ID}' | base64 -d > $T/id
>   oc get secret $S -o jsonpath='{.data.BT_CLIENT_SECRET}' | base64 -d > $T/sec
>   echo "== $m"
>   curl -sk -m 30 -o $T/r -w 'HTTP %{http_code}\n' -d grant_type=client_credentials \
>     --data-urlencode client_id@$T/id --data-urlencode client_secret@$T/sec \
>     https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/connect/token
>   grep -o '"error":"[^"]*"' $T/r
> done
== unidades
HTTP 400
"error":"Users client secret is expired"
== basicas
HTTP 200
-sh-4.2$ rm -rf $T
-sh-4.2$
