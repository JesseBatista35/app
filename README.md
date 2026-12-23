Boa tarde, pessoal! Obrigado pelas respostas. Resumindo como estamos:

Definido
• Release: SIACC-api-pix-okd4 (Quarkus, OKD4, DES)
• MQ: QSDA, 10.192.225.76, porta 1457
• Cipher sugerida: TLS_RSA_WITH_AES_256_CBC_SHA256

Comigo
• Certificado (.p12): já pedi à Segurança e aguardo o retorno do Carlos Augusto. Se alguém tiver outro contato da equipe, me avise, por favor.
• Senha no cofre: vou acionar o Kalew.
• Com o arquivo em mãos, configuro a esteira. O caminho previsto na aplicação é /deployments/siacc-api-pix.p12.

Preciso confirmar

Tito: o código que usa o keystore e a cipher já está pronto? Em qual TAG?
Tito: a variável da senha é mesmo SIPCS_KEYSTORE_MQ_PASSWORD? O nome é de outro sistema (SIPCS). E hoje a release usa MQ_QUEUE_MANAGER, mas na lista está MQ_QMGR. Qual vale?
Andonela: o certificado siacc.apipix.des.caixa.gov.br já está cadastrado no MQ? Podemos manter o canal SIACC.SVRCONN na porta 1457?

Só vou trocar a porta na esteira quando a aplicação e o MQ estiverem prontos, para não derrubar a conexão atual. Se preferirem, podemos fazer uma call rápida para alinhar.
