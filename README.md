Análise – Falha no Quality Assurance (Sonar) – sibko-pos-venda-mfe-pnc

O workflow "Quality Assurance Projects Workflow" falha nos PRs para a branch staging (#235 e #239) por reprovação no Quality Gate do SonarQube, e não por problema na esteira.

Análise da branch staging (30/11/2026):
https://sonar-esteira.apps.produtos4.caixa/dashboard?id=sibko-pos-venda-mfe-pnc&branch=staging

Condições reprovadas:

Cobertura em código novo: 59,1% (mínimo de 80%);
Issues críticas em código novo: 29 (máximo de 0);
Issues críticas no código geral: 29 (máximo de 0).

Causa da baixa cobertura: os arquivos de testes E2E (Playwright) e de mocks estão sendo analisados como código-fonte e entram como código novo sem cobertura. São eles tests/e2e/**, src/mock/** e playwright.config.ts, com cerca de 1.900 das 1.976 linhas descobertas. O código da aplicação (src/app/**) já tem cobertura acima de 85% na maioria dos arquivos.

Ações necessárias (time do projeto):

Configurar no SonarQube, em Project Settings > Analysis Scope, as exclusões de cobertura e de duplicação: tests/e2e/**, src/mock/**, playwright.config.ts. Essa configuração precisa ser feita pela tela do Sonar, porque o workflow compartilhado ignora o arquivo sonar-project.properties.
Corrigir as 29 issues críticas: no Sonar, em Issues, filtre Severity = Critical na branch staging. Se elas estiverem nos arquivos E2E, avaliar a exclusão desses arquivos da análise em Source File Exclusions.

Observação: o erro UnsupportedClassVersionError que aparece no log é do passo de análise no novo servidor Sonar ("Version 26"). Esse passo não bloqueia o job e será tratado à parte com o time responsável pela action compartilhada (DevSecOps-Qualidade).
