SIPCS-auditoria-produz (DES): resolvido ✅

Pessoal, segue o resumo do que encontramos e corrigimos hoje.

Sintoma: o pod não subia. Primeiro dava keystore password was incorrect no certificado do MQ, depois erro de configuração do Quarkus (SRCFG00011).

Causas e correções

Variável da senha apontando para o secret errado. SIPCS_KEYSTORE_MQ_PASSWORD estava como '${spcsrb01_db2_rel}', uma credencial de DB2. Validamos no pod que a senha do cofre SIPCS_KEYSTORE_ESTEIRA_MQ abre o .p12 do MQ.
→ Library corrigida para '${SIPCS_KEYSTORE_ESTEIRA_MQ}'. As aspas simples são necessárias para o shell da release não apagar a expressão.
BT_SECRETS_LIST voltou a ter só SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ. O DB2 era teste e o módulo não usa.
Causa raiz no código. A interface JmsProperties estava anotada com @StaticInitSafe. Isso faz o Quarkus ler a senha logo no início da inicialização, antes de carregar a pasta do cofre BeyondTrust, e a senha nunca era encontrada.
→ Removido o @StaticInitSafe. Como contorno temporário, usamos um valor padrão na Library, que já foi retirado depois da correção no código.
→ O teste JmsPropertiesTest foi ajustado para garantir que a anotação não volte.
pom. smallrye-config-source-file-system alinhado de 3.13.2 para 3.3.2, a mesma versão do Quarkus 3.2.10. Também removida a dependência duplicada do applicationinsights-agent 3.1.1.
Probes. Ao recriar o DC, as probes vieram com o path padrão e davam 404. Foram ajustadas para /cartoes/cartao-credito/auditoria/produz/health/live e /ready, com delay inicial de 180 segundos.

Resultado: a release de DES passou com a build 20261202.1727. No log aparece SSLContext exclusivo criado com sucesso e a aplicação sobe normalmente.

Pendências

O dev precisa levar para a branch principal, via PR, as mudanças da branch Cesti: JmsProperties.java, JmsPropertiesTest.java e pom.xml.
TQS: replicar o padrão na Library, com o secret do MQ de TQS no BT_SECRETS_LIST, a variável com aspas simples e o VAULT_LOCATION em SIPCS_TQS. Conferir também os paths das probes.
