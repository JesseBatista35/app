crosoft.AspNetCore.Routing.EndpointMiddleware.<Invoke>g__AwaitRequestTask|7_0(Endpoint endpoint, Task requestTask, ILogger logger)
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
^C-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -l name=siico-infocorp-privadas-unidades-des
NAME                                            READY     STATUS                  RESTARTS      AGE
siico-infocorp-privadas-unidades-des-13-htb26   1/1       Running                 0             239d
siico-infocorp-privadas-unidades-des-15-pzc69   0/1       Init:CrashLoopBackOff   6 (79s ago)   7m3s
-sh-4.2$ oc logs dc/siico-infocorp-privadas-unidades-des --tail=20 | grep -v "appsettings"
W1224 13:45:14.496197       1 warnings.go:70] 10 warnings from admission webhook "validating.falcon-kac.crowdstrike.com": container(s) may possess Linux CAP_NET_RAW capability: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) may possess Linux CAP_SYS_ADMIN capability: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) missing securityContext.runAsNonRoot: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) not setting cpu/memory limits: {"initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) referencing secrets in environment variables: {"initContainer: secrets-agent-sidecar"}, container(s) running with either unconfined apparmor policy or no SELinux configuration: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) running with many capabilities: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) running without seccompProfile.type=RuntimeDefault: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) without securityContext: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-check"}, workload resource mounts service account token
--> Scaling up siico-infocorp-privadas-unidades-des-15 from 0 to 1, scaling down siico-infocorp-privadas-unidades-des-13 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling siico-infocorp-privadas-unidades-des-15 up to 1
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs -f dc/siico-infocorp-privadas-unidades-des | grep -v "appsettings"
W1224 13:45:14.496197       1 warnings.go:70] 10 warnings from admission webhook "validating.falcon-kac.crowdstrike.com": container(s) may possess Linux CAP_NET_RAW capability: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) may possess Linux CAP_SYS_ADMIN capability: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) missing securityContext.runAsNonRoot: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) not setting cpu/memory limits: {"initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) referencing secrets in environment variables: {"initContainer: secrets-agent-sidecar"}, container(s) running with either unconfined apparmor policy or no SELinux configuration: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) running with many capabilities: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) running without seccompProfile.type=RuntimeDefault: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-agent-sidecar", "initContainer: secrets-check"}, container(s) without securityContext: {"container: siico-infocorp-privadas-unidades-des", "initContainer: secrets-check"}, workload resource mounts service account token
--> Scaling up siico-infocorp-privadas-unidades-des-15 from 0 to 1, scaling down siico-infocorp-privadas-unidades-des-13 from 1 to 0 (keep 1 pods available, don't exceed 2 pods)
    Scaling siico-infocorp-privadas-unidades-des-15 up to 1
^C
-sh-4.2$ for p in $(oc get pods -n siico-des --no-headers | awk '$3=="Running"{print $1}'); do
>   n=$(oc logs $p -n siico-des --all-containers --since=1h 2>/dev/null | grep -c "unidades/5554")
>   [ "$n" -gt 0 ] && echo "$p: $n"
> done
-sh-4.2$
