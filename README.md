-sh-4.2$ oc project siico-des
Now using project "siico-des" on server "https://api.nprd.caixa:6443".
-sh-4.2$ oc logs siico-infocorp-privadas-unidades-des-14-deploy
--> Scaling up siico-infocorp-privadas-unidades-des-14 from 0 to 1, scaling down siico-infocorp-privadas-unidades-des-13 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling siico-infocorp-privadas-unidades-des-14 up to 1
error: timed out waiting for any update progress to be made
-sh-4.2$ oc rollout history dc/siico-infocorp-privadas-unidades-des
deploymentconfigs "siico-infocorp-privadas-unidades-des"
REVISION        STATUS          CAUSE
12              Complete        manual change
13              Complete        manual change
14              Failed          manual change

-sh-4.2$ oc describe dc siico-infocorp-privadas-unidades-des
Name:           siico-infocorp-privadas-unidades-des
Namespace:      siico-des
Created:        11 months ago
Labels:         CGC_DES=7390
                CGC_OPS=7259
                app=siico-infocorp-privadas-unidades-des
                application=siico-infocorp-privadas-unidades-des
                template=dotnetcore-caixa-release
Description:    Defines how to deploy the application server
Annotations:    <none>
Latest Version: 14
Selector:       name=siico-infocorp-privadas-unidades-des
Replicas:       1
Triggers:       <none>
Strategy:       Rolling
Template:
Pod Template:
  Labels:       CGC_DES=7390
                CGC_OPS=7259
                app=siico-infocorp-privadas-unidades-des
                name=siico-infocorp-privadas-unidades-des
  Init Containers:
   secrets-agent-sidecar:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2
    Port:       <none>
    Host Port:  <none>
    Limits:
      memory:   400Mi
    Environment:
      SECRETS_PATH:     /usr/src/app/secrets_files
      BT_API_URL:       https://sicsn.caixa/BeyondTrust/api/public/v3
      CLIENT_ID:        <set to the key 'BT_CLIENT_ID' in secret 'bt-client-secret-siico-infocorp-privadas-unidades-des'>       Optional: false
      CLIENT_SECRET:    <set to the key 'BT_CLIENT_SECRET' in secret 'bt-client-secret-siico-infocorp-privadas-unidades-des'>   Optional: false
      BT_API_VERSION:   3.1
      SECRETS_LIST:     SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
      BT_VERIFY_CA:     False
    Mounts:
      /usr/src/app/secrets_files from secrets (rw)
   secrets-check:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552
    Port:       <none>
    Host Port:  <none>
    Command:
      /bin/bash
      /script/bt-check.sh
    Environment:
      SECRETS_PATH:     /usr/src/app/secrets_files
      SECRETS_LIST:     SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
    Mounts:
      /script from script-bt-volume (rw)
      /usr/src/app/secrets_files from secrets (rw)
  Containers:
   siico-infocorp-privadas-unidades-des:
    Image:      default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siico-infocorp-privadas-unidades:0.0.0.6-SNAPSHOT
    Port:       8080/TCP
    Host Port:  0/TCP
    Limits:
      cpu:      500m
      memory:   2Gi
    Requests:
      cpu:      50m
      memory:   256Mi
    Liveness:   tcp-socket :8080 delay=15s timeout=3s period=10s #success=1 #failure=3
    Readiness:  tcp-socket :8080 delay=25s timeout=5s period=10s #success=1 #failure=3
    Environment:
      TZ:                               America/Sao_Paulo
      BEYONDTRUST_LOGGING_ENABLED:      true
      DB_DATABASE_001:                  RJKDB2DSD0
      DB_SERVER_001:                    10.216.80.110:448
      DB_TYPE:                          DB2
      DB_USERID_001:                    SICODR01
      ELASTIC_APM_ENVIRONMENT:          des
      ELASTIC_APM_GLOBAL_LABELS:        deployment=siico-infocorp-privadas-unidades
      ELASTIC_APM_SERVER_URL:           http://apm-server-devops.produtos.caixa
      ELASTIC_APM_SERVICE_NAME:         siico-infocorp-privadas-unidades
      LD_LIBRARY_PATH:                  /opt/app-root/app/clidriver/lib
      LOGGING_DATABASE_ENABLED:         false
      LOGGING_REQUEST_ENABLED:          false
      SIICO_API_KEY:
      SSO_SIICO_CLIENT_ID:              cli-ser-ico
      SSO_SIICO_CLIENT_SECRET:
      SSO_TOKEN_URL:                    https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
      VAULT_LOCATION:                   /usr/src/app/secrets_files/SIICO_DES
    Mounts:
      /usr/src/app/secrets_files from secrets (rw)
  Volumes:
   secrets:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:     Memory
   script-bt-volume:
    Type:       ConfigMap (a volume populated by a ConfigMap)
    Name:       siico-infocorp-privadas-unidades-des-script-bt-check
    Optional:   false

