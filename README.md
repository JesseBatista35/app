1. No DC, liste o endereço de cada módulo do SIFEC 3 (só leitura)

bash
D=/opt/jboss/jboss-eap/dc; X=$D/configuration/domain.xml
for n in $(awk '/<server-group /{g=/"sifec-intranet3"/} g&&/<deployment /' $X | sed -nr 's/.*<deployment name="([^"]+3)".*/\1/p'); do
  s=$(awk -v n="$n" 'index($0,"<deployment name=\"" n "\""){f=1} f&&/sha1=/{print;exit}' $X | sed -r 's/.*sha1="([0-9a-f]+)".*/\1/')
  f=$D/data/content/${s:0:2}/${s:2}/content
  c=$( { unzip -p $f META-INF/application.xml; unzip -p $f WEB-INF/jboss-web.xml; } 2>/dev/null | tr -d '\r\n' | grep -oE '<context-root>[^<]+' | sed 's/.*>//;s/ //g;s#^/##' | xargs)
  echo "$n: $c"
done

2. No cadsvitrlx100, compare com o SIFEC 2, 4 e 5

Troque a lista pelos nomes que saíram no passo 1:

bash
CTX="fec-web OUTRO1 OUTRO2"
for c in $CTX; do
  printf "%-35s" "$c"
  for i in 3 2 4 5; do printf " sifec$i=%s" "$(curl -sk -m 10 -o /dev/null -w '%{http_code}' https://sifec$i.des.caixa/$c/)"; done; echo
done

Se vier tudo 000, teste os endereços no navegador.

O módulo que der 404 só no SIFEC 3 é o suspeito. Meu palpite continua sendo o SIFEC-INTEGRACAO3 (componente-srcc-web), que só
