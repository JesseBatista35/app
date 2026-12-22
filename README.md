Fabio Pereira Siqueira
18:03
Yeah.
Jesse Mouta Pereira Batista
18:03
beleza mas já tá
Fabio Pereira Siqueira
18:03
Então você pode deixar o outro, pode deixar o outro, remove esse daí. Se ele está aí, você pode remover daí. E aí, como o nosso objetivo é reduzir um pouco o log aí, você pode deixar o outro acima do debug é o info.
Jesse Mouta Pereira Batista
18:03
Mm-hmm.
Mhm.
Fabio Pereira Siqueira
18:03
Pode the shine, pode the shine you nele.
Jesse Mouta Pereira Batista
18:03
Ah, beleza então.
Fabio Pereira Siqueira
18:03
Até porque, ele at Tracy Jessica, you know what the shine.
Jesse Mouta Pereira Batista
18:04
Sim.
Fabio Pereira Siqueira
18:04
Quando for o cara a gente pede de novo, é?
Jesse Mouta Pereira Batista
18:04
Ele é ele já, ele já está em info já.
Fabio Pereira Siqueira
18:04
Ah, beleza, então, fechado.
Jesse Mouta Pereira Batista
18:04
Beleza, Kesha.
Fabio Pereira Siqueira
18:04
Bruno.
Jesse Mouta Pereira Batista
18:04
Então é isso, beleza, valeu. Precisando pra último aí, tá? Valeu. Tchau.
Fabio Pereira Siqueira
18:04
Valeu, obrigado.
Uh


[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.type.descriptor.sql.BasicBinder:read-attribute(name=level)"
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: O recurso de gerenciamento '[
    (\"subsystem\" => \"logging\"),
    (\"logger\" => \"org.hibernate.type.descriptor.sql.BasicBinder\")
]' não foi encontrado",
    "rolled-back" => true
}
[root@caddeapllx2899 p585600]# ^C
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/root-logger=ROOT:read-attribute(name=level)"
{
    "outcome" => "success",
    "result" => "INFO"
}
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.SQL:add(level=DEBUG)"
{"outcome" => "success"}
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# $CLI --command="/subsystem=logging/logger=org.hibernate.SQL:read-attribute(name=level)"
{
    "outcome" => "success",
    "result" => "DEBUG"
}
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



é isso meso ta certo?

