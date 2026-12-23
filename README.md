1. Compare com o SIAVL-backend, que funciona

bash
for d in siavl-backend-des siavl-backend-tradicional-des; do
  echo "=== $d"
  oc get dc $d -n siavl-des -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\nLIVE:  "}{.livenessProbe}{"\nREADY: "}{.readinessProbe}{"\nRES:   "}{.resources}{"\nMOUNT: "}{.volumeMounts}{"\n"}{end}'
done

2. Dê mais tempo às probes (gera um novo rollout em DES)

bash
D=siavl-backend-tradicional-des
oc set probe dc/$D -n siavl-des -c $D --liveness --initial-delay-seconds=180 --timeout-seconds=15 --period-seconds=30 --failure-threshold=5
oc set probe dc/$D -n siavl-des -c $D --readiness --initial-delay-seconds=90 --timeout-seconds=15 --period-seconds=20 --failure-threshold=5
oc get pods -n siavl-des -w | grep tradicional

Se estabilizar, leve os valores para a release, senão o próximo deploy pode desfazer. Se continuar dando timeout, olhe a CPU: o print mostrava 0,511 core, o que pode indicar um limite de 500m.

3. Há um segundo erro, no truststore

the trustAnchors parameter must be non-empty indica que o Java não achou o .jks ou que ele está vazio. Não é o que derruba o pod, mas as chamadas HTTPS vão falhar. Compare o caminho com o MOUNT do passo 1:

bash
for c in java-config-siavl-backend java-config-siavl-backend-tradicional; do
  echo "== $c"; oc get cm $c -n siavl-des -o yaml | grep -oE 'trustStore=[^" ]*'
done

Para o Luiz:

Mano, tu tava certo, é o health check. O JBoss sobe em uns 80s, mas a probe estoura o tempo e o OKD mata o pod. Vou ajustar os tempos aqui. Também achei um erro de truststore no log, tô vendo junto.

Me mande as saídas dos passos 1 e 3, que eu confirmo os valores finais e o caminho certo do truststore.
