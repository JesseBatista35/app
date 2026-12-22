Verificar e corrigir a impossibilidade de atualização da versão do driver JDBC do PostgreSQL na esteira do SIMIL-INTERNET após a instalação do módulo no JBoss, conforme detalhamento em REQ.

Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 22/12/2026 14:13:24
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezado(a),

Informamos que sua solicitação foi recebida.

Conforme definição da Coordenação NPRD (CESTI36) e em conformidade com o fluxo de atendimento estabelecido para a Esteira DevOps NPRD, os atendimentos realizados por esta equipe seguem SLAs específicos, distintos dos praticados pelas demais macrocélulas.

Dessa forma, o SLA desta solicitação foi ajustado para até 24 horas úteis, prazo aplicável à sua classificação.

Nesse período, a demanda será analisada para validação do escopo de atuação da equipe e definição do tratamento adequado.

Caso seja identificado que a solicitação não pertence ao escopo de atendimento da Esteira DevOps NPRD, a demanda será direcionada à equipe responsável, observando os fluxos e processos vigentes.

Novas informações e atualizações serão registradas diretamente nesta WO.

Atenciosamente,

Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 22/12/2026 07:38:09
Criado por	 P695115
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,

Bom dia.

Durante processo de analise validamos que o script verifica apenas se o módulo org.postgresql está instalado. Caso exista, ele ignora a atualização, mesmo que o JAR instalado seja de uma versão anterior.

Por sua vez realizamos um ajuste para atender essa solicitação que foi uma correção com o intuito de realizar a substituição do módulo existente pelo driver postgresql-42.7.8.jar.

Segue abaixo código com ajuste que foi implementado na branch master. Como não tenho permissão para criar uma nova release solicito que esta WO seja direcionada ao time de NPRD para criação e execução de nova release.

embed-server

# Verifica se o modulo PostgreSQL ja existe
if (outcome == success) of /core-service=module-loading/:list-resource-loader-paths(module=org.postgresql)

   echo PostgreSQL module already installed. Removing old version.

   # Remove o modulo existente
   module remove --name=org.postgresql --module-root-dir=/opt/jboss-eap/modules/system/layers/base

else

   echo PostgreSQL module not found. Installing new version.

end-if

# Instala o modulo PostgreSQL com o driver atualizado
module add --name=org.postgresql --resources=/tmp/src/postgresql-42.7.8.jar --dependencies=javax.api,javax.transaction.api --module-root-dir=/opt/jboss-eap/modules/system/layers/base

echo PostgreSQL JDBC 42.7.8 installation completed.

stop-embedded-server



Atenciosamente,
Marcos Cavaco
CTIS / CESTI / ESTEIRAS – Aplicação e Apresentação
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 14/12/2026 11:24:02
Criado por	 P919724
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Retomando análise da demanda.
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 10/12/2026 17:59:43
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 A CAIXA

Demanda fora do escopo de atendimento da equipe Esteira Devops NPRD.

Atte.

Esteira Devops NPRD
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 10/12/2026 10:23:43
Criado por	 P669476
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 À
Produção Online,

Segue demanda para avaliação e tratamento, conforme orientação do analista Marcos Aurelio da Silva Cavaco.

Atenciosamente,

CTIS/CESTI/ESTEIRA - APLICAÇÃO/DEVOPS
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 09/12/2026 10:39:31
Criado por	 P560785
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Verificar e corrigir a impossibilidade de atualização da versão do driver JDBC do PostgreSQL na esteira do SIMIL-INTERNET após a instalação do módulo no JBoss, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 09/12/2026 10:39:20
Criado por	 P560785
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082608338
Criado em	 09/12/2026 10:01:19
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Terça-feira, 22/12/2026 18:51:16
