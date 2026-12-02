1. Remova o pod de debug esquecido. É o -71-bpc8x-debug, de 38 minutos atrás, aberto por alguém em outra sessão:

bash
oc delete pod sipcs-auditoria-produz-des-71-bpc8x-debug-758fb -n sipcs-des

2. Me manda o log da task que falhou. Não dá para dizer a causa sem ele. No Azure DevOps, abra a release, clique na task em vermelho e copie as últimas 40 a 50 linhas, até o ##[error].

3. Se precisar devolver o módulo ao ar agora, o DC antigo pode ser restaurado com segurança, porque não há nada da release nova que gere conflito:

bash
oc apply -f ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml

Esse DC já tem as variáveis certas, então deve subir no mesmo estado de antes de apagar. Mesmo restaurando, ainda preciso do log, para entender por que a esteira não consegue criar o módulo do zero.
