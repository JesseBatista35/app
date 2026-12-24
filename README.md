Se reclamar de deploy em andamento:

bash
oc rollout cancel dc/siico-infocorp-privadas-unidades-des

2. Conferir

bash
D=siico-infocorp-privadas-unidades-des
oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_ID}' | md5sum
oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_SECRET}' | md5sum
oc get pods -l name=$D
oc rollout history dc/$D
Item	Esperado
Client ID	cd746432931afa7ddac77f6ae2e7ab22
Client secret	27deec120a88f14b446acc23b26fe094
Pod	Novo, 1/1 Running
Revisão	Complete
Só o secret diferente: o BT_CLIENT_SECRET da Library está desatualizado, e aí sim é preciso corrigir o grupo.
Os dois iguais aos antigos: a release não regravou o Secret. Me mande o log da task que cria o bt-client-secret.

3. Testar a API

Com o pod novo no ar, peça ao solicitante para repetir a chamada da unidade 5554. Esse teste ainda é necessário, porque não está provado que o 500 vinha daí.

O EC TQS aparece com erro nas três releases, e o grupo dele só tem a variável INIT, ou seja, nunca foi configurado. Isso é outra demanda e não impede esta.

Como o Claude está se saindo nesta sessão?
