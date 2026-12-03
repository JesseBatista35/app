1. Pelo log de cada pod: em que contexto cada módulo subiu

bash
for app in portal penhor lg conres mte imp nia seg; do
  echo "== $app"
  oc logs dc/sicow-$app-okd-des 2>/dev/null | grep WFLYUT0021
done

Se aparecer Registered web context: '/', aquele módulo está na raiz. Se aparecer '/sicow-xxx-okd', está no contexto, igual ao NIA. Se o nome do DC for diferente, pegue com oc get dc | grep sicow. Se o log já tiver rotacionado, use o próximo método.

2. Pela URL: teste a raiz e o contexto de cada um

bash
for app in portal penhor lg nia; do
  h=https://sicow-$app-okd-des.apps.nprd.caixa
  echo "$app raiz: $(curl -sk -o /dev/null -w '%{http_code}' $h/)  contexto: $(curl -sk -o /dev/null -w '%{http_code}' $h/sicow-$app-okd/)"
done

Um 200 (ou 302) na raiz quer dizer que o módulo abre direto. Um 404 na raiz com 200 no contexto quer dizer que segue o mesmo padrão do NIA.

3. Pelo repositório ou pelo pod: de onde vem a raiz, se algum módulo abrir nela

No Azure DevOps, em cada repositório SICOW-xxx-okd, procure src/main/webapp/WEB-INF/jboss-web.xml e veja se ele tem <context-root>. Na config, veja o default-web-module direto no pod:

bash
oc rsh <pod>
grep -E 'default-web-module|welcome-content|context-root' /opt/jboss/standalone/configuration/standalone*.xml

Se todos derem 404 na raiz, o NIA já está no padrão, e a resposta é usar a URL com /sicow-nia-okd. Se algum abrir na raiz, o item 3 mostra exatamente o que copiar para o NIA.
