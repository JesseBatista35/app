Skip to main content
Azure DevOps
projetos
/
Infraestrutura
/
Repos
/
Files
/

esteira-vm-build-image-packer
Search


Infraestrutura

Overview

Boards

Repos
Files
Commits
Pushes
Branches
Tags
Pull requests

Pipelines

Test Plans

Artifacts
Project settings
esteira-vm-build-image-packer

ansible
winnt
anaconda-ks.cfg
ks.cfg
README.md
rhel7_build.json
rhel8_build.json
rhel9_build.json

master

/
README.md
README.md

Edit

Contents
Preview
History
Compare
Blame
Definição das imagens
Novos Templates com nomes e openjdk-8/11/17
ID	RHEL	JBOSS	JAVA	APACHE	STATUS
ads-agent-container-build	OKD	XXXXXXXX	XXXXXXXX	XXXXXXXX	
ads-agent-container-qa	OKD	XXXXXXXX	XXXXXXXX	XXXXXXXX	
ads-agent-container-release	OKD	XXXXXXXX	XXXXXXXX	XXXXXXXX	
adsagent2181-rhel79-v022	RHEL-7.9	XXXXXXXX	XXXXXXXX	XXXXXXXX	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
eap70-jdk8-apache24-rhel79-v008	RHEL-7.9	7.0.9	jdk-1.8.331	2.4.23-SP3	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
eap71-jdk8-apache24-rhel79-v019	RHEL-7.9	7.1.6	jdk-1.8.331	2.4.29-SP3	
eap71-openjdk8-apache24-rhel79-v010	RHEL-7.9	7.1.6	openjdk-1.8.262	2.4.29-SP3	
eap71-openjdk11-apache24-rhel79-v018	RHEL-7.9	7.1.6	openjdk-11.0.23	2.4.29-SP3	/logs 5G -Zabbix 5
eap71-openjdk8-apache24-rhel93-v003	RHEL-9.3	7.1.6	openjdk-1.8.422	2.4.57-SP6	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
eap73-openjdk8-apache24-rhel79-v004	RHEL-7.9	7.3.10	openjdk-1.8.412	2.4.37-SP11	
eap73-openjdk11-apache24-rhel79-v011	RHEL-7.9	7.3.10	openjdk-11.0.23	2.4.37-SP11	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
eap74-openjdk8-apache24-rhel79-v025	RHEL-7.9	7.4.18	openjdk-1.8.412	2.4.37-SP11	
eap74-openjdk11-apache24-rhel79-v043	RHEL-7.9	7.4.18	openjdk-11.0.23	2.4.37-SP11	
eap74-openjdk8-apache24-rhel93-v015	RHEL-9.3	7.4.18	openjdk-1.8.422	2.4.57-SP6	
eap74-openjdk17-apache24-rhel93-v013	RHEL-9.3	7.4.18	openjdk-17.0.12	2.4.57-SP6	
eap74-openjdk8-apache24-rhel99-v006	RHEL-9.9	7.4.23	openjdk-1.8.492	2.4.62-SP7	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
eap80-openjdk17-apache24-rhel93-v006	RHEL-9.3	8.0.4	openjdk-17.0.12	2.4.57-SP6	
eap80-openjdk21-apache24-rhel93-v004	RHEL-9.3	8.0.4	openjdk-21.0.x	2.4.57-SP6	
eap80-controlm21-300-openjdk21-apache24-rhel93-v005	RHEL-9.3	8.0.4	openjdk-21.0.x	2.4.57-SP6	ControlM v9-21.300_AG-DATA
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
controlm-openjdk11-rhel79-v019	RHEL-7.9	XXXXXXXX	openjdk-11.0.8	XXXXXXXX	ControlM v9-19.200
controlm-v9-19-200-openjdk8-rhel79-v007	RHEL-7.9	XXXXXXXX	openjdk-1.8.262	XXXXXXXX	ControlM v9-19.200
controlm-plugins-v9-19-200-openjdk11-rhel79-v006	RHEL-7.9	XXXXXXXX	openjdk-11.0.8	XXXXXXXX	ControlM v9-19.200_pluguin
controlm9p-openjdk17-rhel93-v040	RHEL-9.3	XXXXXXXX	openjdk-17.0.10	XXXXXXXX	ControlM v9-19.200_pluguin
controlm9p-dotnet8-openjdk17-rhel93-v011	RHEL-9.3	XXXXXXXX	openjdk-17.0.12	XXXXXXXX	ControlM v9-19.200_pluguin
controlm-21.200-AP-openjdk17-rhel93-v017	RHEL-9.3	XXXXXXXX	openjdk-17.0.14	XXXXXXXX	ControlM v9-21.200_AP
controlm-21.200-AG-openjdk17-rhel93-v004	RHEL-9.3	XXXXXXXX	openjdk-17.0.14	XXXXXXXX	ControlM v9-21.200_AG
controlm-21.200-AG-DATA-openjdk17-rhel93-v004	RHEL-9.3	XXXXXXXX	openjdk-17.0.14	XXXXXXXX	ControlM v9-21.200_AG-DATA
controlm-21.200-AG-DATA-oracli-openjdk17-rhel93-v057	RHEL-9.3	XXXXXXXX	openjdk-17.0.14	XXXXXXXX	ControlM v9-21.200_AG-DATA-OraCli
controlm-21.300-AG-openjdk21-rhel93-v023	RHEL-9.3	XXXXXXXX	openjdk-21.0.11	XXXXXXXX	ControlM v9-21.300_AG
controlm-21.300-AG-DATA-openjdk21-rhel93-v003	RHEL-9.3	XXXXXXXX	openjdk-21.0.11	XXXXXXXX	ControlM v9-21.300_AG-DATA
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
openjdk8-rhel79-v002	RHEL-7.9	XXXXXXXX	openjdk-1.8.262	XXXXXXXX	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
openjdk11-apache24-rhel79-v013	RHEL-7.9	XXXXXXXX	openjdk-11.0.8	2.4.37-SP6	RHSSO 7.6.2
openjdk11-rhel79-v005	RHEL-7.9	XXXXXXXX	openjdk-11.0.8	XXXXXXXX	
openjdk11-rhel93-v005	RHEL-9.3	XXXXXXXX	openjdk-1.8.262	XXXXXXXX	
-------------------------------------------------------------	-------------	----------	--------------------	-------------	-------------------------------------
rhel93-v015	XXXXXXXX	XXXXXXXX	xxxxxxxxxxxxxxx	xxxxxxxx	Template gerado para SITDF



<img width="1517" height="629" alt="image" src="https://github.com/user-attachments/assets/b0022132-8df9-4710-b5bd-84e64494ce00" />
