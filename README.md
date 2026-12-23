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
SIAVL-backend-tradicional
/
Release-3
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
SIAVL-backend-tradicional

Release-3


OKD4 EC DES

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 23/12/2026, 15:29:04
Pool:
Release-Linux
·
Agent: cadsvaprlx067.intra.caixa.gov.br

3m 11s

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
<1s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
<1s

Recuperando nome do repositório
·
succeeded
1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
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

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
<1s

Cria Streams Graylog
·
succeeded
6s

Recupera VEC
·
succeeded
1s

VEC - Aferição
·
succeeded
1 warning
<1s

Login OpenShift
·
succeeded
<1s

Exportando Variáveis de Ambiente "_ENV."
·
succeeded
<1s

Criando novo Projeto
·
succeeded
1s

Adicionando ISTIO_INJECTION
·
skipped


Criando nova APP
·
succeeded
5s

Atualizando Variáveis de Ambiente
·
succeeded
1s

Criando Rota Customizada
·
succeeded
<1s

Criando Rota Customizada apl4seguro.caixa
·
succeeded
<1s

Aplicando Service Mesh
·
skipped


Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-beyondtrust-check
·
succeeded
<1s

Create BT Secret
·
succeeded
<1s

Create BT Shared Volume
·
succeeded
<1s

Create BT Sidecar
·
succeeded
<1s

Create Secret Check Script
·
succeeded
1s

Create Secret Check
·
succeeded
<1s

Create BT App Mount Volume
·
succeeded
1s

Excluindo Secret ACcaixav4
·
succeeded
<1s

Criando o Secret ACcaixav4
·
succeeded
<1s

Excluindo ConfigMap jboss-config
·
succeeded
<1s

Excluindo ConfigMap java-config
·
succeeded
<1s

Criando o ConfigMap jboss-config
·
succeeded
<1s

Criando o ConfigMap java-config
·
succeeded
<1s

Configurando o ConfigMap jboss-config
·
succeeded
<1s

Configurando o ConfigMap java-config
·
succeeded
<1s

Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
·
succeeded
22s

Concedendo Acesso OKD
·
succeeded
<1s

Verificando IP de Saída
·
succeeded
<1s

Configurando IP de Saída - deployment
·
skipped


Configurando IP de Saída - deploymentconfig
·
succeeded
<1s

Cadastrando no Portal IIF
·
succeeded
<1s

Verificando Status do Deployment
·
succeeded
1m 42s

Logs da Aplicação
·
succeeded
1s

Resumo da Release
·
succeeded
<1s

Coletando dados da imagem
·
succeeded
28s

Atualizando versão no PortalIF
·
succeeded
<1s

Realizando Logout OKD
·
succeeded
<1s

Finalize Job
·
succeeded
<1s
33 pipelines found

Select a release pipeline to view its releases

4 pipelines found

Showing filters 1 through 2

Showing 2 deployments

Showing filters 1 through 2

Showing 3 deployments

Showing filters 1 through 2

New size value 407

New size value 587

New size value 579

New size value 587

New size value 333

New size value 427

New size value 586

3 pipelines found

Row 2

Row 4

Showing filters 1 through 2

Row 2




deu certo eles precisa agora solciitar o aramzenanomt me ajdua a passar




Wiki
Pesquisar:
Voltar
Armazenamento
NAS - Solicitação
NAS - Devolução
Bloco - Solicitação
Mainframe
Backup Open
Armazenamento/NAS - Solicitação/
Disco NAS
Quando devo solicitar um disco NAS?
Existem diversos momentos que você pode usar esse serviço, são eles:

Quando desejar que um novo disco (NFS ou SMB) seja apresentado no seu módulo.
Quando já possuir um disco apresentado ao seu módulo e precise incluir novos servidores (também podem ser partições de MAINFRAME) que não fazem parte do módulo selecionado para que eles também acessem esse disco.
Quando o módulo já possuir um disco apresentado e precise expandir a capacidade de armazenamento desse disco.
OBS: Se o projeto está na nuvem pública Azure, deve-se abrir a solicitação pelo formulário TEIA – Suporte, na opção “Suporte a Recurso”.

Como solicitar?
Acesso no menu: Serviços ➝ Armazenamento ➝ Armazenamento NAS.




Opções de compartilhamento
Existem 3 opções de compartilhamento de disco:

NFS/SMB (com adição de responsáveis por solicitação de armazenamento)
NFS
SMB (com adição de responsáveis por solicitação de armazenamento)

Opções de NAS
Existem 2 opções de compartilhamento de disco:

Sistema
Produtos
No fluxo de cada opção de NAS existe o campo “Unidade Solicitante”, que serve para indicar o código da unidade demandante da respectiva solicitação de armazenamento.

Abaixo explicaremos como solicitar cada tipo.


