Boa tarde, pessoal! Podemos seguir assim, sim. Mantenho os parâmetros atuais e crio os novos com o sufixo "2" na SIACC-api-pix-okd4, só em DES. Depois de validado, desligamos os antigos.

Time do MQ
• Para não afetar quem usa a porta 1420, sugiro um canal novo: SIACC.SVRCONN.MTLS. Se todos estiverem de acordo, podem criar em DES, por favor?
• IP de saída para cadastrar no canal: 10.116.220.161. Ele é o mesmo para todas as aplicações do namespace siacc-des, não só para a api-pix.
• Já testei a partir do pod da siacc-api-pix: a porta 1457 do 10.192.225.76 está aberta.

Time da aplicação
Para eu configurar a esteira, preciso de:

A lista final dos nomes das variáveis, exatamente como estão no código (MQ_HOST2, MQ_PORT2, MQ_CHANNEL2, MQ_QMGR2...), incluindo as do keystore e da senha.
A TAG que já lê essas variáveis e abre a segunda conexão.

RACF
Quem solicita o cadastro do certificado via RACDCERT? Precisa de REQ?

Comigo
• Certificado (.p12): aguardo o retorno da Segurança. Se alguém tiver outro contato além do Carlos Augusto, me avise, por favor.
• Senha no cofre: vou tratar com o Kalew.

Assim que eu tiver o certificado e os nomes das variáveis, configuro a esteira e aviso aqui para testarmos. Obrigado!



Tenta o Pedro Henrique Paiva de Souza, que também é do time do cofre e já te ajudou no caso do AI_IIFX_Job#1:

Boa tarde, Pedro! Tudo bem? Mandei mensagem para o Kalew, mas ele está offline. Você consegue me ajudar? Estou com a WO0000082711530, do certificado siacc.apipix.des.caixa.gov.br, que a siacc-api-pix vai usar no mTLS com o MQ em DES. A aplicação precisa ler a senha do .p12 no BeyondTrust, na pasta SIACC_DES. Como a senha está com a Segurança (CESET), qual é o procedimento para cadastrá-la? Precisa de REQ? O nome que pensei é SIACC_API_PIX_P12, pode ser?

Se ele também estiver off, não tem problema: a senha só será necessária quando o .p12 chegar e o dev passar os nomes das variáveis.

Mande a mensagem do grupo agora mesmo assim. O time do MQ já pode criar o canal e o dev já pode responder, sem depender do Kalew.
