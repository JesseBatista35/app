Prezados,

Informamos que a demanda referente ao erro de autenticação do SICNL em DES foi analisada e que o funcionamento foi validado pela solicitante, Fernanda.

Análise realizada:

O erro informado (Token is not active), registrado em 21/12/2026 às 10:12, indica token fora do prazo de validade, e não falha de certificado.
O certificado do Keycloak (logindes.caixa.gov.br) está válido até 04/06/2027, e a autoridade certificadora emissora consta no truststore do SICNL.
Os horários do servidor srjdeapllx156 e do Keycloak estão sincronizados.
Nos logs disponíveis, verificados em 23/12/2026, não foram encontradas ocorrências do erro nem falhas de certificado.

Conclusão: a aplicação está funcionando normalmente em DES, conforme teste da solicitante. Não foi necessário ajuste de certificado ou de configuração no ambiente.

Caso o erro volte a ocorrer, solicitamos a abertura de nova demanda com o horário exato, a URL acessada e os campos iat e exp do token, para análise da renovação do token junto à equipe de desenvolvimento.

Diante do exposto, encerramos a presente solicitação.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
