Prezados,

Demanda verificada e corrigida.

Causa: a falha na etapa "Create BT Sidecar" da release SIMPI-pix-carga-bacen vinha das tasks de EXPORT e CRIA_APP, que estavam em versões antigas e incompatíveis com a integração do BeyondTrust. Nessas versões, a variável RESOURCE_APP não era definida. Por isso o script do sidecar recebia o nome do DeploymentConfig vazio, e os comandos oc falhavam com "resource name may not be empty". A aplicação nem chegava a iniciar.

Correção: as tasks de EXPORT e CRIA_APP foram atualizadas para a versão mais recente, compatível com o BeyondTrust (alteração feita em 03/12/2026 por Mario Luiz Costa Marinho da Silva).

Validação: a release SIMPI-pix-carga-bacen-20261203.1404-1.0.0-SNAPSHOT(1), da branch feature/STRY00196849-vault-carga-bacen, foi executada com sucesso no stage OCP4 EC em 03/12/2026 às 14:11.

Encerrando a demanda. Se o erro voltar a ocorrer, favor abrir novo chamado com o log da execução.

Atenciosamente,
Jessé Batista – CTIS/CESTI
