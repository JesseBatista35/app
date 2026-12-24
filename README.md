
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ D=siico-infocorp-privadas-unidades-des
-sh-4.2$ oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_ID}' | md5sum
cd746432931afa7ddac77f6ae2e7ab22  -
-sh-4.2$ oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_SECRET}' | md5sum
27deec120a88f14b446acc23b26fe094  -
-sh-4.2$ oc get pods -l name=$D
NAME                                            READY     STATUS    RESTARTS   AGE
siico-infocorp-privadas-unidades-des-16-lsspf   1/1       Running   0          66s
-sh-4.2$ oc rollout history dc/$D
deploymentconfigs "siico-infocorp-privadas-unidades-des"
REVISION        STATUS          CAUSE
15              Failed          manual change
16              Complete        manual change

-sh-4.2$ ItemEsperado
-sh: ItemEsperado: comando não encontrado
-sh-4.2$ Client IDcd746432931afa7ddac77f6ae2e7ab22
-sh: Client: comando não encontrado
-sh-4.2$ Client secret27deec120a88f14b446acc23b26fe094
-sh: Client: comando não encontrado
-sh-4.2$ ^C
-sh-4.2$ URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
-sh-4.2$ curl -sk $URL/swagger/v2/swagger.json > /tmp/sw.json
-sh-4.2$ grep -oE '"/v2/[^"]*"' /tmp/sw.json | sort -u
"/v2/dominios/unidades/tipos"
"/v2/unidades"
"/v2/unidades/{codigo-unidade}"
-sh-4.2$ grep -A12 '"securitySchemes"' /tmp/sw.json
    "securitySchemes": {
      "Bearer": {
        "type": "apiKey",
        "description": "Insira o token JWT desta forma: Bearer {seu token}",
        "name": "Authorization",
        "in": "header"
      },
      "X-API-KEY": {
        "type": "apiKey",
        "description": "Informe sua API Key no campo abaixo. Exemplo: \"12345\"",
        "name": "X-API-KEY",
        "in": "header"
      }
-sh-4.2$ H=NOME_DO_HEADER
-sh-4.2$ P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
-sh-4.2$ K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
-sh-4.2$ printf 'header = "%s: %s"\n' "$H" "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
{
  "codigo": 401,
  "mensagem": "Não autorizado",
  "orientacao": "Informe uma API Key e/ou um token válido."
}
HTTP 401 0,271s
-sh-4.2$ unset K
-sh-4.2$ oc logs $P --tail=60 | grep -v "appsettings"
---> Running application ...
[11:01:19 INF] Iniciando aplica��o [PRIVADAS UNIDADES]...
[11:01:20 INF] Now listening on: http://[::]:8080
[11:01:20 INF] Application started. Press Ctrl+C to shut down.
[11:01:20 INF] Hosting environment: Production
[11:01:20 INF] Content root path: /opt/app-root/app
[11:03:07 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - null null
[11:03:08 INF] Aguarde, tentando conexão ao banco de dados.
[11:03:08 INF] Sucesso ao se conectar ao banco de dados.
[11:03:08 WRN] Failed to determine the https port for redirect.
[11:03:09 INF] Request GET /swagger/v2/swagger.json => 200
[11:03:09 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - 200 null application/json;charset=utf-8 1208.6017ms
[11:03:19 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:03:19 INF] Aguarde, tentando conexão ao banco de dados.
[11:03:19 INF] Sucesso ao se conectar ao banco de dados.
[11:03:19 INF] Request GET /v2/unidades/5554 => 401
[11:03:19 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 136.9172ms
-sh-4.2$ URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
-sh-4.2$ P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
-sh-4.2$ K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
-sh-4.2$ echo "tamanho da chave: ${#K}"
tamanho da chave: 34
-sh-4.2$ for i in 1 2 3; do
>   printf 'header = "X-API-KEY: %s"\n' "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
> done
{
  "codigo": 401,
  "mensagem": "Não autorizado",
  "orientacao": "Informe uma API Key e/ou um token válido."
}
HTTP 401 0,149s
{
  "codigo": 401,
  "mensagem": "Não autorizado",
  "orientacao": "Informe uma API Key e/ou um token válido."
}
HTTP 401 0,122s
{
  "codigo": 401,
  "mensagem": "Não autorizado",
  "orientacao": "Informe uma API Key e/ou um token válido."
}
HTTP 401 0,114s
-sh-4.2$ unset K
-sh-4.2$ oc logs $P --since=2m | grep -v "appsettings" | tail -80
[11:03:07 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - null null
[11:03:08 INF] Aguarde, tentando conexão ao banco de dados.
[11:03:08 INF] Sucesso ao se conectar ao banco de dados.
[11:03:08 WRN] Failed to determine the https port for redirect.
[11:03:09 INF] Request GET /swagger/v2/swagger.json => 200
[11:03:09 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - 200 null application/json;charset=utf-8 1208.6017ms
[11:03:19 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:03:19 INF] Aguarde, tentando conexão ao banco de dados.
[11:03:19 INF] Sucesso ao se conectar ao banco de dados.
[11:03:19 INF] Request GET /v2/unidades/5554 => 401
[11:03:19 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 136.9172ms
[11:04:01 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:04:01 INF] Aguarde, tentando conexão ao banco de dados.
[11:04:01 INF] Sucesso ao se conectar ao banco de dados.
[11:04:01 INF] Request GET /v2/unidades/5554 => 401
[11:04:01 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 17.0043ms
[11:04:02 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:04:02 INF] Aguarde, tentando conexão ao banco de dados.
[11:04:02 INF] Sucesso ao se conectar ao banco de dados.
[11:04:02 INF] Request GET /v2/unidades/5554 => 401
[11:04:02 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 17.6544ms
[11:04:02 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - null null
[11:04:02 INF] Aguarde, tentando conexão ao banco de dados.
[11:04:02 INF] Sucesso ao se conectar ao banco de dados.
[11:04:02 INF] Request GET /v2/unidades/5554 => 401
[11:04:02 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v2/unidades/5554 - 401 null application/json 17.0304ms
-sh-4.2$
