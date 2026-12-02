Prezados,

Alteramos as variáveis abaixo de true para false no domain controller do SIFEC (sbrdeapllx0001), nos server-groups sifec-intranet (DES1) e sifec-intranet2 (DES2):

SICCR_PJ_TESTE_MOCK_RETORNO_SICLI
SICCR_PJ_IS_SICLI_REST_MOCK

Evidência:

[jboss@sbrdeapllx0001 configuration]$ diff domain.xml backup/domain.xml.WO0000082530092.02122026
58029,58030c58029,58030
<                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
<                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
---
>                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
>                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
58336,58337c58336,58337
<                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
<                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
---
>                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
>                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
DES1 (sifec-intranet_node1_lx0009): servidor reiniciado, status STARTED, com os novos valores já valendo.
DES2 (sifec-intranet2_node1_lx0067): alteração gravada na configuração do domain. O servidor não pôde ser reiniciado porque a VM SBRDEAPLLX067 está com as interfaces de rede desconectadas desde 26/11/2026, por ação externa a esta demanda. Os novos valores passam a valer automaticamente no próximo start do servidor, quando a VM voltar à rede.

Demanda atendida conforme solicitado.

Att,
Jessé Batista
