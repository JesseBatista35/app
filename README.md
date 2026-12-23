Antes de destravar
Confira no Azure DevOps se nenhuma release do sigec-comercial-web em TQS está rodando, inclusive a de 18/12 às 23:49.
No agente cadsvaprlx068, veja se sobrou processo:
bash
ps -ef | grep -i [t]erraform

Se houver um processo desse módulo, não destrave.

Destravar

No diretório do Terraform do módulo, com o mesmo backend e as mesmas credenciais da esteira:

bash
terraform workspace select tqs
terraform state pull > ~/sigec-comercial-web-tqs_$(date +%Y%m%d_%H%M).tfstate
terraform force-unlock 9eb40f24-c311-7456-551e-a51294886d1b

O backup do state pode conter senhas, então guarde em local restrito e não anexe na WO.

Se você só tiver acesso ao Azure, faça Break lease no blob sigec-comercial-web/app.tfstateenv:tqs, container esteiratfstate. Sem nenhum dos dois acessos, peça a quem mantém a esteira, informando o ID do lock. Não use -lock=false.

Antes de rodar a release de novo

Como o apply pode ter parado no meio, o state pode não refletir a VM real. Rode só o plano, com as variáveis da esteira:

bash
terraform plan
No changes ou só update in-place: revise as mudanças e, se fizerem sentido, rode a release.
must be replaced ou destroy: pare, porque a release pode apagar e recriar o caddeapllx1893.

Esse apply interrompido também pode explicar o login negado no 157: se a VM foi recriada nele, pode ter ficado sem a configuração de LDAP. É só hipótese; no vCenter, veja a data de criação e os eventos da VM em 18/12 por volta das 23:50.

A imagem não abriu para mim, só veio o link. Se ela mostrar algo além desse erro, anexe aqui. Me mande também o resumo do terraform plan antes de rodar a release.
