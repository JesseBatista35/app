Vitor, valeu pelos arquivos! O b2b canônico ficou limpo, consigo tokenizar com 2 bases (uma intranet, uma internet). Antes de aplicar, 2 confirmações:

DES no formato canônico: o canônico unifica todas as internet.clote.* na base de internet. No arquivo antigo de DES, o internet.clote.upload (e upload.v2 / download.v2) usava a base de intranet (http://10.116.89.232:5033). Me confirma as bases de DES nesse formato novo:
intranet.clote.* → ainda é http://10.116.89.232:5033?
internet.clote.* → https://sigsj.b2b.des.caixa.gov.br?
PRD – sigsj.ambiente: o config_prd.properties veio sem a linha sigsj.ambiente. Em HMP você falou que deveria ter (HMP). Em PRD é pra ter sigsj.ambiente = PRD também, ou não?

Com esses dois confirmados eu fecho os arquivos tokenizados e as Librarys dos 4 ambientes. Obrigado!

Mensagem pro Marcio e Gisele (status + o que falta)

Pessoal, status do SIGSJ (DES):

✅ Já feito (infra):

Geração de PDF — a fonte Lucida Sans (que o legado tinha via Oracle JDK e o OpenJDK não traz) foi instalada nos 3 módulos (intranet, internet e boleto). PDF validado no intranet pela Gisele.
Login do internet (pos=103) — o JBoss do internet estava sem o -Dfile.encoding=ISO-8859-1; ajustamos e reiniciamos. Encoding padronizado nos 3.

🔧 O que falta (lado dev):

Acento no menu — converter os 19 arquivos .xhtml de UTF-8 para ISO-8859-1 no repo (análise do Jeferson). É o que embaralha os rótulos.
Libs SIROT no EAP 7.4 (internet) — Marcio, replicar no internet o que a Gisele fez no intranet (empacotar o EJB no EAR + libs CEFLOG/CEFLIB na versão do EAP 7). Não rodar release do internet até commitar, pra não perder o patch manual.
Testar:
Gisele: PDF no intranet (já validou ✅) e demais telas.
Marcio: login do internet (convênio "8ª REGIÃO - PARÁ E AMAPÁ") — deve passar sem pos=103; e PDF no internet/boleto.
Médio prazo: empacotar um font-extension do Jasper no WAR, pra o PDF não depender da fonte do SO.

Qualquer coisa me chamem.
