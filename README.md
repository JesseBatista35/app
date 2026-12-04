Assunto: Correção de URLs do PR 175515 (esteira-jboss-vm-v2) – Qualys e Satellite com HTTP 404

Thiago, boa tarde.

Depois do merge do PR 175515 (Ajuste_Novo_Repositório_deploy) na master da esteira-jboss-vm-v2, as releases que usam a esteira passaram a falhar no passo "Definir size como executado", na task "qualys : Instalação do Qualys":

Failure downloading https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/QualysCloudAgent.rpm, HTTP Error 404: Not Found

Validamos no cadsvitrlx273 que os arquivos estão em /pub/, e não em /pub/deploy/:

URL	Retorno
https://cadsvitrlx273.intra.caixa.gov.br/pub/QualysCloudAgent.rpm	200
https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/QualysCloudAgent.rpm (PR)	404
https://cadsvitrlx273.intra.caixa.gov.br/pub/RegistraSatellite-v5.sh	200
https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/RegistraSatellite-v5.sh (PR)	404
https://cadsvitrlx273.intra.caixa.gov.br/pub/deploy/htdocs_apache.zip (PR)	200

Ajuste sugerido (remover o deploy/):

roles/qualys/defaults/main.yml → qualys_url: https://cadsvitrlx273.intra.caixa.gov.br/pub/QualysCloudAgent.rpm
roles/satellite/defaults/main.yml → rhel_satellite_media_url: https://cadsvitrlx273.intra.caixa.gov.br/pub/RegistraSatellite-v5.sh

Também vale conferir o dynatrace_url (/pub/deploy/dynatrace), que pode ter a mesma divergência de caminho.

Exemplo de falha: release do SISME-rotinas (DES), servidor caddeapllx1790, em 04/12/2026 às 11:43.

Informamos ainda que a conectividade NFS do caddeapllx1790 com o Isilon (nfsctcnprd.ctc.caixa) já foi restabelecida. A interface de backup voltou ao IP 192.168.243.3, conforme alinhado, e a porta 2049 responde normalmente. A única pendência para concluir a release do SISME-rotinas é a correção das URLs acima.

Como o PR está na master, o impacto atinge todas as releases da esteira que passam por esse passo.

Atenciosamente,
Jessé Mouta Pereira Batista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD****
