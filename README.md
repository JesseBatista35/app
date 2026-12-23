Prezados,

Os arquivos sirotcon-ejb.jar e sirotcon-ejb.jar.deployed foram removidos de /opt/jboss-eap/standalone/deployments/ no servidor caddeapllx2865 (10.116.202.55), em TQS, conforme solicitado.

Antes da remoção, confirmamos que o sigsj_internet-ear.ear já contém o componente Sirotcon (versão 2.3.0.2-farm) e que não havia referência ao arquivo avulso na configuração do JBoss.

Após a remoção, a release SIGSJ-internet-65 foi executada com sucesso no ambiente TQS em 23/12/2026. O sigsj_internet-ear.ear foi implantado, os serviços do JBoss e do Apache estão ativos e os arquivos removidos não foram recriados pela esteira.

Uma cópia dos arquivos foi mantida no servidor, em /opt/backup_sirotcon_20261223_1211, caso seja necessário restaurá-los.

Solicitamos que a equipe valide o funcionamento da aplicação.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
