
-sh-4.2$
-sh-4.2$
-sh-4.2$ URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
-sh-4.2$ P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
-sh-4.2$ K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
-sh-4.2$ printf '%s\n' "$K" | sed 's/[A-Za-z0-9]/x/g'
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
-sh-4.2$ K=$(printf '%s' "$K" | tr -d '"\r\n')
-sh-4.2$ echo "tamanho sem aspas: ${#K}"
tamanho sem aspas: 34
-sh-4.2$ printf 'header = "X-API-KEY: %s"\n' "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
{
  "codigo": 401,
  "mensagem": "Não autorizado",
  "orientacao": "Informe uma API Key e/ou um token válido."
}
HTTP 401 0,154s
-sh-4.2$ unset K
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs -f $P --since=1m | grep -v "appsettings"
[11:05:00 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:05:00 INF] Aguarde, tentando conexão ao banco de dados.
[11:05:00 INF] Sucesso ao se conectar ao banco de dados.
[11:05:00 INF] Request GET /v2/unidades/5554 => 401
[11:05:00 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 25.2014ms

