Prezados,

Informamos que, durante a análise do erro 504 no SIMCN (DES), foi verificado que as rotas simcn-front-end-v3-des e simcn-v3-backend-des, no OKD, estavam sem timeout configurado.

Em 23/12/2026, o timeout das duas rotas foi ajustado para 120 segundos.

Como o erro ocorre em chamadas autenticadas, é necessária a validação por um usuário com acesso ao sistema. Tentamos contato com o Igor Thiago (C159949), sem sucesso até o momento.

Solicitamos testar a tela de Ajuda (/administrativo/ajuda) com usuário logado e informar o resultado nesta WO. Caso o erro persista, favor encaminhar:

Data e horário do teste;
Tempo decorrido até o erro (F12 > Rede);
Print da resposta da chamada com erro.

A demanda permanecerá pendente, aguardando a validação do solicitante.

Atenciosamente,
Jessé Batista - P585600
CTIS / CESTI Esteira DevOps DES/TQS - NPRD
