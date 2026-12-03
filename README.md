onnection to 10.122.155.62 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.202.45
p585600@10.116.202.45's password:
Last login: Tue Dec  1 15:09:03 2026 from 10.122.150.31
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$
[p585600@caddeapllx2854 ~]$ sudo su
[sudo] senha para p585600:
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# mkdir -p /usr/share/fonts/lucida
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaBrightDemiBold.ttf                                                                                                                                        100%   73KB  23.0MB/s   00:00
LucidaBrightDemiItalic.ttf                                                                                                                                      100%   73KB  36.9MB/s   00:00
LucidaBrightItalic.ttf                                                                                                                                          100%   79KB  45.6MB/s   00:00
LucidaBrightRegular.ttf                                                                                                                                         100%  337KB  93.2MB/s   00:00
LucidaSansDemiBold.ttf                                                                                                                                          100%  310KB  91.9MB/s   00:00
LucidaSansRegular.ttf                                                                                                                                           100%  682KB 114.4MB/s   00:00
LucidaTypewriterBold.ttf                                                                                                                                        100%  229KB  80.9MB/s   00:00
LucidaTypewriterRegular.ttf                                                                                                                                     100%  237KB  77.9MB/s   00:00
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/oblique-fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaSansDemiOblique.ttf                                                                                                                                       100%   89KB  35.5MB/s   00:00
LucidaSansOblique.ttf                                                                                                                                           100%  248KB  70.5MB/s   00:00
LucidaTypewriterBoldOblique.ttf                                                                                                                                 100%   62KB  39.2MB/s   00:00
LucidaTypewriterOblique.ttf                                                                                                                                     100%  134KB  53.2MB/s   00:00
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# chmod 644 /usr/share/fonts/lucida/*.ttf
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# fc-cache -f
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# fc-list | grep -i lucida
/usr/share/fonts/lucida/LucidaSansDemiOblique.ttf: Lucida Sans:style=Demibold Oblique
/usr/share/fonts/lucida/LucidaBrightDemiBold.ttf: Lucida Bright:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterOblique.ttf: Lucida Sans Typewriter:style=Oblique
/usr/share/fonts/lucida/LucidaTypewriterBoldOblique.ttf: Lucida Sans Typewriter:style=Bold Oblique
/usr/share/fonts/lucida/LucidaBrightItalic.ttf: Lucida Bright:style=Italic
/usr/share/fonts/lucida/LucidaSansRegular.ttf: Lucida Sans:style=Regular
/usr/share/fonts/lucida/LucidaSansOblique.ttf: Lucida Sans:style=Oblique
/usr/share/fonts/lucida/LucidaBrightRegular.ttf: Lucida Bright:style=Regular
/usr/share/fonts/lucida/LucidaBrightDemiItalic.ttf: Lucida Bright:style=Demibold Italic
/usr/share/fonts/lucida/LucidaTypewriterBold.ttf: Lucida Sans Typewriter:style=Bold
/usr/share/fonts/lucida/LucidaSansDemiBold.ttf: Lucida Sans:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterRegular.ttf: Lucida Sans Typewriter:style=Regular
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# systemctl restart jboss-eap-standalone
[root@caddeapllx2854 p585600]# fc-list | grep -i lucida
/usr/share/fonts/lucida/LucidaSansDemiOblique.ttf: Lucida Sans:style=Demibold Oblique
/usr/share/fonts/lucida/LucidaBrightDemiBold.ttf: Lucida Bright:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterOblique.ttf: Lucida Sans Typewriter:style=Oblique
/usr/share/fonts/lucida/LucidaTypewriterBoldOblique.ttf: Lucida Sans Typewriter:style=Bold Oblique
/usr/share/fonts/lucida/LucidaBrightItalic.ttf: Lucida Bright:style=Italic
/usr/share/fonts/lucida/LucidaSansRegular.ttf: Lucida Sans:style=Regular
/usr/share/fonts/lucida/LucidaSansOblique.ttf: Lucida Sans:style=Oblique
/usr/share/fonts/lucida/LucidaBrightRegular.ttf: Lucida Bright:style=Regular
/usr/share/fonts/lucida/LucidaBrightDemiItalic.ttf: Lucida Bright:style=Demibold Italic
/usr/share/fonts/lucida/LucidaTypewriterBold.ttf: Lucida Sans Typewriter:style=Bold
/usr/share/fonts/lucida/LucidaSansDemiBold.ttf: Lucida Sans:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterRegular.ttf: Lucida Sans Typewriter:style=Regular
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]#
[root@caddeapllx2854 p585600]# exit
exit
[p585600@caddeapllx2854 ~]$ exit
sair
Connection to 10.116.202.45 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.201.25
p585600@10.116.201.25's password:
Last login: Thu Nov 19 15:21:51 2026 from 10.122.150.31
[p585600@caddeapllx2557 ~]$
[p585600@caddeapllx2557 ~]$
[p585600@caddeapllx2557 ~]$
[p585600@caddeapllx2557 ~]$
[p585600@caddeapllx2557 ~]$ sudo su
[sudo] senha para p585600:
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]# mkdir -p /usr/share/fonts/lucida
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaBrightDemiBold.ttf                                                                                                                                        100%   73KB  30.9MB/s   00:00
LucidaBrightDemiItalic.ttf                                                                                                                                      100%   73KB  38.5MB/s   00:00
LucidaBrightItalic.ttf                                                                                                                                          100%   79KB  46.9MB/s   00:00
LucidaBrightRegular.ttf                                                                                                                                         100%  337KB  94.1MB/s   00:00
LucidaSansDemiBold.ttf                                                                                                                                          100%  310KB  99.6MB/s   00:00
LucidaSansRegular.ttf                                                                                                                                           100%  682KB 121.8MB/s   00:00
LucidaTypewriterBold.ttf                                                                                                                                        100%  229KB  83.1MB/s   00:00
LucidaTypewriterRegular.ttf                                                                                                                                     100%  237KB  89.6MB/s   00:00
[root@caddeapllx2557 p585600]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/oblique-fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaSansDemiOblique.ttf                                                                                                                                       100%   89KB  36.0MB/s   00:00
LucidaSansOblique.ttf                                                                                                                                           100%  248KB  77.6MB/s   00:00
LucidaTypewriterBoldOblique.ttf                                                                                                                                 100%   62KB  47.0MB/s   00:00
LucidaTypewriterOblique.ttf                                                                                                                                     100%  134KB  67.4MB/s   00:00
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]#
[root@caddeapllx2557 p585600]# chmod 644 /usr/share/fonts/lucida/*.ttf
[root@caddeapllx2557 p585600]# fc-cache -f
[root@caddeapllx2557 p585600]# fc-list | grep -i lucida
/usr/share/fonts/lucida/LucidaSansDemiOblique.ttf: Lucida Sans:style=Demibold Oblique
/usr/share/fonts/lucida/LucidaBrightDemiBold.ttf: Lucida Bright:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterOblique.ttf: Lucida Sans Typewriter:style=Oblique
/usr/share/fonts/lucida/LucidaTypewriterBoldOblique.ttf: Lucida Sans Typewriter:style=Bold Oblique
/usr/share/fonts/lucida/LucidaBrightItalic.ttf: Lucida Bright:style=Italic
/usr/share/fonts/lucida/LucidaSansRegular.ttf: Lucida Sans:style=Regular
/usr/share/fonts/lucida/LucidaSansOblique.ttf: Lucida Sans:style=Oblique
/usr/share/fonts/lucida/LucidaBrightRegular.ttf: Lucida Bright:style=Regular
/usr/share/fonts/lucida/LucidaBrightDemiItalic.ttf: Lucida Bright:style=Demibold Italic
/usr/share/fonts/lucida/LucidaTypewriterBold.ttf: Lucida Sans Typewriter:style=Bold
/usr/share/fonts/lucida/LucidaSansDemiBold.ttf: Lucida Sans:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterRegular.ttf: Lucida Sans Typewriter:style=Regular
[root@caddeapllx2557 p585600]# systemctl restart jboss-eap-standalone
[root@caddeapllx2557 p585600]# fc-list | grep -i lucida
/usr/share/fonts/lucida/LucidaSansDemiOblique.ttf: Lucida Sans:style=Demibold Oblique
/usr/share/fonts/lucida/LucidaBrightDemiBold.ttf: Lucida Bright:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterOblique.ttf: Lucida Sans Typewriter:style=Oblique
/usr/share/fonts/lucida/LucidaTypewriterBoldOblique.ttf: Lucida Sans Typewriter:style=Bold Oblique
/usr/share/fonts/lucida/LucidaBrightItalic.ttf: Lucida Bright:style=Italic
/usr/share/fonts/lucida/LucidaSansRegular.ttf: Lucida Sans:style=Regular
/usr/share/fonts/lucida/LucidaSansOblique.ttf: Lucida Sans:style=Oblique
/usr/share/fonts/lucida/LucidaBrightRegular.ttf: Lucida Bright:style=Regular
/usr/share/fonts/lucida/LucidaBrightDemiItalic.ttf: Lucida Bright:style=Demibold Italic
/usr/share/fonts/lucida/LucidaTypewriterBold.ttf: Lucida Sans Typewriter:style=Bold
/usr/share/fonts/lucida/LucidaSansDemiBold.ttf: Lucida Sans:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterRegular.ttf: Lucida Sans Typewriter:style=Regular
[root@caddeapllx2557 p585600]# hostname -i
10.116.201.25
[root@caddeapllx2557 p585600]#












