Foi realizado teste a partir do servidor cadsvitrlx100 para os 17 IPs informados. Nenhum respondeu a ping, nenhum possui nome no DNS consultado e não houve acesso pelas portas administrativas 22 (SSH), 3389 (RDP) e 5985 (WinRM). Sem acesso aos servidores, não foi possível executar o teste de conexão a partir deles para o AGSQLDES100 (10.116.100.186, porta 22100).

O resultado não permite afirmar que os servidores estejam indisponíveis nem que estejam sem comunicação com o banco, pois o teste precisa ser executado em cada servidor de origem.

A demanda não apresenta evidência de erro nem a identificação dos servidores e das aplicações. Para continuidade, solicitamos a abertura de uma nova requisição para cada aplicação ou servidor, contendo:

Sistema/aplicação e ambiente
Hostname, IP e sistema operacional do servidor
Evidência do erro (print ou log), com data e hora
Resultado do teste executado no próprio servidor de origem:
Windows (PowerShell): Test-NetConnection 10.116.100.186 -Port 22100
Linux: nc -zv -w 5 10.116.100.186 22100
Número da requisição anterior em que a inacessibilidade foi identificada

O ping isolado não valida a comunicação com o banco, pois não testa a porta 22100.

Diante do exposto, a demanda está sendo encerrada.
