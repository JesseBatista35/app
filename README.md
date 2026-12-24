1. Reproduzir e ver quem gera o 500

bash
curl -vk -w '\nHTTP %{http_code} total %{time_total}s\n' \
  -H "Authorization: Bearer $TOKEN" \
  https://api.des.caixa:8443/informacoes-corporativas-privadas/v2/unidades/5554

Repita algumas vezes e com outra unidade. Se só a 5554 falhar, é dado ou aplicação. Olhe também os headers da resposta (Server, Via, ID de transação).

2. Achar o backend

Falta saber para qual URL o gateway encaminha essa API. O time do API Gateway ou o dev do SIICO informa. Se estiver no OKD (confirme o namespace, siico-des é suposição):

bash
oc get pods,dc,deploy,svc,endpoints,route -n siico-des
oc get events -n siico-des --sort-by=.lastTimestamp | tail -30
oc logs <pod> -n siico-des --since=15m | grep -iE "error|exception|timeout|refused|ORA-|SQL"

Se for JBoss em VM, veja o server.log no mesmo horário da chamada.

3. Chamar o backend direto, sem o gateway

Resultado	Causa provável	Quem trata
Backend responde 200	Gateway: URL de destino, certificado, regra de rede	Time do API Gateway / INFRA
Backend dá 500 e o log mostra banco ou credencial	Datasource, senha, firewall	Você, se for variável, secret ou release; senão, DBA ou rede
Backend dá 500 e o log mostra exceção de código	Aplicação	Dev do SIICO
Pod fora, sem endpoint ou 503	Deploy, quota, NFS, imagem	Você
A chamada não chega ao log do backend	Rota ou rede entre gateway e backend	API Gateway / rede

Como a W.O. cita a crise de segurança, vale checar se o servidor do SIICO, ou o banco dele, está entre as máquinas bloqueadas ou migradas. É só uma hipótese por enquanto.

O que falta na W.O.

O pedido de hostname e IP feito em 21/12 não tem resposta no histórico que você colou.
Faltam o módulo/repositório do SIICO, o horário do erro, a evidência do timeout e quais outras APIs falham.

Me mande a saída do passo 1 com os headers (sem o token) e o log do backend, se já souber onde ele roda. Com isso dá para fechar de quem é a falha.
