Ambientes SIFEC 2 a 5 (DES) e TQS verificados em 24/12/2026.

CAUSA (DES)
As instâncias do SIFEC 2, 3, 4 e 5, hospedadas na VM SBRDEAPLLX067, estavam em estado FAILED no domain JBoss, gerando o Erro 404 nas URLs. A origem da falha não foi determinada, pois não houve acesso aos logs da VM (chave SSH do host alterada, pendente de confirmação pela Infraestrutura).

AÇÕES E SITUAÇÃO - DES
- SIFEC 2, 4 e 5: instâncias iniciadas pelo Domain Controller, em STARTED.
- SIFEC 3: instância iniciada e tela de login acessível, porém a inicialização não foi concluída (permaneceu em STARTING). Na primeira tentativa, a instância voltou a FAILED após cerca de 20 minutos, podendo ocorrer nova indisponibilidade. Os demais ambientes da mesma VM subiram normalmente, o que indica possível problema em módulo específico do SIFEC 3, a ser avaliado pela equipe da aplicação.
- Ajuste realizado no grupo sifec-intranet3: max-permgen-size de 512m para 1024m, sem efeito sobre a falha.

SITUAÇÃO - TQS
- SIFEC 2, 3 e 4: acessíveis, com redirecionamento para o login.
- sifec.tqs.caixa e sifec5.tqs.caixa: falha no handshake TLS na VIP 10.116.16.25, antes de chegar à aplicação. Caso estejam em uso, é necessária demanda à equipe responsável pelo balanceador para verificar certificado/SNI.

PRÓXIMOS PASSOS
- Solicitante: validar os acessos e confirmar o uso de sifec.tqs.caixa e sifec5.tqs.caixa.
- Equipe SIFEC: avaliar os módulos do SIFEC 3. Persistindo a falha, abrir nova demanda para análise dos logs.
