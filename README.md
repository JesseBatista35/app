1. No CLI do DC
:read-children-names(child-type=host)
/host=sbrdeapllx104_credito:read-children-names(child-type=server-config)
2. No LX104
bash
ps -ef | grep '[j]ava' | cut -c1-250
systemctl status jboss-eap7_hc --no-pager
find /opt/jboss -name 'host*.xml' -not -path '*history*' 2>/dev/null | xargs grep -n -i 'portabilidade'
find / -xdev -path '*sigec-portabilidade*' -name 'server.log' -exec ls -l --time-style=full-iso {} \; 2>/dev/null

O último comando mostra a hora da última escrita no log, ou seja, até quando o batch rodou.

Como ler o resultado
Resultado	Significado e ação
LX104 não aparece no domain	HC parado ou desconectado: colocar auto-start="false" no host.xml antes que alguém o suba
LX104 aparece, sem o server do batch	Removido ou renomeado: ver na lista se há outro nome
Log com escrita recente	Parou há pouco: descobrir quem parou e se vai voltar
Log parado há dias	O consumo de hoje não vem do LX104
3. Se o consumo continua hoje, procure em outro lugar

Peça ao solicitante um lançamento consumido indevidamente, com data e hora, e ao DBA as sessões do banco do SIGEC por máquina de origem. Um candidato a verificar é o sigec-portabilidade2-batch, da release que você atendeu em 22/12: se ele usa o mesmo banco e as mesmas filas, também concorre.

Me mande as saídas do 1 e do 2. Ainda não dá para fechar a demanda como corrigida.
