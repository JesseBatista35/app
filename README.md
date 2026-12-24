Solicitação de Armazenamento
----------------------------------------------------
Solicitante: c114375
Centro de Custo: 5088
Caixa postal do solicitante: liliane.leal@corp.caixa.gov.br
Opção NAS: Sistema
Nome Sistema: siavl
Ambiente: PRD
VM da Esteira
Plataforma Armazenamento: OPEN
Tipo de Disco: NAS
Compartilhamento NOVO
Volumetria: 5GB
Custo Mensal: R$ 0,93
Custo Anual: R$ 11,07
----------------------------------------------------
Ponto de Montagem: SIAVL-Dados/imagens
Tipo de Compartilhamento: NFS
Vai se Comunicar com Mainframe: NÃO

---------------------------------
HOSTS TRADICIONAL
---------------------------------
Ip Real: 10.116.208.39
Ip Backup: 192.168.236.12
Hostname: ceadecldlx019.nprd.caixa


Ip Real: 10.116.208.106
Ip Backup: 192.168.240.185
Hostname: ceadecldlx086.nprd.caixa

----------------------------------------------------
Observações: Disco NFS para aplicação em OKD4, cluster NPRD (api.nprd.caixa), namespace siavl-des. Liberar leitura e escrita para todos os 68 workers do cluster: 10.116.208.39 a 10.116.208.106 (ceadecldlx019 a ceadecldlx086). Seguir o mesmo padrão dos exports fs_sitch e fs_sisib do nprdnfs01.ad.caixa, já montados no OKD.


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 24/12/2026 03:10:00
Criado por	 P764458
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 A
ESTEIRAS

Conforme solicitado foi criado o compartilhamento. Segue abaixo os dados para acesso e em anexo evidência da criação

FQDN: hyperprd12.ad.caixa - 10.184.0.0/14
PATH: /fs_siavl_des

Att,
Hugo
CTIS\CESTI\ARMAZENAMENTO OPEN
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 24/12/2026 02:32:23
Criado por	 P930751
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Segue lista atualizada.

