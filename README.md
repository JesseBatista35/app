Por que deu NotFound

O pod -66-4g4v8 já não existe. A esteira ou o próprio crash criou outro. Faça o debug pelo DC, não pelo nome do pod:

bash
oc project sipcs-des
oc get pods -l name=sipcs-auditoria-produz-des
oc get dc sipcs-auditoria-produz-des -o yaml | grep -B2 -A6 -E 'initContainers|volumeMounts|mountPath'

O último comando mostra onde o volume dos secrets aparece no container da app. O caminho /usr/src/app/secrets_files é o do init do BeyondTrust. Na app costuma ser outro.

Abrir o debug
bash
oc debug dc/sipcs-auditoria-produz-des -c sipcs-auditoria-produz-des

Espere o prompt mudar para algo como sh-4.4$. Os comandos abaixo só valem depois disso:

bash
find / -path /proc -prune -o \( -name 'SIPCS_KEYSTORE*' -o -name '*.p12' -o -name '*.pfx' \) -print 2>/dev/null
env | grep -i -E 'KEYSTORE|MQ|SSL' | cut -d= -f1

Se o find não achar o arquivo do cofre, é provável que o oc debug não tenha executado o init do BeyondTrust. Nesse caso, me manda a saída do grep no YAML do DC. Com ela eu monto o caminho certo, ou a gente testa o .p12 direto no bastion com a senha copiada do cofre.

Com o caminho do secret e o do .p12 em mãos, repita o wc -c, o tail | od -c e o keytool que passei antes.
