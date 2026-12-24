Prezados,

Foi identificada falha no deploy do módulo SIICO-infocorp-privadas-unidades no ambiente DES. O client secret do BeyondTrust configurado no OpenShift estava expirado, o que impedia a subida de novas versões da aplicação.

Ações realizadas:

Atualização da credencial do BeyondTrust no OpenShift, por meio de nova release em DES;
Novo deploy da versão 0.0.0.6-SNAPSHOT, concluído com sucesso;
Verificação do ambiente: pod em execução e conexão com o banco de dados DB2 estabelecida.

Solicitamos que realizem novo teste da consulta apresentada na evidência (GET /informacoes-corporativas-privadas/v2/unidades/5554), via API Gateway, com token e API Key válidos.

Caso o erro persista, pedimos a abertura de nova W.O. com as seguintes informações:

Print da requisição e da resposta completa, sem expor token ou API Key;
Data e horário exatos do teste;
URL chamada e relação das demais APIs do SIICO com erro ou timeout, se houver.

Com a correção do deploy aplicada, encerramos esta W.O.

Atenciosamente,
Esteira DevOps NPRD
