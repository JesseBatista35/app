
-sh-4.2$ NS=siacc-des
-sh-4.2$ APP=dc/siacc-api-pix-des
-sh-4.2$
-sh-4.2$ oc create secret generic siacc-api-pix-mq-keystore \
>   --from-file=siacc-api-pix.p12 -n $NS
error: error reading siacc-api-pix.p12: no such file or directory
-sh-4.2$
-sh-4.2$ oc set volume $APP -n $NS --add --name=siacc-api-pix-mq-keystore \
>   --type=secret --secret-name=siacc-api-pix-mq-keystore \
>   --mount-path=/deployments/siacc-api-pix.p12 \
>   --sub-path=siacc-api-pix.p12 --read-only
deploymentconfig.apps.openshift.io/siacc-api-pix-des volume updated
-sh-4.2$
-sh-4.2$ oc rollout status $APP -n $NS
replication controller "siacc-api-pix-des-250" successfully rolled out
-sh-4.2$ oc rsh -n $NS $APP ls -l /deployments/siacc-api-pix.p12
ls: cannot access '/deployments/siacc-api-pix.p12': No such file or directory
command terminated with exit code 2
-sh-4.2$ bash
[p585600@cadsvaprlx067 ~]$ NS=siacc-des
[p585600@cadsvaprlx067 ~]$ APP=dc/siacc-api-pix-des
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc get pods -n $NS | grep siacc-api-pix-des
siacc-api-pix-des-249-deploy                                    0/1       Completed   0                 25h
siacc-api-pix-des-250-deploy                                    0/1       Completed   0                 4h5m
siacc-api-pix-des-250-j2r2d                                     1/1       Running     0                 4h4m
[p585600@cadsvaprlx067 ~]$ oc get rc -n $NS | grep siacc-api-pix-des
siacc-api-pix-des-249                                    0         0         0         25h
siacc-api-pix-des-250                                    1         1         1         4h5m
[p585600@cadsvaprlx067 ~]$ oc get events -n $NS --sort-by=.lastTimestamp | grep -i siacc-api-pix | tail -15
F1222 19:03:26.817661   83518 sorter.go:306] Field {.lastTimestamp} in *unstructured.Unstructured is an unsortable type: interface, err: unsortable interface: interface
[p585600@cadsvaprlx067 ~]$ ls -l *.p12 *.pfx 2>/dev/null
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$ oc set volume $APP -n $NS --remove --name=siacc-api-pix-mq-keystore
deploymentconfig.apps.openshift.io/siacc-api-pix-des volume updated
[p585600@cadsvaprlx067 ~]$ oc rollout status $APP -n $NS
replication controller "siacc-api-pix-des-250" successfully rolled out
[p585600@cadsvaprlx067 ~]$ oc set volume $APP -n $NS
deploymentconfigs/siacc-api-pix-des
  empty directory as secrets
    mounted at /usr/src/app/secrets_files
  configMap/siacc-api-pix-des-script-bt-check as script-bt-volume
  secret/caixa-truststore-acteste-nprd as caixa-truststore-acteste-nprd
    mounted at /deployments/caixa-truststore-acteste-nprd.jks
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$
[p585600@cadsvaprlx067 ~]$




eu nao tenho o p12



 

 

 

Interface gráfica do usuário

O conteúdo gerado por IA pode estar incorreto. 

 

Procedimentos para obtenção de PKCS#12 e Inserção de Senhas 

 

​​Sumário 

​ 

​ 

​ 

​ 

​ 

​​ 

 

Equipe 

Foi criada a equipe “O365GRP-CESET - Inserção de senhas” para atendimentos às necessidades de obtenção de PKCS#12 e inserção de senhas para as demais equipes da Caixa Econômica Federal. 

O acesso deve ser executado por meio do menu correspondente na guia de Chat do Teams: 

Interface gráfica do usuário, Aplicativo

O conteúdo gerado por IA pode estar incorreto. 

Deve ser utilizado o seguinte código para integração à equipe: wkprr08. 

 

 

 

Canal de Inserção de Senhas 

 

Após o acesso à equipe, o acesso às Salas de Inserção de Senha está segregado por tipo de demanda: 

Departamentais e Não Produção 

Demandas atendidas por meio de Requisições ou tarefas de mudança; 

Sala 1 

Sala 2 

Produção 

Demandas atendidas por meio de tarefas de mudança. 

Sala 1 

Sala 2 

Identifique a reunião ativa em qualquer uma das salas e solicite o ingresso. 

As salas com reunião ativa possuem o ícone de câmera, conforme destacado abaixo: 

 

 

Procedimentos para obtenção de PKCS#12 

 

Para execução do procedimento de obtenção do PKCS#12 openssl pkcs12 -in INFILE.p12 -out OUTFILE.crt -nokeys é necessária a existência de uma demanda de instalação correspondente. 

Serviços para certificados de ambientes classificados como de “Não Produção” ou sistemas Departamentais; 

Tarefas de mudança para certificados de ambientes classificados como de “Produção”. 

Atentar que alguns ambientes podem sustentar concomitantemente ativos de Produção e Não Produção. Nesse caso, será considerado para todos os efeitos um ambiente de Produção. 

 

Após a definição da demanda de instalação: 

 

Acessar o canal desejado na equipe; 

Aguardar admissão à sala, caso necessário; 

Informar a necessidade para o empregado em atendimento, informando o número da demanda de instalação; 

Aguardar a criação de uma pasta compartilhada no One Drive; 

Obter o arquivo PKCS#12; 

Caso haja instalação imediata, prosseguir para o próximo tópico. 

 

Procedimentos para inserção de senhas 

Acessar o canal desejado na equipe; 

Aguardar admissão à sala, caso necessário; 

Informar a necessidade para o empregado em atendimento; 

Apresentar sua tela e conceder o acesso; 

Observar se a tecla Caps Lock da máquina de destino está desativada; 

Aguardar o empregado realizar a inserção da senha; 

Realizar testes e sair da sala para possibilitar o próximo atendimento. 

 

Os procedimentos para obtenção do PKCS#12 e a respectiva senha podem ser realizados durante o processo de preparo para instalação em Produção. 
