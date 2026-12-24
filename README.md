NS=siavl-des
DC=siavl-atddigital-backend-des
POD=siavl-atddigital-backend-des-182-gh57b

echo "=== 1. arquivos do cofre"
oc debug dc/$DC -n $NS -c $DC -- ls -lR /usr/src/app/secrets_files/

echo "=== 2. variavel do Spring"
oc set env dc/$DC -n $NS --list | grep SPRING_CONFIG_IMPORT

echo "=== 3. onde cada container monta os volumes"
oc get dc $DC -n $NS -o jsonpath='{range .spec.template.spec.initContainers[*]}{.name}{" -> "}{.volumeMounts[*].mountPath}{"\n"}{end}{range .spec.template.spec.containers[*]}{.name}{" -> "}{.volumeMounts[*].mountPath}{"\n"}{end}'

echo "=== 4. log do init do cofre"
oc logs $POD -n $NS -c secrets-agent-sidecar --tail=40

echo "=== 5. erro atual da aplicacao"
oc logs $POD -n $NS -c $DC | grep -iE 'config data|does not exist|cannot be found|Could not resolve|ORA-' | sort -u
