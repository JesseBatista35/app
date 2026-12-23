2026-12-23T14:57:27.3403508Z ##[section]Starting: Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
2026-12-23T14:57:27.3407475Z ==============================================================================
2026-12-23T14:57:27.3407556Z Task         : Bash
2026-12-23T14:57:27.3407603Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T14:57:27.3407686Z Version      : 3.227.0
2026-12-23T14:57:27.3407732Z Author       : Microsoft Corporation
2026-12-23T14:57:27.3407785Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T14:57:27.3407872Z ==============================================================================
2026-12-23T14:57:28.2578937Z Generating script.
2026-12-23T14:57:28.2594262Z ========================== Starting Command Output ===========================
2026-12-23T14:57:28.2603613Z [command]/bin/bash /opt/ads-agent/_work/_temp/628cb59e-736f-4178-b913-4e0b7a46baac.sh
2026-12-23T14:57:28.2762683Z + echo openshift_nprd_loterias
2026-12-23T14:57:28.2764698Z + egrep -q '^(okd4|ocp|openshift|apl4)'
2026-12-23T14:57:28.2832509Z ++ check_status_code https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/build-images-ads/sispl-consulta-transacao/manifests/2.0.0.4
2026-12-23T14:57:28.2835828Z ++ local url=https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/build-images-ads/sispl-consulta-transacao/manifests/2.0.0.4
2026-12-23T14:57:28.2837740Z ++ curl --location --request GET https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/build-images-ads/sispl-consulta-transacao/manifests/2.0.0.4 --header 'Authorization: Bearer ***' --header 'Content-Type: text/plain' -s -k -o /dev/null -w '%{http_code}'
2026-12-23T14:57:28.4679525Z + status_code=200
2026-12-23T14:57:28.4679962Z + [[ 200 -ne 200 ]]
2026-12-23T14:57:28.4680084Z + [[ tqs == \p\r\d ]]
2026-12-23T14:57:28.4680256Z + build=sispl-consulta-transacao
2026-12-23T14:57:28.4680441Z + app=sispl-consulta-transacao-tqs
2026-12-23T14:57:28.4680569Z + [[ tqs == \p\r\d ]]
2026-12-23T14:57:28.4680961Z + oc set image deployment/sispl-consulta-transacao-tqs sispl-consulta-transacao-tqs=default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sispl-consulta-transacao:2.0.0.4 -n sispl-tqs
2026-12-23T14:57:28.6881454Z + echo openshift/quarkus-caixa-release
2026-12-23T14:57:28.6881795Z + egrep -q openshift/angular-caixa-release
2026-12-23T14:57:28.6951509Z + echo openshift/quarkus-caixa-release
2026-12-23T14:57:28.6951993Z + egrep -q openshift/php-caixa-release
2026-12-23T14:57:28.7011363Z + echo 'Template não é angular nem php e não precisa deste replace'
2026-12-23T14:57:28.7015577Z + oc patch --type merge deployment/sispl-consulta-transacao-tqs -p '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"registry-secret"}]}}}}' -n sispl-tqs
2026-12-23T14:57:28.7017630Z Template não é angular nem php e não precisa deste replace
2026-12-23T14:57:28.9300860Z deployment.apps/sispl-consulta-transacao-tqs not patched
2026-12-23T14:57:28.9342251Z + oc get secret registry-secret -n sispl-tqs
2026-12-23T14:57:29.1489187Z NAME              TYPE                             DATA      AGE
2026-12-23T14:57:29.1489697Z registry-secret   kubernetes.io/dockerconfigjson   1         172d
2026-12-23T14:57:29.1533598Z + oc project sispl-tqs
2026-12-23T14:57:29.5278784Z Now using project "sispl-tqs" on server "https://api.nctvmrh001.nuvem.caixa:6443".
2026-12-23T14:57:29.5378730Z + oc apply -f -
2026-12-23T14:57:29.5380739Z + oc create secret docker-registry registry-secret --docker-server=default-route-openshift-image-registry.apps.produtos4.caixa --docker-username=svc-ads-produtos --docker-password=*** --docker-email=svc-ads-produtos@corp.caixa.gov.br --dry-run=client -o yaml
2026-12-23T14:57:29.6539748Z Error: invalid argument "client" for "--dry-run" flag: strconv.ParseBool: parsing "client": invalid syntax
2026-12-23T14:57:29.6582712Z 
2026-12-23T14:57:29.6583022Z 
2026-12-23T14:57:29.6583272Z Usage:
2026-12-23T14:57:29.6583766Z   oc create secret docker-registry NAME --docker-username=user --docker-password=password --docker-email=email [--docker-server=string] [--from-literal=key1=value1] [--dry-run] [flags]
2026-12-23T14:57:29.6584569Z 
2026-12-23T14:57:29.6584662Z Examples:
2026-12-23T14:57:29.6584895Z   # If you don't already have a .dockercfg file, you can create a dockercfg secret directly by using:
2026-12-23T14:57:29.6585234Z   oc create secret docker-registry my-secret --docker-server=DOCKER_REGISTRY_SERVER --docker-username=DOCKER_USER --docker-password=DOCKER_PASSWORD --docker-email=DOCKER_EMAIL
2026-12-23T14:57:29.6585367Z 
2026-12-23T14:57:29.6585595Z Options:
2026-12-23T14:57:29.6585925Z       --allow-missing-template-keys=true: If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.
2026-12-23T14:57:29.6586209Z       --append-hash=false: Append a hash of the secret to its name.
2026-12-23T14:57:29.6586400Z       --docker-email='': Email for Docker registry
2026-12-23T14:57:29.6586611Z       --docker-password='': Password for Docker registry authentication
2026-12-23T14:57:29.6586839Z       --docker-server='https://index.docker.io/v1/': Server location for Docker registry
2026-12-23T14:57:29.6587044Z       --docker-username='': Username for Docker registry authentication
2026-12-23T14:57:29.6587452Z       --dry-run=false: If true, only print the object that would be sent, without sending it.
2026-12-23T14:57:29.6587913Z       --from-file=[]: Key files can be specified using their file path, in which case a default name will be given to them, or optionally with a name and file path, in which case the given name will be used.  Specifying a directory will iterate each named file in the directory that is a valid secret key.
2026-12-23T14:57:29.6588276Z       --generator='secret-for-docker-registry/v1': The name of the API generator to use.
2026-12-23T14:57:29.6588569Z   -o, --output='': Output format. One of: json|yaml|name|template|go-template|go-template-file|templatefile|jsonpath|jsonpath-file.
2026-12-23T14:57:29.6589262Z       --save-config=false: If true, the configuration of current object will be saved in its annotation. Otherwise, the annotation will be unchanged. This flag is useful when you want to perform kubectl apply on this object in the future.
2026-12-23T14:57:29.6589851Z       --template='': Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].
2026-12-23T14:57:29.6590143Z       --validate=false: If true, use a schema to validate the input before sending it
2026-12-23T14:57:29.6590213Z 
2026-12-23T14:57:29.6590590Z Use "oc options" for a list of global command-line options (applies to all commands).
2026-12-23T14:57:29.6590661Z 
2026-12-23T14:57:30.2964096Z error: no objects passed to apply
2026-12-23T14:57:30.3171254Z + [[ deployment == deployment ]]
2026-12-23T14:57:30.3171789Z + oc rollout pause deployment/sispl-consulta-transacao-tqs -n sispl-tqs
2026-12-23T14:57:30.5312706Z error: deployments.apps "sispl-consulta-transacao-tqs" is already paused
2026-12-23T14:57:30.5381008Z + sleep 20
2026-12-23T14:57:50.5413405Z + oc rollout resume deployment/sispl-consulta-transacao-tqs -n sispl-tqs
2026-12-23T14:57:50.7326926Z deployment.apps/sispl-consulta-transacao-tqs resumed
2026-12-23T14:57:50.7355267Z + oc rollout restart deployment/sispl-consulta-transacao-tqs -n sispl-tqs
2026-12-23T14:57:50.8378164Z error: unknown command "restart deployment/sispl-consulta-transacao-tqs"
2026-12-23T14:57:50.8378436Z See 'oc rollout -h' for help and examples.
2026-12-23T14:57:50.8442658Z ##[error]Bash exited with code '1'.
2026-12-23T14:57:50.8453212Z ##[section]Finishing: Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
