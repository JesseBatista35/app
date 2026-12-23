1. Por favor, solicitamos deletar os dois arquivos abaixo do servidor jboss eap 7.4 conforme caminho a seguir:

Servidor em TQS:

hostname: caddeapllx2865
ip: 10.116.202.55

caminho: /opt/jboss-eap/standalone/deployments/

Arquivos a serem deletados:

sirotcon-ejb.jar
sirotcon-ejb.jar.deployed

2. O motivo da deleção é corrigir um erro na release do devops que está impedindo a realização do deploy devido a presença destes dos arquivos nesta pasta deployments. Como a aplicação já possui o sirot nas sua própria biblioteca está dando conflito com estes arquivos no momento que se tenta realizar a release:

Erro: WFLYEE0047: Conflito de incompatibilidade de vínculo na java:global/SERVER, nas linhas 268, 760, 1272 (e repetido em 971 e 1483). Ele derruba o serviço ...sigsj_internet-ear.ear"."br.gov.caixa.farm-sirotcon-ejb-2.3.0.2-farm.jar".INSTALL (WFLYSRV0153). O servidor sobe "com erros" (WFLYSRV0026, linhas 1003 e 1515).
 
Causa: o servidor (/opt/jboss-eap, EAP 7.4.18) tem sirotcon-ejb.jar e ojdbc8.jar avulsos em standalone/deployments, além do EAR (linhas 177–180, 671–673 e 1182–1185).

5. Estamos à disposição para mais esclarecimentos.

Att.
CESOA223


