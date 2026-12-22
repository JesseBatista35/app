bash
$CLI --command="/subsystem=logging/root-logger=ROOT:read-attribute(name=level)"
Querem só reduzir o log: com o ROOT em INFO, não precisa fazer nada. Criar em DEBUG vai aumentar o log.
Querem ver as queries em DES: crie os dois em DEBUG:
bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:add(level=DEBUG)"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:add(level=DEBUG)"

Confira se os dois mostram "result" => "DEBUG":

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:read-attribute(name=level)"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:read-attribute(name=level)"

Pergunte na sala antes de criar:

Fabio, os dois loggers do Hibernate não existem na 2899, então o TRACE não está ativo nela. Foi nessa máquina mesmo que vocês alteraram? Se a ideia era só tirar o excesso de log, já está sem. Se quiserem ver as queries, eu crio os dois em DEBUG.

Se foi na 2953, que você citou na conversa, rode a leitura lá antes de mexer.

Para remover depois:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:remove"
$CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:remove"