Deployment #14 (latest):
        Created:        7 days ago
        Status:         Failed
        Replicas:       0 current / 0 desired
Deployment #13:
        Name:           siico-infocorp-privadas-unidades-des-13
        Created:        7 months ago
        Status:         Complete
        Replicas:       1 current / 1 desired
        Selector:       deployment=siico-infocorp-privadas-unidades-des-13,deploymentconfig=siico-infocorp-privadas-unidades-des,name=siico-infocorp-privadas-unidades-des
        Labels:         CGC_DES=7390,CGC_OPS=7259,app=siico-infocorp-privadas-unidades-des,application=siico-infocorp-privadas-unidades-des,openshift.io/deployment-config.name=siico-infocorp-privadas-unidades-des,template=dotnetcore-caixa-release
        Pods Status:    1 Running / 0 Waiting / 0 Succeeded / 0 Failed
Deployment #12:
        Created:        9 months ago
        Status:         Complete
        Replicas:       0 current / 0 desired
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs siico-infocorp-privadas-unidades-des-13-htb26 --tail=300
---> Running application ...
[16:19:58 INF] Iniciando aplica��o [PRIVADAS UNIDADES]...
[16:19:58 WRN] [BT] DB2 Vari�veos appsettings: SICODR01, pr32wbfn, 10.216.80.110:448, RJKDB2DSD0
[16:19:59 INF] Now listening on: http://[::]:8080
[16:19:59 INF] Application started. Press Ctrl+C to shut down.
[16:19:59 INF] Hosting environment: Production
[16:19:59 INF] Content root path: /opt/app-root/app
[16:22:42 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - null null
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 WRN] Failed to determine the https port for redirect.
[16:22:43 INF] Request GET /swagger/index.html => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - 200 null text/html;charset=utf-8 1173.6952ms
[16:22:43 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - null null
[16:22:43 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - null null
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 INF] Sending file. Request path: '/index.css'. Physical path: 'N/A'
[16:22:43 INF] Request GET /swagger/index.css => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - 200 202 text/css 114.5732ms
[16:22:43 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - null null
[16:22:43 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - null null
[16:22:43 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - null null
[16:22:43 INF] Sending file. Request path: '/swagger-ui.css'. Physical path: 'N/A'
[16:22:43 INF] Request GET /swagger/swagger-ui.css => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - 200 154948 text/css 126.8526ms
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:43 INF] Sucesso ao se conectar ao banco de dados.
[16:22:43 INF] Request GET /swagger/index.js => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - 200 null application/javascript;charset=utf-8 101.1234ms
[16:22:43 INF] Sending file. Request path: '/swagger-ui-standalone-preset.js'. Physical path: 'N/A'
[16:22:43 INF] Request GET /swagger/swagger-ui-standalone-preset.js => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - 200 229223 text/javascript 102.0428ms
[16:22:43 INF] Sending file. Request path: '/swagger-ui-bundle.js'. Physical path: 'N/A'
[16:22:43 INF] Request GET /swagger/swagger-ui-bundle.js => 200
[16:22:43 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - 200 1466324 text/javascript 103.1411ms
[16:22:44 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - null null
[16:22:44 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:44 INF] Sucesso ao se conectar ao banco de dados.
[16:22:44 INF] Request GET /swagger/v1/swagger.json => 200
[16:22:44 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - 200 null application/json;charset=utf-8 237.1818ms
[16:22:52 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - null null
[16:22:52 INF] Aguarde, tentando conexão ao banco de dados.
[16:22:52 INF] Sucesso ao se conectar ao banco de dados.
[16:22:52 INF] Request GET /v1/dominios/unidades/tipos => 401
[16:22:52 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - 401 null application/json 136.0651ms
[10:01:35 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - null null
[10:01:35 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:35 INF] Sucesso ao se conectar ao banco de dados.
[10:01:35 INF] Request GET /swagger/index.html => 200
[10:01:35 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - 200 null text/html;charset=utf-8 67.6211ms
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - null null
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - null null
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Sending file. Request path: '/swagger-ui.css'. Physical path: 'N/A'
[10:01:36 INF] Request GET /swagger/swagger-ui.css => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - 200 154948 text/css 13.3491ms
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Sending file. Request path: '/index.css'. Physical path: 'N/A'
[10:01:36 INF] Request GET /swagger/index.css => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - 200 202 text/css 13.936ms
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - null null
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - null null
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Sending file. Request path: '/swagger-ui-bundle.js'. Physical path: 'N/A'
[10:01:36 INF] Request GET /swagger/swagger-ui-bundle.js => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - 200 1466324 text/javascript 21.2766ms
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - null null
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Sending file. Request path: '/swagger-ui-standalone-preset.js'. Physical path: 'N/A'
[10:01:36 INF] Request GET /swagger/swagger-ui-standalone-preset.js => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - 200 229223 text/javascript 14.1284ms
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Request GET /swagger/index.js => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - 200 null application/javascript;charset=utf-8 56.4411ms
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - null null
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Request GET /swagger/v1/swagger.json => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - 200 null application/json;charset=utf-8 36.5528ms
[10:01:36 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/favicon-32x32.png - null null
[10:01:36 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:36 INF] Sucesso ao se conectar ao banco de dados.
[10:01:36 INF] Sending file. Request path: '/favicon-32x32.png'. Physical path: 'N/A'
[10:01:36 INF] Request GET /swagger/favicon-32x32.png => 200
[10:01:36 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/favicon-32x32.png - 200 628 image/png 12.14ms
[10:01:42 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - null null
[10:01:42 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:42 INF] Sucesso ao se conectar ao banco de dados.
[10:01:42 INF] Request GET /v1/dominios/unidades/tipos => 401
[10:01:42 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - 401 null application/json 22.2075ms
[10:01:50 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - null null
[10:01:50 INF] Aguarde, tentando conexão ao banco de dados.
[10:01:50 INF] Sucesso ao se conectar ao banco de dados.
[10:01:50 INF] Request GET /v1/dominios/unidades/situacoes => 401
[10:01:50 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - 401 null application/json 13.6406ms
[10:02:47 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - null null
[10:02:47 INF] Aguarde, tentando conexão ao banco de dados.
[10:02:47 INF] Sucesso ao se conectar ao banco de dados.
[10:02:47 INF] Executing endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API)'
[10:02:47 INF] Route matched with {action = "ObterSituacoesUnidade", controller = "Unidade"}. Executing controller action with signature System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Mvc.IActionResult] ObterSituacoesUnidade() on controller SIICO.Integracao.API.Controllers.V1.UnidadeController (SIICO.Integracao.API).
[10:02:47 INF] Executing action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API) - Validation state: Valid
[10:02:47 INF]
[10:02:47 INF] ------------------------------ NOVA REQUISIÇÃO (2026-07-16 13:02.47) ----------------------------------
[10:02:47 INF]
[10:02:47 INF] ---------------------------------- PAYLOAD DA REQUISIÇÃO ----------------------------------
[10:02:47 INF] ""
[10:02:47 INF]
[10:02:47 INF] ### Iniciando consulta de situacoes de unidades ###
[10:02:47 INF] Executed action SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API) in 128.8604ms
[10:02:47 INF] Executed endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API)'
[10:02:47 INF] Request GET /v1/dominios/unidades/situacoes => 200
[10:02:47 ERR] An unhandled exception has occurred while executing the request.
IBM.Data.Db2.DB2Exception (0x80004005): ERROR [08001] [IBM] SQL30081N  A communication error has been detected. Communication protocol being used: "TCP/IP".  Communication API being used: "SOCKETS".  Location where the error was detected: "10.216.80.110".  Communication function detecting the error: "send".  Protocol specific error code(s): "110", "*", "*".  SQLSTATE=08001

   at IBM.Data.Db2.DB2Command.ExecuteReaderObject(CommandBehavior behavior, String method, DB2CursorType reqCursorType, Boolean abortOnOptValueChg, Boolean skipDeleted, Boolean isResultSet, Int32 maxRows, Boolean skipInitialValidation)
   at IBM.Data.Db2.DB2Command.ExecuteReaderObject(CommandBehavior behavior, String method)
   at IBM.Data.Db2.DB2Command.ExecuteReader(CommandBehavior behavior)
   at IBM.Data.Db2.DB2Command.ExecuteDbDataReader(CommandBehavior behavior)
   at Dapper.SqlMapper.ExecuteReaderWithFlagsFallback(IDbCommand cmd, Boolean wasClosed, CommandBehavior behavior) in /_/Dapper/SqlMapper.cs:line 1185
   at Dapper.SqlMapper.QueryImpl[T](IDbConnection cnn, CommandDefinition command, Type effectiveType)+MoveNext() in /_/Dapper/SqlMapper.cs:line 1213
   at System.Collections.Generic.List`1..ctor(IEnumerable`1 collection)
   at System.Linq.Enumerable.ToList[TSource](IEnumerable`1 source)
   at Dapper.SqlMapper.Query[T](IDbConnection cnn, String sql, Object param, IDbTransaction transaction, Boolean buffered, Nullable`1 commandTimeout, Nullable`1 commandType) in /_/Dapper/SqlMapper.cs:line 844
   at SIICO.Integracao.DB2.Plugin.DB2Provider.QueryEnumerable[T](String connectionString, String sql, Object param) in C:\Desenvolvimento\NET-Bibliotecas\SIICO.Integracao.Plugins\DB2Provider.cs:line 77
   at SIICO.Integracao.Infraestrutura.Repositorios.UnidadeRepositorio.ObterSituacoesUnidadeV1() in /opt/ads-agent/_work/56/s/SIICO.Integracao.Infrastructure/Repositorios/UnidadeRepositorio.cs:line 56
   at SIICO.Integracao.Aplicacao.Servicos.UnidadeServico.ObterSituacoesUnidadeV1() in /opt/ads-agent/_work/56/s/SIICO.Integracao.Application/Servicos/UnidadeServico.cs:line 72
   at SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade() in /opt/ads-agent/_work/56/s/SIICO.Integracao.API/Controllers/V1/UnidadeController.cs:line 68
   at Microsoft.AspNetCore.Mvc.Infrastructure.ActionMethodExecutor.TaskOfIActionResultExecutor.Execute(ActionContext actionContext, IActionResultTypeMapper mapper, ObjectMethodExecutor executor, Object controller, Object[] arguments)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.<InvokeActionMethodAsync>g__Logged|12_1(ControllerActionInvoker invoker)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.<InvokeNextActionFilterAsync>g__Awaited|10_0(ControllerActionInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.Rethrow(ActionExecutedContextSealed context)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.Next(State& next, Scope& scope, Object& state, Boolean& isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.InvokeInnerFilterAsync()
--- End of stack trace from previous location ---
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeFilterPipelineAsync>g__Awaited|20_0(ResourceInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeAsync>g__Logged|17_1(ResourceInvoker invoker)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeAsync>g__Logged|17_1(ResourceInvoker invoker)
   at Microsoft.AspNetCore.Routing.EndpointMiddleware.<Invoke>g__AwaitRequestTask|7_0(Endpoint endpoint, Task requestTask, ILogger logger)
   at SIICO.Integracao.Infraestrutura.Middleware.ApiKeyMiddleware.Invoke(HttpContext context, IConfiguration configuration) in /opt/ads-agent/_work/56/s/SIICO.Integracao.Infrastructure/Middleware/ApiKeyMiddleware.cs:line 33
   at Swashbuckle.AspNetCore.SwaggerUI.SwaggerUIMiddleware.Invoke(HttpContext httpContext)
   at Swashbuckle.AspNetCore.Swagger.SwaggerMiddleware.Invoke(HttpContext httpContext, ISwaggerProvider swaggerProvider)
   at SIICO.Integracao.Infraestrutura.Middleware.RequestLoggingMiddleware.Invoke(HttpContext context) in /opt/ads-agent/_work/56/s/SIICO.Integracao.Infrastructure/Middleware/RequestLoggingMiddleware.cs:line 21
   at SIICO.Integracao.Infraestrutura.Middleware.TestConnectionMiddleware.InvokeAsync(HttpContext context) in /opt/ads-agent/_work/56/s/SIICO.Integracao.Infrastructure/Middleware/DatabaseConnectionMiddleware.cs:line 46
   at Microsoft.AspNetCore.Diagnostics.StatusCodePagesMiddleware.Invoke(HttpContext context)
   at Microsoft.AspNetCore.Diagnostics.ExceptionHandlerMiddlewareImpl.<Invoke>g__Awaited|10_0(ExceptionHandlerMiddlewareImpl middleware, HttpContext context, Task task)
[10:02:47 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - 500 null application/json 182.3517ms
[10:03:07 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - null null
[10:03:07 INF] Aguarde, tentando conexão ao banco de dados.
[10:03:07 INF] Sucesso ao se conectar ao banco de dados.
[10:03:07 INF] Executing endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API)'
[10:03:07 INF] Route matched with {action = "ObterSituacoesUnidade", controller = "Unidade"}. Executing controller action with signature System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Mvc.IActionResult] ObterSituacoesUnidade() on controller SIICO.Integracao.API.Controllers.V1.UnidadeController (SIICO.Integracao.API).
[10:03:07 INF] Executing action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API) - Validation state: Valid
[10:03:07 INF]
[10:03:07 INF] ------------------------------ NOVA REQUISIÇÃO (2026-07-16 13:03.07) ----------------------------------
[10:03:07 INF]
[10:03:07 INF] ---------------------------------- PAYLOAD DA REQUISIÇÃO ----------------------------------
[10:03:07 INF] ""
[10:03:07 INF]
[10:03:07 INF] ### Iniciando consulta de situacoes de unidades ###
[10:03:07 INF] ### Consulta de situacoes da unidades efetuada ###
[10:03:07 INF] Executed action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API), returned result Microsoft.AspNetCore.Mvc.OkObjectResult in 86.1009ms.
[10:03:07 INF] Executing OkObjectResult, writing value of type 'System.Collections.Generic.List`1[[SIICO.Integracao.Aplicacao.DTOs.Response.SituacaoUnidadeResponse, SIICO.Integracao.Aplicacao, Version=0.0.0.6, Culture=neutral, PublicKeyToken=null]]'.
[10:03:07 INF] Executed action SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API) in 104.6688ms
[10:03:07 INF] Executed endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterSituacoesUnidade (SIICO.Integracao.API)'
[10:03:07 INF] Request GET /v1/dominios/unidades/situacoes => 200
[10:03:07 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/situacoes - 200 301 application/json; charset=utf-8 145.1768ms
[10:03:28 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - null null
[10:03:28 INF] Aguarde, tentando conexão ao banco de dados.
[10:03:28 INF] Sucesso ao se conectar ao banco de dados.
[10:03:28 INF] Executing endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API)'
[10:03:28 INF] Route matched with {action = "ObterTiposUnidadeLegado", controller = "Unidade"}. Executing controller action with signature System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Mvc.IActionResult] ObterTiposUnidadeLegado() on controller SIICO.Integracao.API.Controllers.V1.UnidadeController (SIICO.Integracao.API).
[10:03:28 INF] Executing action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API) - Validation state: Valid
[10:03:28 INF]
[10:03:28 INF] ------------------------------ NOVA REQUISIÇÃO (2026-07-16 13:03.28) ----------------------------------
[10:03:28 INF]
[10:03:28 INF] ---------------------------------- PAYLOAD DA REQUISIÇÃO ----------------------------------
[10:03:28 INF] ""
[10:03:28 INF]
[10:03:28 INF] ### Iniciando consulta de tipos de unidades V1 ###
[10:03:28 INF] ### Consulta de tipos de unidades efetuada ###
[10:03:28 INF] Executed action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API), returned result Microsoft.AspNetCore.Mvc.ObjectResult in 22.3627ms.
[10:03:28 INF] Executing ObjectResult, writing value of type 'SIICO.Integracao.Infraestrutura.Models.ErroModel'.
[10:03:28 INF] Executed action SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API) in 26.544ms
[10:03:28 INF] Executed endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API)'
[10:03:28 INF] Request GET /v1/dominios/unidades/tipos => 404
[10:03:28 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - 404 91 application/json; charset=utf-8 42.2717ms
[10:03:34 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - null null
[10:03:34 INF] Aguarde, tentando conexão ao banco de dados.
[10:03:34 INF] Sucesso ao se conectar ao banco de dados.
[10:03:34 INF] Executing endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API)'
[10:03:34 INF] Route matched with {action = "ObterTiposUnidadeLegado", controller = "Unidade"}. Executing controller action with signature System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Mvc.IActionResult] ObterTiposUnidadeLegado() on controller SIICO.Integracao.API.Controllers.V1.UnidadeController (SIICO.Integracao.API).
[10:03:34 INF] Executing action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API) - Validation state: Valid
[10:03:34 INF]
[10:03:34 INF] ------------------------------ NOVA REQUISIÇÃO (2026-07-16 13:03.34) ----------------------------------
[10:03:34 INF]
[10:03:34 INF] ---------------------------------- PAYLOAD DA REQUISIÇÃO ----------------------------------
[10:03:34 INF] ""
[10:03:34 INF]
[10:03:34 INF] ### Iniciando consulta de tipos de unidades V1 ###
[10:03:34 INF] ### Consulta de tipos de unidades efetuada ###
[10:03:34 INF] Executed action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API), returned result Microsoft.AspNetCore.Mvc.ObjectResult in 12.9369ms.
[10:03:34 INF] Executing ObjectResult, writing value of type 'SIICO.Integracao.Infraestrutura.Models.ErroModel'.
[10:03:34 INF] Executed action SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API) in 13.4922ms
[10:03:34 INF] Executed endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterTiposUnidadeLegado (SIICO.Integracao.API)'
[10:03:34 INF] Request GET /v1/dominios/unidades/tipos => 404
[10:03:34 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/dominios/unidades/tipos - 404 91 application/json; charset=utf-8 25.6084ms
[10:03:44 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/unidades - null null
[10:03:44 INF] Aguarde, tentando conexão ao banco de dados.
[10:03:44 INF] Sucesso ao se conectar ao banco de dados.
[10:03:44 INF] Executing endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterUnidadesAtivasInativas (SIICO.Integracao.API)'
[10:03:44 INF] Route matched with {action = "ObterUnidadesAtivasInativas", controller = "Unidade"}. Executing controller action with signature System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Mvc.IActionResult] ObterUnidadesAtivasInativas(Int32) on controller SIICO.Integracao.API.Controllers.V1.UnidadeController (SIICO.Integracao.API).
[10:03:44 INF] Executing action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterUnidadesAtivasInativas (SIICO.Integracao.API) - Validation state: Valid
[10:03:44 INF]
[10:03:44 INF] ------------------------------ NOVA REQUISIÇÃO (2026-07-16 13:03.44) ----------------------------------
[10:03:44 INF]
[10:03:44 INF] ---------------------------------- PAYLOAD DA REQUISIÇÃO ----------------------------------
[10:03:44 INF] 0
[10:03:44 INF]
[10:03:44 INF] Executed action method SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterUnidadesAtivasInativas (SIICO.Integracao.API), returned result Microsoft.AspNetCore.Mvc.ObjectResult in 0.8642ms.
[10:03:44 INF] Executing ObjectResult, writing value of type 'SIICO.Integracao.Infraestrutura.Models.ErroModel'.
[10:03:44 INF] Executed action SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterUnidadesAtivasInativas (SIICO.Integracao.API) in 11.9295ms
[10:03:44 INF] Executed endpoint 'SIICO.Integracao.API.Controllers.V1.UnidadeController.ObterUnidadesAtivasInativas (SIICO.Integracao.API)'
[10:03:44 INF] Request GET /v1/unidades => 404
[10:03:44 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/v1/unidades - 404 91 application/json; charset=utf-8 31.3123ms
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - null null
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Request GET /swagger/index.html => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.html - 200 null text/html;charset=utf-8 32.8344ms
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - null null
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - null null
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Sending file. Request path: '/swagger-ui.css'. Physical path: 'N/A'
[12:36:51 INF] Request GET /swagger/swagger-ui.css => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui.css - 200 154948 text/css 15.5995ms
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - null null
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - null null
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Sending file. Request path: '/index.css'. Physical path: 'N/A'
[12:36:51 INF] Request GET /swagger/index.css => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.css - 200 202 text/css 68.2871ms
[12:36:51 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - null null
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:51 INF] Sucesso ao se conectar ao banco de dados.
[12:36:51 INF] Request GET /swagger/index.js => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/index.js - 200 null application/javascript;charset=utf-8 10.8378ms
[12:36:51 INF] Sending file. Request path: '/swagger-ui-standalone-preset.js'. Physical path: 'N/A'
[12:36:51 INF] Request GET /swagger/swagger-ui-standalone-preset.js => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-standalone-preset.js - 200 229223 text/javascript 37.7876ms
[12:36:51 INF] Sending file. Request path: '/swagger-ui-bundle.js'. Physical path: 'N/A'
[12:36:51 INF] Request GET /swagger/swagger-ui-bundle.js => 200
[12:36:51 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/swagger-ui-bundle.js - 200 1466324 text/javascript 120.8018ms
[12:36:52 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - null null
[12:36:52 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:52 INF] Sucesso ao se conectar ao banco de dados.
[12:36:52 INF] Request GET /swagger/v1/swagger.json => 200
[12:36:52 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v1/swagger.json - 200 null application/json;charset=utf-8 73.8326ms
[12:36:52 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/favicon-32x32.png - null null
[12:36:52 INF] Aguarde, tentando conexão ao banco de dados.
[12:36:52 INF] Sucesso ao se conectar ao banco de dados.
[12:36:52 INF] Sending file. Request path: '/favicon-32x32.png'. Physical path: 'N/A'
[12:36:52 INF] Request GET /swagger/favicon-32x32.png => 200
[12:36:52 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/favicon-32x32.png - 200 628 image/png 17.0956ms
[12:49:54 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - null null
[12:49:54 INF] Aguarde, tentando conexão ao banco de dados.
[12:49:54 INF] Sucesso ao se conectar ao banco de dados.
[12:49:54 INF] Request GET /swagger/v2/swagger.json => 200
[12:49:54 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v2/swagger.json - 200 null application/json;charset=utf-8 34.6029ms
[12:50:27 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v3/swagger.json - null null
[12:50:27 INF] Aguarde, tentando conexão ao banco de dados.
[12:50:27 INF] Sucesso ao se conectar ao banco de dados.
[12:50:27 INF] Request GET /swagger/v3/swagger.json => 200
[12:50:27 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/swagger/v3/swagger.json - 200 null application/json;charset=utf-8 18.9271ms
[11:29:13 INF] Request starting HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/ - null null
[11:29:13 INF] Aguarde, tentando conexão ao banco de dados.
[11:29:13 INF] Sucesso ao se conectar ao banco de dados.
[11:29:13 INF] Request GET / => 401
[11:29:13 INF] Request finished HTTP/1.1 GET http://siico-infocorp-privadas-unidades-des.apps.nprd.caixa/ - 401 null application/json 85.1285ms
-sh-4.2$ oc logs siico-infocorp-privadas-unidades-des-13-htb26 --since=24h \
>   | grep -iE "error|exception|timeout|refused|ORA-|SQL|password|login" | tail -50
-sh-4.2$ D=siico-infocorp-privadas-unidades-des
-sh-4.2$ diff <(oc get rc $D-13 -o yaml) <(oc get rc $D-14 -o yaml)
-sh: erro de sintaxe próximo do `token' não esperado `('
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout latest dc/siico-infocorp-privadas-unidades-des
deploymentconfig.apps.openshift.io/siico-infocorp-privadas-unidades-des rolled out
-sh-4.2$ oc rollout status dc/siico-infocorp-privadas-unidades-des
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for rollout to finish: 1 old replicas are pending termination...
