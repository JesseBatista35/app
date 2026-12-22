Remova:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:remove"

E confira:

bash
$CLI --command="/subsystem=logging/logger=org.hibernate.SQL:read-attribute(name=level)"
