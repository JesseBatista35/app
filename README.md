falta do export. Para confirmar, rode:

bash
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/core-service=management:read-boot-errors"

Esse comando lista exatamente quais serviços falharam e o que falta para cada um.

E um teste rápido para ver se a aplicação responde:

bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/

Se der 200 ou 302, a aplicação está no ar. Aí o FAILED é só o Artemis/HTTPS, que se resolve com o export no standalone.conf e removendo a linha 851 do XML.
