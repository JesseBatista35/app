URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
printf '%s\n' "$K" | sed 's/[A-Za-z0-9]/x/g'
K=$(printf '%s' "$K" | tr -d '"\r\n')
echo "tamanho sem aspas: ${#K}"
printf 'header = "X-API-KEY: %s"\n' "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
unset K



oc logs -f $P --since=1m | grep -v "appsettings"
