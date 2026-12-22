Prezados,

Informamos que a atualização do driver JDBC do PostgreSQL do SIMIL-INTERNET foi concluída no ambiente DES.

Causa: o script da esteira verificava apenas se o módulo org.postgresql já existia no JBoss e, em caso positivo, não realizava a atualização, mesmo que o driver instalado fosse de uma versão anterior.

Correção: o script foi ajustado na branch master pelo analista Marcos Cavaco para remover o módulo existente e instalar o driver postgresql-42.7.8.jar.

Validação:
- Release SIMIL-internet-265 executada com sucesso no EC DES em 22/12/2026.
- Verificado no servidor que o módulo org.postgresql contém somente o driver postgresql-42.7.8.jar.
- Verificado que o arquivo module.xml referencia a versão 42.7.8.

Dessa forma, não é necessária a criação de nova release para o ambiente DES. Solicitamos que a equipe responsável pela aplicação valide o funcionamento do sistema.

Atenciosamente,

Jessé Batista
Esteira DevOps NPRD
