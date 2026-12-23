
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# journalctl -u jboss-eap-standalone --since "2026-12-23 12:12:00" --no-pager | grep -E 'WFLYEE0047|WFLYSRV0153|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026|WFLYUT0021'
ls -lat /opt/jboss-eap/standalone/log/ | head -5
total 16
-rw-r--r-- 1 jboss jboss 15669 nov  6 15:29 server.log
drwxrwxr-x 2 jboss jboss   122 nov  6 15:29 .
-rwxrwxr-x 1 jboss jboss     0 set 30  2024 server.log.2024-09-30
-rwxrwxr-x 1 jboss jboss     0 set 30  2024 gc.log.0.current
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# curl -s  -o /dev/null -w 'JBoss:  %{http_code}\n' http://127.0.0.1:8080/<contexto>/
curl -sk -o /dev/null -w 'Apache: %{http_code}\n' https://127.0.0.1/<contexto>/
bash: contexto: Arquivo ou diretório inexistente
bash: contexto: Arquivo ou diretório inexistente
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#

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
SIGSJ-internet
/
SIGSJ-internet-65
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
SIGSJ-internet

SIGSJ-internet-65


EC TQS

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 23/12/2026, 12:18:58
Pool:
Release-Linux
·
Agent: cadsvaprlx212.intra.caixa.gov.br

6m 4s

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
2s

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
7s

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
31s

Cadastrar Servidor no Satellite
·
succeeded
10s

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
5s

Permissionamento LDAP
·
succeeded
23s

Configurando JBoss
·
succeeded
5s

Configurando Stack de Monitoração
·
succeeded
53s

Configurando Logrotate
·
succeeded
10s

Configurando o Apache
·
succeeded
25s

Deploy Secure Files [JBOSS]
·
succeeded
5s

Deploy Config no JBOSS
·
succeeded
49s

Deploy Pacote no JBOSS
·
succeeded
9s

Check Deployments [JBOSS]
·
succeeded
12s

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
Row 2

Showing 22 deployments

Row 2

EC TQSDeploy release

77 pipelines found

Select a release pipeline to view its releases

67 pipelines found

Select a release pipeline to view its releases

6 pipelines found

Row 3

Row 2

EC TQSDeploy release

Showing 26 deployments

Row 2

Row 3

Row 2

Row 2

Showing 26 deployments

Row 2

Row 2





[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# ls -la /opt/jboss-eap/standalone/deployments/
systemctl is-active jboss-eap-standalone httpd-eap
grep ExecStop /etc/systemd/system/httpd-eap.service
sirotcon-ejb.jar não voltou: a remoção é definitiva.
sirotcon-ejb.jar voltou: a esteira o está copiando, e é preciso tirar da origem.
greceful-stop voltou: o erro está no template da esteira e precisa ser corrigido lá.
total 66212
drwxrwxr-x 2 jboss jboss      138 dez 23 12:24 .
drwxrwxr-x 8 jboss jboss       91 set 30  2024 ..
-rw-r--r-- 1 jboss jboss  7497817 nov  6 15:29 ojdbc8.jar
-rw-r--r-- 1 jboss jboss       10 nov  6 15:29 ojdbc8.jar.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rwxrw-rw- 1 jboss jboss 60278989 dez 21 16:30 sigsj_internet-ear.ear
-rw-r--r-- 1 jboss jboss       22 dez 21 16:30 sigsj_internet-ear.ear.deployed
active
active
ExecStop=/opt/httpd/sbin/apachectl -k greceful-stop
bash: sirotcon-ejb.jar: comando não encontrado
bash: sirotcon-ejb.jar: comando não encontrado
bash: greceful-stop: comando não encontrado
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
