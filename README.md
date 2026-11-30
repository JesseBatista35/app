Confirme o nome real com que o driver foi registrado:

bash
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info"

Correção no jboss/standalone-full-ha.xml do repositório, se o nome for ojdbc.jar:

no datasource, trocar <driver>ojdbc6.jar</driver> por <driver>ojdbc.jar</driver> (o nome que o CLI mostrar);
remover o bloco <driver name="ojdbc6.jar" module="com.oracle.ojdbc6">...</driver>.
2. ApplicationRealm: provavelmente o keystore HTTPS

O ApplicationRealm não subiu, e com ele caíram o listener https, o remoting e o http-invoker. O realm usa ${env.SIRTA_HTTPS_KEYSTORE} e outras variáveis de ambiente. A suspeita é que essas variáveis não estejam no standalone.conf. Para ver o erro completo:

bash
sed -n "${L},\$p" $LOG | grep -A8 -E "16:11:38,074|16:11:38,631|16:11:39,027" | head -50
grep -E "SIRTA_HTTPS|SIRTA_ARTEMIS" /opt/jboss-eap/bin/standalone.conf

Isso não impede o EAR de subir via HTTP/AJP, mas precisa ser corrigido.

3. mod_cluster: não bloqueia

WFLYMODCLS0014 acontece porque o proxy-list está vazio (${jboss_modcluster_proxy_list:}). Não afeta o deploy do SIRTA; depois dá para ajustar a propriedade ou remover o subsistema.

O APM com connect timed out continua sendo ruído.

Me manda a saída do CLI e do sed. O driver é o principal: corrigindo ele, o datasource sobe.
