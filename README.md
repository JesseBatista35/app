O pod que aparece ainda é o -2, da revisão antiga, com as probes erradas, por isso continua reiniciando. O oc set probe atualizou o DC, mas não apareceu um -3. Esse DC provavelmente não tem trigger de ConfigChange, que é comum quando é a release que controla o deploy. Então o rollout precisa ser disparado manualmente:

bash
oc rollout latest dc/sipcs-auditoria-produz-des -n sipcs-des
oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -w

Tem que surgir o sipcs-auditoria-produz-des-3-xxxxx, e o -2 deve sumir.

Se quiser deixar igual ao DC antigo, ajuste também o delay inicial de 180 segundos. Não é obrigatório, porque a app sobe em uns 7 segundos:

bash
oc set probe dc/sipcs-auditoria-produz-des -n sipcs-des --liveness --readiness --initial-delay-seconds=180

Se fizer isso, rode esse comando antes do rollout latest, para sair tudo em uma revisão só.
