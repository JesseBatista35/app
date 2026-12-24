Boa tarde! Verifiquei o batch legado do SIGEC Portabilidade (DES) no SBRDEAPLLX104. Ele está parado, e o Host Controller desse servidor está fora desde 13/12. Também desativei a inicialização automática da instância, para ela não voltar a concorrer com a versão nova.

Os IPs 10.116.98.52 e 10.116.98.53 informados são dos servidores Apache (SBRDEAPRLX052 e 053), e o batch não roda neles. O SBRDEAPLLX104 é o 10.116.94.211. Também não há outra instância do SIGEC Portabilidade nos servidores ativos desse domínio JBoss.

Podem refazer o teste da versão nova, por favor? Se algum lançamento ainda for consumido indevidamente, me enviem o identificador, a data e a hora. E o sigec-portabilidade2 legado, no mesmo servidor, também deve ficar desativado?



Prezados,

Foi verificada a instância legada SIGEC-PORTABILIDADE-BATCH_NODE1_LX104 (DES), no servidor SBRDEAPLLX104 (10.116.94.211).

Situação encontrada:

A instância não está em execução. O Host Controller do JBoss nesse servidor está parado desde 13/12/2026.
A instância estava configurada para iniciar automaticamente e voltaria a concorrer com a nova versão caso o Host Controller fosse iniciado.
Os IPs informados, 10.116.98.52 e 10.116.98.53, pertencem aos servidores Apache SBRDEAPRLX052 e SBRDEAPRLX053, nos quais o batch não é executado.

Ação realizada:

Desativada a inicialização automática da instância legada (auto-start alterado para "false" no host-slave.xml), com backup do arquivo original.
Verificado que não há outra instância do SIGEC Portabilidade nos servidores conectados a esse domínio JBoss.

Com isso, a instância legada permanece parada e não será iniciada automaticamente. O ambiente está liberado para os testes da nova versão, a serem realizados pela equipe solicitante.

Caso ainda ocorra consumo indevido de lançamentos, solicitamos a reabertura da REQ, informando o identificador do lançamento, a data e a hora, para análise de outra possível origem.

Demanda atendida.
