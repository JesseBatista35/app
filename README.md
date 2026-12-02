Checar

Abra um novo debug no bastion (o pod agora é o -69):

bash
oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des

Dentro do debug:

bash
env | grep -i -E 'SMALLRYE|VAULT'
ls -la /usr/src/app/secrets_files/SIPCS_DES/
ls /deployments/lib/main | grep -i smallrye-config

Em outro terminal, no bastion, porque o oc não existe dentro do pod:

bash
oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml | grep -i -A8 -E 'envFrom|SMALLRYE'
Como ler o resultado
Sem SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS, ou com o valor #{VAULT_LOCATION}# literal: é a Library. Troque a linha por _ENV.SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS = /usr/src/app/secrets_files/SIPCS_DES. Um path não é segredo, então não precisa ficar como _SECRET.
Variável correta, mas sem smallrye-config-source-file-system-*.jar no lib/main: a build não empacotou a dependência, e é preciso gerar nova build e tag.
Jar presente com versão 3.13.x e core smallrye-config-3.3.x: é com o dev. Ele deve tirar a <version>3.13.2</version> do pom para o BOM do Quarkus alinhar a versão, depois gerar nova build e tag.

Me manda a saída que eu te digo qual dos três é.
