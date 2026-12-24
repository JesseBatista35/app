Microsoft Windows [versão 10.0.26200.9911]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Users\p585600>nslookup tqs.inter.corerj.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    srjtqaprlx014.corerj.caixa
Address:  10.116.20.75
Aliases:  tqs.inter.corerj.caixa


C:\Users\p585600>curl -vkI https://tqs.inter.corerj.caixa/ 2>&1 | egrep -i 'connected|SSL connection|subject|issuer|server:|via:|set-cookie'
'egrep' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.

C:\Users\p585600>curl -vkI https://tqs.inter.corerj.caixa/ 2>&1 | egrep -i 'connected|SSL connection|subject|issuer|server:|via:|set-cookie'
'egrep' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.