proximo passo. 



Vitor Mendes Guedes
Jesse Mouta Pereira Batista, olá, bom dia !! Eu vou retificar este arquivo b2b.properties com somente com as chaves que são utilizadas e te passar uma nova versão do arquivo com as informações corre…
Jesse Mouta Pereira Batista, olá, boa tarde !!
 
Segue o arquivo do b2b.properties canônico com as variáveis para os quatro ambiente (DES, TQS, HMP e PRD):
 
b2b_canonico.properties
 
Em complemento, segue os arquivos de Properties do B2B com as informações das variáveis de cada ambiente do TQS e PRD que estavam faltando :
 
 
b2b_tqs_canonico.properties
b2b_prd_canonico.properties
 
Com relação ao Properties de produção, segue os arquivos faltantes :
 
config_prd.properties
release_prd.properties
 
Obrigado !!


# Parametros especificos para o consumo do B2B no canal Intranet #
intranet.clote.url.upload =
intranet.clote.url.upload.v2 =
intranet.clote.url.lista =
intranet.clote.url.download =
intranet.clote.url.download.v2 =

# Parametros especificos para o consumo do B2B no canal Internet #
internet.clote.url.upload =
internet.clote.url.upload.v2 =
internet.clote.url.lista =
internet.clote.url.download =
internet.clote.url.download.v2 =