apl4-fzmfv-worker-242jw 10.184.16.154/14
apl4-fzmfv-worker-2dsbd 10.184.16.158/14
apl4-fzmfv-worker-2llg8 10.184.16.162/14
apl4-fzmfv-worker-2ss59 10.184.16.163/14
apl4-fzmfv-worker-4cgdf 10.184.16.111/14
apl4-fzmfv-worker-4cttv 10.184.20.237/14
apl4-fzmfv-worker-4flpb 10.184.16.210/14
apl4-fzmfv-worker-5x4vf 10.184.16.120/14
apl4-fzmfv-worker-66q25 10.184.16.125/14
apl4-fzmfv-worker-69d4g 10.184.16.116/14
apl4-fzmfv-worker-69nlt 10.184.16.143/14
apl4-fzmfv-worker-6f7fb 10.184.16.155/14
apl4-fzmfv-worker-6kkkw 10.184.16.118/14
apl4-fzmfv-worker-6m8rj 10.184.16.110/14
apl4-fzmfv-worker-72vfz 10.184.16.126/14
apl4-fzmfv-worker-74h4r 10.184.16.107/14
apl4-fzmfv-worker-7jpq9 10.184.16.104/14
apl4-fzmfv-worker-8hxmb 10.184.16.195/14
apl4-fzmfv-worker-8kp2w 10.184.16.119/14
apl4-fzmfv-worker-8x2t6 10.184.16.156/14
apl4-fzmfv-worker-98jwj 10.184.16.192/14
apl4-fzmfv-worker-992fx 10.184.16.197/14
apl4-fzmfv-worker-b9jms 10.184.16.149/14
apl4-fzmfv-worker-bfgqp 10.184.16.205/14
apl4-fzmfv-worker-bqpkd 10.184.16.134/14
apl4-fzmfv-worker-c5dd8 10.184.16.142/14
apl4-fzmfv-worker-cfr72 10.184.20.238/14
apl4-fzmfv-worker-cj8zl 10.184.16.123/14
apl4-fzmfv-worker-czj5s 10.184.16.141/14
apl4-fzmfv-worker-db6rv 10.184.16.139/14
apl4-fzmfv-worker-ds1-57/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-71/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-89/14 256 10.184.20.23
apl4-fzmfv-worker-ds1-98/14 256 10.184.16.19
apl4-fzmfv-worker-ds1-93/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-b4/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-c4/14 256 10.184.16.20
apl4-fzmfv-worker-ds1-c8/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-c9/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-d8/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-d3/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-l4/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-l5/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-m0/14 256 10.184.16.19
apl4-fzmfv-worker-ds1-n9/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-n2/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-r6/14 256 10.184.16.17
apl4-fzmfv-worker-ds1-s6/14 256 10.184.16.18
apl4-fzmfv-worker-ds1-s4/14 256 10.184.16.16
apl4-fzmfv-worker-ds1-v7/14 256 10.184.16.18
apl4-fzmfv-worker-dz2gb 10.184.16.209/14
apl4-fzmfv-worker-fh46s 10.184.16.133/14
apl4-fzmfv-worker-flkll 10.184.16.131/14
apl4-fzmfv-worker-fxnx5 10.184.20.240/14
apl4-fzmfv-worker-fxvlx 10.184.16.122/14
apl4-fzmfv-worker-g4hxb 10.184.16.169/14
apl4-fzmfv-worker-gkn8h 10.184.16.166/14
apl4-fzmfv-worker-h4ct6 10.184.16.109/14
apl4-fzmfv-worker-h8vnw 10.184.16.135/14
apl4-fzmfv-worker-hhbld 10.184.16.168/14
apl4-fzmfv-worker-hrt24 10.184.16.128/14
apl4-fzmfv-worker-j8cjk 10.184.16.132/14
apl4-fzmfv-worker-j95zd 10.184.16.144/14
apl4-fzmfv-worker-k76hw 10.184.16.150/14
apl4-fzmfv-worker-k7lvl 10.184.20.241/14
apl4-fzmfv-worker-kghs5 10.184.16.207/14
apl4-fzmfv-worker-kpt2s 10.184.20.242/14
apl4-fzmfv-worker-l64zk 10.184.16.152/14
apl4-fzmfv-worker-lnv8q 10.184.20.243/14
apl4-fzmfv-worker-lpf6r 10.184.16.105/14
apl4-fzmfv-worker-lwgg4 10.184.16.153/14
apl4-fzmfv-worker-m456z 10.184.16.124/14
apl4-fzmfv-worker-m4svt 10.184.16.160/14
apl4-fzmfv-worker-m5zxd 10.184.16.200/14
apl4-fzmfv-worker-mcmz9 10.184.16.199/14
apl4-fzmfv-worker-mgfld 10.184.16.113/14
apl4-fzmfv-worker-n7ctx 10.184.20.244/14
apl4-fzmfv-worker-nkpkn 10.184.16.170/14
apl4-fzmfv-worker-nxhzn 10.184.16.146/14
apl4-fzmfv-worker-nxmds 10.184.16.148/14
apl4-fzmfv-worker-p6686 10.184.20.245/14
apl4-fzmfv-worker-p6r5m 10.184.16.175/14
apl4-fzmfv-worker-p95gm 10.184.16.194/14
apl4-fzmfv-worker-pgncx 10.184.16.172/14
apl4-fzmfv-worker-ptwkw 10.184.16.127/14
apl4-fzmfv-worker-pwks9 10.184.16.206/14
apl4-fzmfv-worker-pwpwl 10.184.16.103/14
apl4-fzmfv-worker-pzszh 10.184.16.212/14
apl4-fzmfv-worker-qb94h 10.184.16.202/14
apl4-fzmfv-worker-qmxgt 10.184.16.106/14
apl4-fzmfv-worker-qrqjk 10.184.16.136/14
apl4-fzmfv-worker-rcnwg 10.184.16.151/16
apl4-fzmfv-worker-rhb4n 10.184.16.208/14
apl4-fzmfv-worker-rlht2 10.184.20.246/14
apl4-fzmfv-worker-rpktr 10.184.16.201/14
apl4-fzmfv-worker-rvzt9 10.184.16.137/14
apl4-fzmfv-worker-sscnw 10.184.16.147/14
apl4-fzmfv-worker-stqzq 10.184.16.129/14
apl4-fzmfv-worker-swf5t 10.184.16.130/14
apl4-fzmfv-worker-t9ppl 10.184.16.138/14
apl4-fzmfv-worker-v46r8 10.184.16.161/14
apl4-fzmfv-worker-vgbpr 10.184.16.211/14
apl4-fzmfv-worker-vjc62 10.184.16.108/14
apl4-fzmfv-worker-vwh8r 10.184.20.247/14
apl4-fzmfv-worker-w45lm 10.184.16.117/14
apl4-fzmfv-worker-w5mgc 10.184.16.213/14
apl4-fzmfv-worker-wcdvm 10.184.16.157/14
apl4-fzmfv-worker-wfwjw 10.184.20.248/14
apl4-fzmfv-worker-wmrb5 10.184.16.112/14
apl4-fzmfv-worker-wp7p6 10.184.16.140/14
apl4-fzmfv-worker-wqb7l 10.184.16.115/14
apl4-fzmfv-worker-wsrhv 10.184.16.196/14
apl4-fzmfv-worker-xhl7c 10.184.16.121/14
apl4-fzmfv-worker-xxmvg 10.184.16.145/14
apl4-fzmfv-worker-zbg6l 10.184.16.193/14
apl4-fzmfv-worker-zvjdt 10.184.16.167/14
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 24/12/2026 00:22:12
Criado por	 P543247
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Segue a lista de IPs de Backup do cluster OKD4 NPRD