Nova solicitação de Armazenamento (Sistema)
Na primeira tela selecione “nova solicitação de armazenamento” e, caso necessário, marque a opção de “Adicionar comunicação com Mainframe” para apontar as partições que devem ser envolvidas.




É possível apresentar o disco para hosts que não estão dentro do Módulo selecionado, para isso basta marcar o checkbox de “cadastrar mais IPs” e adicionar as informações do(s) servidor(es).



Após clicar no botão “Próximo”, preencha o ponto de montagem do novo disco e selecione o tipo de compartilhamento. Informe as matrículas dos responsáveis que irão realizar o gerenciamento do compartilhamento.



Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.




Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:








Aumento de armazenamento de um disco (Sistema)
Na primeira tela selecione “Compartilhamento de armazenamento existente” e “Aumento de cota”.

Observação: A volumetria, nesse caso, se refere ao aumento do armazenamento. Ou seja, no caso abaixo, será adicionado mais 50 GB ao que já existe no disco.




Preencha o PATH do compartilhamento que deseja aumentar o volume, você poderá achar em /etc/fstab no servidor em que o disco já está apresentado.
Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.





Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:







Inclusão de IP em um compartilhamento existente (Sistema)
Na primeira tela selecione “Compartilhamento de armazenamento existente” e “Inclusão de IP”. Caso necessário, marque a opção de “Adicionar comunicação com Mainframe” para apontar as partições que devem ser envolvidas.




Caso necessário, adicione hosts. Preencha o PATH do compartilhamento que deseja aumentar o volume, você poderá achar em /etc/fstab no servidor em que o disco já está apresentado.

Após clicar no botão “Próximo”, preencha o ponto de montagem do novo disco e o tipo de compartilhamento. Informe as matrículas dos responsáveis que irão realizar o gerenciamento do compartilhamento.




Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.




Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:








Inclusão de Módulo em um compartilhamento existente (Sistema)
Na primeira tela selecione “Compartilhamento de armazenamento existente” e “Inclusão de Módulo”.

Preencha o PATH do compartilhamento que deseja aumentar o volume, você poderá achar em /etc/fstab no servidor em que o disco já está apresentado.




Após clicar no botão “Próximo”, preencha o ponto de montagem do novo disco e o tipo de compartilhamento. Informe as matrículas dos responsáveis que irão realizar o gerenciamento do compartilhamento.




Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.




Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:







Nova solicitação de Armazenamento (Produtos)
Estando no ambiente ‘sem sistema’, na primeira tela selecione a opção de NAS “Produto”, informe o nome do Produto e o Ambiente. Após isso, selecione a opção “Nova solicitação de armazenamento”. Caso necessário, marque a opção de “Adicionar comunicação com Mainframe” para apontar as partições que devem ser envolvidas. Adicione o(s) host(s) e clique no botão “Próximo”.



Após clicar no botão “Próximo”, preencha o ponto de montagem do novo disco e o tipo de compartilhamento. Informe as matrículas dos responsáveis que irão realizar o gerenciamento do compartilhamento.




Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.




Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:





Aumento de Armazenamento (Produtos)
Na primeira tela selecione “Compartilhamento de armazenamento existente” e “Aumento de cota”.

Observação: A volumetria, nesse caso, se refere ao aumento do armazenamento. Ou seja, no caso abaixo, será adicionado mais 50 GB ao que já existe no disco.

Preencha o PATH do compartilhamento que deseja aumentar o volume, você poderá achar em /etc/fstab no servidor em que o disco já está apresentado.




Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.



Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:





Inclusão de IP (Produtos)
Na primeira tela selecione “Compartilhamento de armazenamento existente” e “Inclusão de IP”. Caso necessário, marque a opção de “Adicionar comunicação com Mainframe” para apontar as partições que devem ser envolvidas. 
Caso necessário, adicione hosts. Preencha o PATH do compartilhamento que deseja aumentar o volume, você poderá achar em /etc/fstab no servidor em que o disco já está apresentado.




Após clicar no botão “Próximo”, preencha o ponto de montagem do novo disco e o tipo de compartilhamento. Informe as matrículas dos responsáveis que irão realizar o gerenciamento do compartilhamento.




Após clicar no botão “Próximo”, confira os dados e caso precise adicione informações no campo “Observações”. Caso esteja tudo certo, clique no botão “Solicitar Disco”.




Após clicar no botão “Solicitar Disco”, serão apresentadas as seguintes mensagens:







Próximos passos
Após a solicitação, acompanhar a REQ gerada, localizada em : Consultas ➝ Minhas requisições.



Ajuda e Suporte
Você encontrou o que procurava?
Ajude-nos a crescer!
Estamos constantemente aprimorando nossa wiki. Submeta uma contribuição aqui.

Clique aqui

Ainda precisa de ajuda?
Contate o suporte
