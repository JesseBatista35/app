1. Descobrir o caminho e o nome do header da API Key

bash
URL=https://siico-infocorp-privadas-unidades-des.apps.nprd.caixa
curl -sk $URL/swagger/v2/swagger.json > /tmp/sw.json
grep -oE '"/v2/[^"]*"' /tmp/sw.json | sort -u
grep -A12 '"securitySchemes"' /tmp/sw.json

2. Chamar a unidade 5554 sem mostrar a chave

Troque NOME_DO_HEADER pelo name que aparecer em securitySchemes e ajuste o caminho, se for diferente:

bash
H=NOME_DO_HEADER
P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Running/{print $1}')
K=$(oc exec $P -- cat /usr/src/app/secrets_files/SIICO_DES/SIICO_BT_APIKEY)
printf 'header = "%s: %s"\n' "$H" "$K" | curl -sk -K - -w '\nHTTP %{http_code} %{time_total}s\n' $URL/v2/unidades/5554
unset K
oc logs $P --tail=60 | grep -v "appsettings"

3. Repetir pelo gateway

Este é o teste que vale para a W.O. Peça ao solicitante para refazer a chamada original no Postman (api.des.caixa:8443/.../v2/unidades/5554).

Backend direto	Pelo gateway	Conclusão
200	200	Resolvido, pode fechar
200	500	Problema no gateway: encaminhar ao time do API Gateway com o horário da chamada
500	500	Aplicação ou banco: me mande o stack trace
401	-	Header ou chave errados no teste; não indica falha da API

Me mande o resultado. Quando a chamada pelo gateway voltar 200, eu monto o texto da W.O.

Como o Claude está se saindo nesta sessão?
