URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
echo "tamanho da chave: ${#K}"
for i in 1 2 3; do
  printf 'header = "X-API-KEY: %s"\n' "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
done
unset K
oc logs $P --since=2m | grep -v "appsettings" | tail -80
