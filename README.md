Os comandos rodaram duas vezes, e a linha do driver ficou duplicada (linhas 252 e 253). Com duas definições iguais, o JBoss falha no boot. Antes de reiniciar, apague a duplicada:

bash
cd /opt/jboss-eap/standalone/configuration
sed -i '253d' standalone-full-ha.xml
grep -n "ojdbc" standalone-full-ha.xml

O grep tem que mostrar só duas linhas: a 233 (<driver>ojdbc6</driver>) e a 252 (<driver name="ojdbc6" ...>).

Depois reinicie com o nome certo do serviço. O <nome-do-serviço> era só um marcador meu:

bash
systemctl restart jboss-eap-standalone
sleep 20
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info"

O que esperar:

O installed-drivers-list mostra o ojdbc6 além do h2.
O deployment-info mostra o sirta-ear.ear como OK. Se continuar FAILED, rode de novo o sed/grep de erros do último boot e me manda.

Uma observação: o backup standalone-full-ha.xml.bkp-1634 foi sobrescrito na segunda execução e já contém a primeira troca do driver. Não tem problema, porque a próxima release vai sobrescrever esse arquivo de qualquer forma.
