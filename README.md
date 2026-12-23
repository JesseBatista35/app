1. Liste os pods e escolha o do SIAVL-backend

bash
oc get pods -n siavl-des --field-selector=status.phase=Running | grep -i backend

Não pegue o gestaomodelonota nem o tradicional.

2. Guarde o nome do pod

bash
POD=cole-aqui-o-nome-do-pod

3. Veja quais variáveis existem dentro dele (não mostra valores)

bash
oc exec -i -n siavl-des "$POD" -- sh <<'EOF'
for v in INTRANET_CLIENT_SECRET ORACLEDB01_DBPASS SIAVL_EMAIL_SENHA_USUARIO_SERVICO_AGD SIAVL_ROCKETCHAT_PASSWORD SIAVL_SICPU_APP_CHAVE_SISTEMA SIAVL_SICPU_USUARIO_SERVICO_PASSWORD; do
  [ -n "$(printenv "$v")" ] && echo "OK     $v" || echo "FALTA  $v"
done
EOF

4. Para as que derem OK, pegue uma por vez e cole direto na Library, com o cadeado fechado:

bash
oc exec -n siavl-des "$POD" -- printenv INTRANET_CLIENT_SECRET

5. Confira usuários e hosts para comparar com o grupo da tradicional:

bash
oc exec -n siavl-des "$POD" -- env | grep -E '^(ORACLEDB01_(DBUSER|HOST|INSTANCE)|SSO_URL|SIAVL_(EMAIL_USUARIO_SERVICO_AGD|ROCKETCHAT_USER|SICPU_USUARIO_SERVICO|MDB_MQ_USERNAME))='

Se alguma ainda der FALTA dentro do pod, ela pode ter outro nome no backend. Este comando lista só os nomes:

bash
oc exec -n siavl-des "$POD" -- env | cut -d= -f1 | grep -iE 'pass|senha|secret|chave|key' | sort

Me mande as saídas dos passos 1 e 3, que não têm senha. A do passo 4 não cole aqui.

Como o Claude está se saindo nesta sessão?
