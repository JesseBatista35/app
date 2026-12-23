Tito Kenzo Guimaraes, boa tarde tudo bem?
 
Estou com a WO0000082711530, da instalação do certificado siacc.apipix.des.caixa.gov.br para o mTLS com a fila MQ em DES.
 
Encontrei duas releases: SIACC-api-pix e SIACC-api-pix-okd4.  Para eu instalar no lugar certo, pode me confirmar:
 
Qual das duas está em uso hoje em DES? A outra pode ser desconsiderada?


A aplicação já está preparada para ler o certificado? Se sim, qual o caminho, o formato (.p12 ou .jks) e o nome das variáveis de keystore, truststore e senha?


Quais os dados do MQ em DES: host, porta, queue manager, canal e cipher?


O time do MQ já liberou esse certificado no canal?
 
  Andonela Guadagno, podes nos auxiliar a responder essas dúvidas  do Jesse?
 
Andonela Guadagno adicionou Patterson Marletta Monteiro ao chat e compartilhou todo o histórico de chats.

 
.
 
Srs, 
Não tenho como saber qual o release a ser utilizado.
Na aplicação, ou Jboss ou Quarkus, será necessário incluir parâmetros indicando o Cipher utilizado e outros parâmetros, aconselho a questionar o Thiago Teixeira Sales ( ele tem estes parâmetros pois já adicionou em diversos aplicativos do PIX).
Em desenvolvimento, QSDA, pode ser o mesmo canal, ou se quiserem outro nome é só solicitar, host/porta:10.192.225.76(1457).
Nesta porta temos vários certificados cadastrados para o handshake.

 
No material que o Thiago Sales nos passou, os parâmetros que usaremos serão:
 
KEYSTORE_MQ

SIPCS_KEYSTORE_MQ_PASSWORD

MQ_CHANNEL

MQ_HOST

MQ_PORT

MQ_QMGR

MQ_USER

MQ_POOL_MAX_CONEXAO

MQ_POOL_MAX_SESSAO_CONEXAO
 
Todos podemos falar para alinhar melhor essa demanda 
 
David Bittencourt Pires adicionou Luis Fernando Chefer Borges ao chat e compartilhou todo o histórico de chats.

 
Conferindo um detalhe, o aplicativo é JBoss ou Quarkus ?
 
Quarkus
 
É necessário especificar o KeyStore ( diretório onde está a keystore p12); KeyStorePassword (na Caixa é o Vault solicitado ao pessoal de RACF) e o CipherSuite (cipher , na Caixa muitos utilizam a TLS_RSA_WITH_AES_256_CBC_SHA256 ).
O melhor é especificar na cf do aplicativo ( no geral host/port/QMGR/user já existem lá). Exemplo que tenho:
factory.setStringProperty(WMQConstants.WMQ_SSL_KEY_REPOSITORY, keyStoreRepository);

factory.setStringProperty(WMQConstants.WMQ_SSL_CIPHER_SPEC, "TLS_RSA_WITH_AES_256_CBC_SHA256");

System.setProperty(KEY_STORE_PASSWORD_JAVA_PRORPERTIES, keyStorePlexPass);
.
Dois campos acima, remetem 'a uma variável onde será setado o valor, ou diretório, ou Vault .

 
Qual o procedimento dentro da Caixa para pedir o keystore ou Vault, realmente não sei. Patterson Marletta Monteiro Vc tem este conhecimento ?
 
Olá Andonela Guadagno
 
Quem faz a config do Vault é o Kalew Silva Piveta ou alguém do time dele.. 



 ainda nao tive responsta do carlos augusto ela idan ta off

 Me ajdua a mandar uma mensaegme pra o pessoa de como estamos e esclarecer as duvidas
