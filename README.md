<img width="1556" height="595" alt="image" src="https://github.com/user-attachments/assets/7f5139b7-ad11-4466-a3b9-6bd6b159a051" />



[root@sbrdeapllx0001 bin]# D=/opt/jboss/jboss-eap/dc; X=$D/configuration/domain.xml
[root@sbrdeapllx0001 bin]# for n in $(awk '/<server-group /{g=/"sifec-intranet3"/} g&&/<deployment /' $X | sed -nr 's/.*<deployment name="([^"]+3)".*/\1/p'); do
>   s=$(awk -v n="$n" 'index($0,"<deployment name=\"" n "\""){f=1} f&&/sha1=/{print;exit}' $X | sed -r 's/.*sha1="([0-9a-f]+)".*/\1/')
>   f=$D/data/content/${s:0:2}/${s:2}/content
>   c=$( { unzip -p $f META-INF/application.xml; unzip -p $f WEB-INF/jboss-web.xml; } 2>/dev/null | tr -d '\r\n' | grep -oE '<context-root>[^<]+' | sed 's/.*>//;s/ //g;s#^/##' | xargs)
>   echo "$n: $c"
> done
SICCR-DOCUMENTOS3: manterdocumento-web
SIFEC-GARANTIAS3: garantias-web
SIFEC-INTEGRACAO3: componente-srcc-web
SICCR-HUB-FRONTEND3: hub-web
SICCR-HUB-BACKEND3: hub-api
SIFEC-BAN3: siban-api
SIFEC-ORIGINACAO3: ori-web
SIFEC-CCR3: ccr-web ccr-api
SIFEC-RURAL3: emp-web/rural
SIFEC-EMP3: emp-web emp-api
SICCR-PARAMETROS3: ccr-parametros-web ccr-parametros-api
SICCR-PJ3: workflow-credito-pj-web
SIFEC3: fec-api fec-web
SICDT-FEC3: sifec-cdt-web sicdt-orig-api-rest
[root@sbrdeapllx0001 bin]#




[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ CTX="fec-web OUTRO1 OUTRO2"
for c in $CTX; do
  printf "%-35s" "$c"
  for i in 3 2 4 5; do printf " sifec$i=%s" "$(curl -sk -m 10 -o /dev/null -w '%{http_code}' https://sifec$i.des.caixa/$c/)"; done; echo
done
fec-web
 sifec3=000 sifec2=000
