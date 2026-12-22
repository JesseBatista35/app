Prezados,

Informamos que a esteira do SIGEC-portabilidade2-batch foi ajustada e a release foi executada com sucesso em DES.

Release: SIGEC-portabilidade2-batch-80
Stage: EC DES
Execução: 22/12/2026, às 17:35 (duração de 5m59s)
Resultado: Succeeded

Na execução, foram concluídas com sucesso as etapas de:
- Provisionamento do servidor via Terraform;
- Recuperação do pacote no Nexus;
- Configuração do JBoss e do Apache;
- Deploy das configurações e do pacote no JBoss;
- Verificação dos deployments (Check Deployments).

Com isso, a publicação em DES passa a ser feita pela esteira atual, no servidor provisionado por ela, e não mais no servidor antigo do JBoss, apontado na abertura do chamado.

As próximas gerações de pacote e publicações devem ser feitas por essa esteira. A validação funcional da aplicação fica a cargo da equipe de desenvolvimento.

Diante do exposto, a demanda foi atendida e a W.O. será encerrada. Caso seja identificado novo problema, solicitamos a abertura de uma nova requisição com as evidências e o log da execução.

Atenciosamente,

Jessé Batista
Esteira DevOps NPRD
