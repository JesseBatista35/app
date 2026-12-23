O nome das variáveis do MQ devem ser aquela que é referenciado no programa, independente de utilizar mTLS ou não.
Assim que o programa tentar conectar no ip 10.192.225.76 e na porta 1457, será exigido utilizar mTLS nesta conexão.
O certificado deve ser cadastrado pela equipe de RACF via RACDCERT.
O canal pode ser de mesmo nome, mas precisaremos saber os ips que irão acessar o MQ, para cadastra-los, neste SVRCONN. Se for o mesmo nome, precisamos saber o ip de todos clientes (os que conectam pela porta 1457 ou pela 1420). Se mudarmos de nome do SVRCONN, somente os que conectam pela 1457.
Se quiser um nome novo de SVRCONN, só passar por aqui as sugestões, que defino no ambiente de desenvolvimento ( PRD tem que ser via REQ).
 
Jesse Mouta Pereira Batista
Boa tarde, Todos Obrigado pelas respostas. Resumindo como estamos:   Definido • Release: SIACC-api-pix-okd4 (Quarkus, OKD4, DES) • MQ: QSDA, 10.192.225.76, porta 1457 • Cipher sugerida: TLS_RSA_WITH_…
Jesse, a ideia é montar um ambiente separado do que está funcionando em PRD. Uma vez testado e validado, desligamos os parametros e objetos antigos. Em suma, sugiro que a lista de parametros que citei acima e na REQ seja atualizada com o sufixo "2" (MQ_QMGR2, por exemplo). 
Repito, a ideia não é substituir os valores atuais, mas sim criar novos. Podemos seguir assim?
 
