oa tarde! Sem urgência na TAG, só vou precisar dela na hora do teste. Podem ajustar o código com calma e me avisar quando gerar.

Só confirmem, por favor, se os nomes ficam exatamente assim: KEYSTORE_MQ2, SIPCS_KEYSTORE_MQ_PASSWORD2, MQ_CHANNEL2, MQ_HOST2, MQ_PORT2, MQ_QMGR2, MQ_USER2, MQ_POOL_MAX_CONEXAO2 e MQ_POOL_MAX_SESSAO_CONEXAO2. Pergunto principalmente pela senha, que está com a sigla SIPCS, e o sistema aqui é SIACC.

A senha do certificado já está no cofre. Ainda falta o arquivo .p12, que não consegui obter com a Segurança



Prezados,

Informamos que a instalação do certificado siacc.apipix.des.caixa.gov.br em DES ainda não foi concluída, pois o arquivo PKCS#12 (.p12) não foi disponibilizado até o momento, apesar das tentativas de contato com a equipe responsável.

Realizado até aqui:

Aplicação identificada: SIACC-api-pix-okd4 (OKD4, namespace siacc-des);
Senha do certificado cadastrada no BeyondTrust (SIACC_DES/SIACC_KEYSTORE_PIX);
IP de saída para cadastro no MQ: 10.116.220.161;
Conectividade com 10.192.225.76:1457 testada, com porta aberta.

Pendências:

Segurança: disponibilização do arquivo .p12;
Aplicação: ajuste do código para as novas variáveis (sufixo "2") e geração da TAG;
MQ/RACF: definição do canal e cadastro do IP e do certificado;
Esteira: configuração do certificado e das variáveis, após os itens acima.

O atendimento continuará na sala do Teams "SIACC - mTLS & MQ - WO0000082711530", com os times envolvidos. Diante das dependências externas, encerramos esta WO. Caso seja necessário para a instalação, solicitamos a abertura de nova demanda com o arquivo .p12 disponível.

Atenciosamente,
Esteira DevOps NPRD
