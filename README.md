
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.SQL:remove"
{"outcome" => "success"}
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
