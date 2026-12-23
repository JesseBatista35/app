Oi! Estou analisando o erro do SICNL em DES. O trecho enviado (Token is not active) indica token fora da validade, e não certificado. Já conferi o certificado do Keycloak, o truststore e o relógio do servidor, e está tudo certo.

Você consegue repetir o teste agora, enquanto acompanho o log? Saia do sistema, faça um novo login e execute a operação logo em seguida. Se der erro, me mande o horário exato, a URL chamada e os campos iat e exp do token (não precisa enviar o token inteiro).


tail -F $L/*.log | grep --line-buffered -E "Token is not active|PKIX|SSLHandshake|keycloak"
