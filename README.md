Prezados,

O erro reportado na etapa de Terraform da release do sigec-portabilidade2-batch foi resolvido. A consulta da credencial no BeyondTrust foi concluída com sucesso e a release avançou até a etapa de deploy em DES.

Na sequência, o deploy falhou por um motivo diferente: a versão informada, 4.54.2-batch-SNAPSHOT, está publicada no repositório "snapshots" do Nexus, enquanto a esteira busca os pacotes no repositório "releases". Com isso, o arquivo baixado veio inválido e a aplicação não foi implantada.

Ação necessária pelo time de desenvolvimento:

Gerar a tag e publicar uma versão fechada (sem SNAPSHOT) do gec-ear no repositório "releases";
Informar essa versão na variável VERSION_APP;
Executar uma nova release.

Caso ocorra erro na esteira com a versão fechada publicada, favor abrir nova demanda com o log da execução.



Dyego, o erro do Terraform na release do sigec-portabilidade2-batch foi resolvido, e ela avançou até o deploy em DES.

O deploy falhou por outro motivo: a versão 4.54.2-batch-SNAPSHOT está no repositório snapshots do Nexus, mas a esteira busca no releases. Por isso o pacote veio inválido e a aplicação não subiu.

Agora preciso que vocês:

Gerem a tag e publiquem uma versão fechada do gec-ear (sem SNAPSHOT) no releases;
Preencham o VERSION_APP com essa versão, igual está no Nexus;
Rodem uma nova release.

Não adianta rodar de novo com o SNAPSHOT, porque vai dar o mesmo erro. Como o problema do Terraform foi resolvido, vou encerrar a demanda. Se der erro na esteira já com a versão fechada, abram uma nova com o log, por favor.