192.168.230.209
192.168.230.210
192.168.240.201
192.168.235.248
192.168.236.12
192.168.236.13
192.168.236.14
192.168.236.15
192.168.236.16
192.168.236.17
192.168.236.18
192.168.236.20
192.168.236.23
192.168.236.28
192.168.236.30
192.168.236.35
192.168.236.34
192.168.236.39
192.168.236.47
192.168.229.250
192.168.230.116
192.168.230.137
192.168.230.187
192.168.231.31
192.168.234.186
192.168.236.143
192.168.236.144
192.168.236.145
192.168.236.146
192.168.236.147
192.168.236.148
192.168.236.149
192.168.236.150
192.168.236.151
192.168.236.152
192.168.236.153
192.168.236.154
192.168.236.200
192.168.236.155
192.168.236.156
192.168.236.157
192.168.236.158
192.168.236.159
192.168.236.160
192.168.236.168
192.168.236.161
192.168.236.162
192.168.236.163
192.168.236.164
192.168.236.165
192.168.236.166
192.168.236.167
192.168.236.168
192.168.236.170
192.168.236.171
192.168.236.172
192.168.236.173
192.168.251.90
192.168.251.91
192.168.251.92
192.168.251.93
192.168.251.94
192.168.251.95
192.168.251.96
192.168.251.97
192.168.251.98
192.168.251.99
192.168.231.135
192.168.240.182
192.168.240.183
192.168.240.184
192.168.240.185
192.168.240.186
192.168.240.187
192.168.240.188
192.168.240.189
192.168.240.190
192.168.240.191
192.168.240.192
192.168.240.193
192.168.240.194
192.168.240.195
192.168.240.196
192.168.240.197
192.168.240.198
192.168.240.199
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 23/12/2026 18:43:50
Criado por	 P642161
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento no prazo indicado pelo demandante. [CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 23/12/2026 18:13:12
Criado por	 P637135
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 À
CTIS/CESTI/Esteiras - Devops
Por gentileza informar quais são os IPs para inclusão dos 68 workers do cluster
Att,
CESTI53.
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 23/12/2026 18:04:49
Criado por	 C078614
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Solicitamos URGENTE  a análise, planejamento e deliberação junto a equipe CAIXA do atendimento dessa demanda
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 23/12/2026 18:04:23
Criado por	 C078614
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Solicitamos análise, planejamento e deliberação junto a equipe do atendimento
ID da Ordem de Trabalho	 WO0000082766533
Criado em	 23/12/2026 17:05:49
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quinta-feira, 24/12/2026 11:09:36
