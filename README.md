Prezados,

Informamos que, durante a análise do erro 504 no SIMCN (DES), foi verificado que as rotas simcn-front-end-v3-des e simcn-v3-backend-des, no OKD, estavam sem timeout configurado.

Em 23/12/2026, o timeout das duas rotas foi ajustado para 120 segundos, conforme solicitado nesta demanda.

A validação depende de teste com usuário logado no sistema. Tentamos contato com o Igor Thiago (C159949), porém não tivemos retorno até o momento.

Dessa forma, estamos encerrando esta demanda, com o ajuste de timeout aplicado e sem a confirmação do solicitante.

Caso o erro persista, solicitamos a abertura de uma nova REQ, referenciando a WO0000082659073 e contendo:

Data e horário do teste;
URL da chamada com erro;
Tempo decorrido até o erro (F12 > Rede);
Print da resposta da chamada;
Nome e contato de um responsável disponível para acompanhar o teste.

Atenciosamente,
Jessé Batista - P585600
CTIS / CESTI Esteira DevOps DES/TQS - NPRD
