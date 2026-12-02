Dá para fazer tudo pela interface web do Azure DevOps:

1. Abra o repositório: Repos → Files → escolha SIPCS-auditoria-produz no seletor de repositório do topo. No seletor de branch, use a branch padrão (master/main/develop) ou a Cesti que você criou. O código Java é o mesmo nas duas, só o pom muda.

2. Navegue até a pasta do MQ:

src/main/java/br/gov/caixa/sipcs/mq/config/

Nessa pasta devem estar o MqSslContextFactory.java e o ConnectionFactoryQueen.java. Abra o MqSslContextFactory e veja os import e os campos injetados no topo da classe. A interface de config vai aparecer ali, algo como @Inject ConfigSipcs config, e o import mostra o pacote onde ela está.

3. Se a busca de código estiver habilitada, use a caixa de busca no topo da tela, que tem a opção Code, e procure @ConfigMapping ou config-sipcs. Se não houver aba de código, a busca não está habilitada nessa organização, e o caminho do passo 2 resolve.

4. A config:

src/main/resources/application.properties

Procure as linhas com config-sipcs ou SIPCS_KEYSTORE.

Copie e cole aqui os três: o MqSslContextFactory, a interface e as linhas do application.properties. Pela web dá
