
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# CLI="/opt/jboss-eap/bin/jboss-cli.sh --connect"
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.SQL:write-attribute(name=level,value=DEBUG)"
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: O recurso de gerenciamento '[
    (\"subsystem\" => \"logging\"),
    (\"logger\" => \"org.hibernate.SQL\")
]' não foi encontrado",
    "rolled-back" => true
}
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:write-attribute(name=level,value=DEBUG)"
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: O recurso de gerenciamento '[
    (\"subsystem\" => \"logging\"),
    (\"logger\" => \"org.hibernate.type.descriptor.sql.BasicBinder\")
]' não foi encontrado",
    "rolled-back" => true
}
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.SQL:read-attribute(name=level)"
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: O recurso de gerenciamento '[
    (\"subsystem\" => \"logging\"),
    (\"logger\" => \"org.hibernate.SQL\")
]' não foi encontrado",
    "rolled-back" => true
}
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:read-attribute(name=level)"
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: O recurso de gerenciamento '[
    (\"subsystem\" => \"logging\"),
    (\"logger\" => \"org.hibernate.type.descriptor.sql.BasicBinder\")
]' não foi encontrado",
    "rolled-back" => true
}
[root@caddeapllx2899 p585600]#
