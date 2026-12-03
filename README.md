Realizada verificação das URLs informadas no ambiente DES (OKD4, namespace sisko-des):

https://sisko-frontend-des.apps.nprd.caixa/: aplicação disponível. O acesso redireciona corretamente para a autenticação (login.des.caixa) e o log da aplicação registra acessos de usuários concluídos com sucesso.
https://sisko-frontend-portal-des.apps.nprd.caixa/: no momento da abertura do chamado, o ambiente executava a imagem sisko-frontend-portal:1.0.0-SNAPSHOT, publicada em 27/11/2026. Em 02/12/2026 às 13h01 foi publicada a versão 1.16.2.3, e desde então a aplicação está disponível (HTTP 200) e o pod está em execução normal. Recomenda-se à equipe de desenvolvimento verificar o versionamento do artefato, para evitar nova publicação com a versão 1.0.0-SNAPSHOT.

O certificado das URLs está válido (vigente até 07/2029) e é emitido pela AC Icptestes Sub, autoridade certificadora de testes da CAIXA utilizada nos ambientes não produtivos. Caso o navegador exiba alerta de certificado (ex.: NET::ERR_CERT_AUTHORITY_INVALID), a estação de trabalho não possui a cadeia AC Icptestes instalada. Nesse caso, solicitar ao suporte de estação a instalação da cadeia AC Icptestes (raiz e Sub).

Caso o problema persista, favor abrir novo chamado anexando o print da mensagem de erro, o navegador utilizado e a URL acessada.
