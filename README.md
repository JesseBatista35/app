
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for app in portal penhor lg conres mte imp nia seg; do
>   echo "== $app"
>   oc logs dc/sicow-$app-okd-des 2>/dev/null | grep WFLYUT0021
> done
== portal
== penhor
== lg
== conres
== mte
== imp
== nia
== seg
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ for app in portal penhor lg nia; do
>   h=https://sicow-$app-okd-des.apps.nprd.caixa
>   echo "$app raiz: $(curl -sk -o /dev/null -w '%{http_code}' $h/)  contexto: $(curl -sk -o /dev/null -w '%{http_code}' $h/sicow-$app-okd/)"
> done
portal raiz: 404  contexto: 200
penhor raiz: 404  contexto: 404
lg raiz: 404  contexto: 404
nia raiz: 404  contexto: 200
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -E 'default-web-module|welcome-content|context-root' /opt/jboss/standalone/configuration/standalone*.xml
grep: /opt/jboss/standalone/configuration/standalone*.xml: Arquivo ou diretório não encontrado
-sh-4.2$
