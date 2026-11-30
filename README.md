Para o SIRTA, é só trocar o IP e o caminho:

bash
scp p585600@10.116.202.84:/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log .

Se der "Permission denied" (o log é do usuário jboss), copie antes para o /tmp no servidor, como root:

bash
cp /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log /tmp/sirta-server.log
chmod 644 /tmp/sirta-server.log
