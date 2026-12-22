Como você já está de root, cole:

bash
CLI="/opt/jboss-eap/bin/jboss-cli.sh --connect"

$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:write-attribute(name=level,value=DEBUG)"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:write-attribute(name=level,value=DEBUG)"

Cada um deve responder "outcome" => "success". Confira:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:read-attribute(name=level)"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:read-attribute(name=level)"

Os dois precisam mostrar "result" => "DEBUG". Vale na hora, sem restart.

Se der WFLYCTL0216 (not found), o logger não existe nessa VM. Crie só o que faltar:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:add(level=DEBUG)"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:add(level=DEBUG)"

O que muda na prática

BasicBinder sai de TRACE para DEBUG: o log deixa de gravar os valores dos parâmetros de cada SQL, o que já reduz o volume.
org.hibernate.SQL já estava em DEBUG e continua gravando todas as queries.

Se o log ainda ficar grande, o próximo passo é voltar o org.hibernate.SQL para INFO:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:write-attribute(name=level,value=INFO)"
