1. No terminal do pod do SIAVL-backend em DES, veja quais existem (não mostra valores):

bash
for v in INTRANET_CLIENT_SECRET ORACLEDB01_DBPASS SIAVL_EMAIL_SENHA_USUARIO_SERVICO_AGD SIAVL_ROCKETCHAT_PASSWORD SIAVL_SICPU_APP_CHAVE_SISTEMA SIAVL_SICPU_USUARIO_SERVICO_PASSWORD; do
  [ -n "$(printenv "$v")" ] && echo "OK     $v" || echo "FALTA  $v"
done

2. Pegue uma por vez, cole direto na Library e feche o cadeado:

bash
printenv ORACLEDB01_DBPASS

3. Confira se usuário e client são os mesmos do backend. Senão, a senha copiada não funciona:

bash
env | grep -E '^(ORACLEDB01_(DBUSER|HOST|INSTANCE)|SSO_URL|SIAVL_(EMAIL_USUARIO_SERVICO_AGD|ROCKETCHAT_USER|SICPU_USUARIO_SERVICO|MDB_MQ_USERNAME))='

Pontos a corrigir nesse grupo

JAVA_OPTIONS_APPEND está com o nome do .jks, igual ao JKS_FILE. Parece erro de preenchimento: ela deveria ter opções da JVM (-D...), e assim o Java pode nem subir. Compare com o grupo DES do backend.
SIAVL_MDB_MQ_PASSWORD está changeit, o que parece valor provisório. Compare também com o do backend.
SIAVL_SIECM_SSO_CLIENT_SECRET e SIAVL_API_KEY estão em texto aberto, e vieram na sua mensagem. Feche o cadeado nas duas e avise o responsável, que decide se troca.

Mantenha SECRET.INTRANET_CLIENT_SECRET como #{INTRANET_CLIENT_SECRET}#: esse é o marcador que a release substitui. O valor real vai só em INTRANET_CLIENT_SECRET.

Me mande a saída do passo 1, que só tem nomes. Para as que derem FALTA, a gente procura no Secret do namespace ou no grupo de DES do backend.

Como o Claude está se saindo nesta sessão?