timeout.b2b = 90




# Parametros especificos para o consumo do B2B no canal Intranet #

intranet.clote.url.lista = https://sigsj.b2b.tqs.caixa/GSJ_LOTE_LISTA
intranet.clote.url.download.v2 = https://sigsj.b2b.tqs.caixa/GSJ_LOTE_DOWNLOAD_v2
intranet.clote.url.upload = https://sigsj.b2b.tqs.caixa/GSJ_LOTE_UPLOAD
intranet.clote.url.upload.v2 = https://sigsj.b2b.tqs.caixa/GSJ_LOTE_UPLOAD_v2?LOTE_FILENAME=
intranet.clote.url.download = https://sigsj.b2b.tqs.caixa/GSJ_LOTE_DOWNLOAD


#Parametros de conexão com p B2B para a funcionalidade Carregamento Lote, para o canal Internet

internet.clote.url.upload = https://sigsj.b2b.tqs.caixa.gov.br/GSJ_LOTE_UPLOAD
internet.clote.url.upload.v2 = https://sigsj.b2b.tqs.caixa.gov.br/GSJ_LOTE_UPLOAD_v2?LOTE_FILENAME=
internet.clote.url.lista = https://sigsj.b2b.tqs.caixa.gov.br/GSJ_LOTE_LISTA
internet.clote.url.download = https://sigsj.b2b.tqs.caixa.gov.br/GSJ_LOTE_DOWNLOAD
internet.clote.url.download.v2 = https://sigsj.b2b.tqs.caixa.gov.br/GSJ_LOTE_DOWNLOAD_v2


timeout.b2b = 90





# Parametros especificos para o consumo do B2B no canal Intranet #
intranet.clote.url.upload = https://sigsj.b2b.caixa/GSJ_LOTE_UPLOAD
intranet.clote.url.upload.v2 = https://sigsj.b2b.caixa/GSJ_LOTE_UPLOAD_v2?LOTE_FILENAME=
intranet.clote.url.lista = https://sigsj.b2b.caixa/GSJ_LOTE_LISTA
intranet.clote.url.download = https://sigsj.b2b.caixa/GSJ_LOTE_DOWNLOAD
intranet.clote.url.download.v2 = https://sigsj.b2b.caixa/GSJ_LOTE_DOWNLOAD_v2


#Parametros de conexão com p B2B para a funcionalidade Carregamento Lote, para o canal Internet

internet.clote.url.upload = https://sigsj.b2b.caixa.gov.br/GSJ_LOTE_UPLOAD
internet.clote.url.upload.v2 = https://sigsj.b2b.caixa.gov.br/GSJ_LOTE_UPLOAD_v2?LOTE_FILENAME=
internet.clote.url.lista = https://sigsj.b2b.caixa.gov.br/GSJ_LOTE_LISTA
internet.clote.url.download = https://sigsj.b2b.caixa.gov.br/GSJ_LOTE_DOWNLOAD
internet.clote.url.download.v2 = https://sigsj.b2b.caixa.gov.br/GSJ_LOTE_DOWNLOAD_v2


timeout.b2b = 90


sigsj.release = 1.13.0
#sigsj.convivencia.url = https://sigsj-convivencia-esteiras.apl.caixa/convivencia/v1
sigsj.convivencia.url = https://sigsj-convivencia.caixa/convivencia/v1

simtr.url = https://simtr-api-intranet-prd.apps.apl4.caixa


release_prd.properties



 sigsj.release = 1.13.0

