Prezados,

Encaminhamos para atuação na autenticação da VM caddeapllx1893.agil.nprd.caixa.gov.br (IP 10.116.198.157, backup 192.168.242.65), do SIGEC-comercial-web em TQS.

A release da esteira falha na task "Definir size como executado", porque a VM recusa a credencial da esteira no acesso SSH:

UNREACHABLE! Invalid/incorrect username/password (10.116.198.157) - Permission denied

O erro ocorreu em 23/12 às 20:41 e em 24/12 às 09:50, em todas as tentativas. A VM responde na rede e no SSH. O login com usuário nominal também foi negado em 23/12, quando foi verificado que a VM estava sem serviço de autenticação configurado.

Solicitamos:

Verificar e configurar a autenticação da VM (LDAP/SSSD).
Validar o usuário e a senha usados pela esteira e verificar se a conta está bloqueada.
Conferir se o template eap71-jdk8-apache24-rhel79-v017 está com a credencial correta.
Confirmar que o IP 10.116.198.157 responde pela VM nova, e não pela anterior.

Após a correção, favor devolver a WO à fila de Esteiras DES/TQS, para reexecução da release e montagem do NFS em /SIGEC. A permissão no NFS já foi concedida pelo Armazenamento em 18/12.
