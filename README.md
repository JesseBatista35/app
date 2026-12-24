

oc get pods -n siavl-des | grep atddigital
oc get pod <POD> -n siavl-des -o jsonpath='{.spec.initContainers[*].name}{"\n"}{.spec.containers[*].name}{"\n"}'
oc exec <POD> -n siavl-des -c <CONTAINER_DA_APP> -- ls -lR /usr/src/app/secrets_files/
