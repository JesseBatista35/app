REQ000145501673
CESOB,
1. Adicionado as 3 linhas abaixo na configuração no servidor srjdeaprlx0010 no arquivo /opt/open/apache/2.4.46/https-sicrf.des.inter.corerj.caixa8616/conf/vhost.conf.
        SSLVerifyClient require
        SSLVerifyDepth 10
        SSLOptions +ExportCertData +StdEnvVars
2. Segue evidências abaixo:
[root@srjdeaprlx0010 conf]# diff vhost.conf backup/vhost.conf.20260824.WO0000081467743
59,61d58
<         SSLVerifyClient require
<         SSLVerifyDepth 10
<         SSLOptions +ExportCertData +StdEnvVars
[root@srjdeaprlx0010 conf]#
Roger Costa Machado
Analista de Suporte Multiplataforma DES/TQS CTIS
 
 
 
Patricia Vourakis Barbosa Braga adicionou Marcos Aurelio da Silva Cavaco ao chat.
Patricia Vourakis Barbosa Braga adicionou Marcos Aurelio da Silva Cavaco ao chat.
Link https://devops.caixa/projetos/Caixa/_r... por Rodrigo da Silva Quinhones
Rodrigo da Silva Quinhones
11:55
https://devops.caixa/projetos/Caixa/_release?_a=releases&view=mine&definitionId=397
imagem por Marcio Giglio
Marcio Giglio
11:55
Início da citação, Marcio Giglio, 24/12/202... por Marcio Giglio
Marcio Giglio
11:58
Marcio Giglio
24/12/2026 11:39
https://www.gerirdemandas.conectividade.caixa.gov.br
Andrea Lucia Fontes Lisboa Paiva boa tarde
Conseguiu verificar?
link cns Link https://des.inter.corerj.cai... por Rodrigo da Silva Quinhones
Rodrigo da Silva Quinhones
11:59
link cns https://des.inter.corerj.caixa:8618/sicns/
 
No SICRF CNS quando se clica no botão azul Regularidade de FGTS é solicitado o certificado
 
No Parcelamento CNS - Solicitar Parcelamento - não é pedido o certificado 
Início da citação, Marcio Giglio, 24/12/202... por Andrea Lucia Fontes Lisboa Paiva
Andrea Lucia Fontes Lisboa Paiva
12:00
Marcio Giglio
24/12/2026 11:58
Andrea Lucia Fontes Lisboa Paiva boa tarde Conseguiu verificar?
a informação do Coordenador é que não retiramos do ar
tem menu de contexto



<img width="800" height="319" alt="image" src="https://github.com/user-attachments/assets/9da18851-00eb-4581-ac8b-8534b1fba250" />


<img width="1486" height="813" alt="image" src="https://github.com/user-attachments/assets/2c2cd816-d01c-4ec8-adf6-bee23b620f3a" />

<img width="2440" height="1238" alt="image" src="https://github.com/user-attachments/assets/55aeba07-7705-46fb-b7ec-ee8baf356471" />





ele disse que o sipar nao ta funcionadno

<img width="2440" height="1238" alt="image" src="https://github.com/user-attachments/assets/0e4b04ae-1d4b-45c1-b432-b841910829cf" />




