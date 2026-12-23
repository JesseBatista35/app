Isso, então é o pod do SIAVL-backend em DES. Só não confunda com o gestaomodelonota-backend, que também é do SIAVL.

1. Ache o pod

bash
oc project siavl-des
oc get pods | grep -i backend | grep -viE 'gestaomodelonota|tradicional|build|deploy'

Se der erro no projeto, confira o namespace com oc get projects | grep -i siavl.

2. Pegue o valor

bash
oc exec <pod> -- printenv INTRANET_CLIENT_SECRET

Ou, no console do OKD: projeto siavl-des > Pods > pod do backend > Terminal:

bash
printenv INTRANET_CLIENT_SECRET

3. Se vier vazio

A variável pode ter outro nome ou estar só na configuração do JBoss. Este comando lista apenas os nomes, sem valores:

bash
oc exec <pod> -- env | cut -d= -f1 | grep -iE 'intranet|client|secret|sso' | sort

Se também não aparecer nada, veja se ela está na release: Releases > SIAVL-backend > Variables, no escopo DES ou no grupo de variáveis de DES. Se estiver lá com cadeado, o valor não aparece na tela, e o caminho é mesmo pelo pod.

Passe o valor ao Luiz só no privado, ou grave direto na Library da tradicional. Pode me mandar os nomes das outras que ele pediu, e eu junto tudo em um comando só.

Como o Claude está se saindo nesta sessão?
