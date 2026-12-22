Estamos com uma problema na geração do pacote, pela antiga esteira. 

O Nexus não está atualizando como pode ser visto nas imagens em anexo. 

No log sinaliza que foi no Nexus.

Um ponto observado é que a esteira ainda está indo no servidor antigo do JBoss, ambiente que não usamos mais. 

Foi feito um segundo envio, imagens em anexo nas notas.

Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 21/12/2026 17:05:44
Criado por	 P768728
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Prezados,
 
Informamos que, em decorrência da crise de segurança iniciada algumas semanas, diversas medidas emergenciais precisaram ser adotadas, incluindo bloqueios preventivos de máquinas, participação em salas de crise e execução de migrações emergenciais dos sistemas impactados.
 
Como consequência, houve um aumento significativo na demanda de WOs direcionadas à equipe, além da mobilização contínua dos analistas em múltiplas frentes críticas para mitigação dos impactos e restabelecimento dos ambientes afetados.
 
Esse cenário tem impactado diretamente nossa capacidade de atendimento das demandas regulares dentro do SLA de 24 horas.
 
Dessa forma, até que a situação seja normalizada, solicitamos a compreensão de todos em relação a eventuais atrasos nos atendimentos e entregas.
 
Ressaltamos que a equipe permanece empenhada em tratar as demandas com a maior brevidade possível, conciliando as atividades operacionais regulares com as ações emergenciais em andamento.
 
Desde já, agradecemos a compreensão e o apoio de todos.
 
Atenciosamente,
 
Patricia Vourakis
Preposta Sênior
Esteira DevOps NPRD
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 18/12/2026 14:32:00
Criado por	 P560785
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Verificar o  problema na geração do pacote, pela antiga esteira. O Nexus não está atualizando como pode ser visto nas imagens em anexo. No log sinaliza que foi no Nexus, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 18/12/2026 14:31:50
Criado por	 P560785
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 18/12/2026 09:40:16
Criado por	 P558217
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
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 18/12/2026 09:35:56
Criado por	 C148678
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Anexo do Registro de Solicitação.
ID da Ordem de Trabalho	 WO0000082713736
Criado em	 18/12/2026 09:35:54
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Terça-feira, 22/12/2026 19:13:30



ISSO AQUI JA FOI AJSUTADO,, 



Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIGEC-portabilidade2-batch
/
SIGEC-portabilidade2-batch-80
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
SIGEC-portabilidade2-batch

SIGEC-portabilidade2-batch-80


EC DES

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 22/12/2026, 17:35:26
Pool:
Release-Linux
·
Agent: cadsvaprlx068.intra.caixa.gov.br

5m 59s

Initialize job
·
succeeded
<1s

Pre-job: Download secure file
·
succeeded
<1s

Download Artifacts
·
succeeded
1 warning
1s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
<1s

VEC - Aferição
·
succeeded
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded

<1s

Terraform-BT
·
succeeded
4s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
15s

Exporta as variáveis para o Terraform
·
succeeded
<1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
<1s

Remove caracteres
·
succeeded
<1s

Install Terraform 1.3.5
·
succeeded
<1s

Terraform init
·
succeeded
8s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded
1m 18s

Definir size como executado
·
succeeded
24s

Cadastrar Servidor no Satellite
·
succeeded
9s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
<1s

Recupera Pacote
·
succeeded
<1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
<1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório - OKD4
·
succeeded
<1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
<1s

Valida XML JBOSS
·
succeeded
<1s

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
<1s

Cria Streams Graylog
·
succeeded
2s

Permissionamento LDAP
·
succeeded
21s

Configurando JBoss
·
succeeded
6s

Configurando Stack de Monitoração
·
succeeded
51s

Configurando Logrotate
·
succeeded
10s

Configurando o Apache
·
succeeded
22s

Deploy Secure Files [JBOSS]
·
succeeded
8s

Deploy Config no JBOSS
·
succeeded
38s

Deploy Pacote no JBOSS
·
succeeded
20s

Check Deployments [JBOSS]
·
succeeded
24s

Atualizando versão no PortalIF
·
succeeded
<1s

Resumo da release
·
succeeded
<1s

Finalize Job
·
succeeded
<1s
Row 3

Task added

Task removed

3 pipelines found

Row 3

3 pipelines found

Expanded

Collapsed

Row 2

Showing filters 1 through 2

405 pipelines found

Select a release pipeline to view its releases

23 pipelines found

Select a release pipeline to view its releases

9 pipelines found

Select a release pipeline to view its releases

5 pipelines found

Row 2

Row 3

Row 2




deploys em des execultado
