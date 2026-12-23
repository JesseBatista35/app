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


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 10:54:52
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
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 10:27:33
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Corrigir o conflito de bibliotecas identificado pelo erro WFLYEE0047, eliminando a duplicidade do componente Sirotcon e validar a execução da release DevOps para restabelecer o deploy da aplicação, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 10:27:06
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 09:57:48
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
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 09:50:59
Criado por	 C073404
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Anexo do Registro de Solicitação.
ID da Ordem de Trabalho	 WO0000082761039
Criado em	 23/12/2026 09:50:58
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quarta-feira, 23/12/2026 12:08:25
