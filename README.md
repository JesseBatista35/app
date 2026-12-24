
^C
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# for i in 2 3 4 5; do
>   echo "sifec$i: $(curl -sk -m 20 -o /dev/null -w '%{http_code}' https://sifec$i.des.caixa/fec-web/)"
> done
sifec2: 000
sifec3: 000
sifec4: 000
sifec5: 000
[root@sbrdeapllx0001 bin]# cd /opt/jboss/jboss-eap/bin
[root@sbrdeapllx0001 bin]# C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
[root@sbrdeapllx0001 bin]# H="/host=azure_teste_dr_sbrdeapllx067/server-config="
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# st() { $C --command="${H}$1:read-attribute(name=status)" </dev/null | awk -F'"' '$2=="result"{print $4}'; }
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# espera() {
>   for i in $(seq 1 40); do
>     s=$(st $1); echo "$(date +%T) $1 $s"
>     [ "$s" = "STARTED" ] && return 0
>     [ "$s" = "FAILED" ] && return 1
>     [ -z "$s" ] && { echo "CLI sem resposta"; return 1; }
>     sleep 30
>   done
>   return 1
> }
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# if espera sifec-intranet3_node1_lx067; then
>   for n in sifec-intranet2_node1_lx0067 sifec-intranet4_lx067 sifec-intranet5_lx0067; do
>     echo "=== Iniciando $n"
>     $C --command="${H}$n:start" </dev/null
>     espera $n || { echo "PAROU em $n"; break; }
>   done
> else
>   echo "PAROU: sifec-intranet3 nao chegou em STARTED"
> fi
14:18:50 sifec-intranet3_node1_lx067 STARTING
14:19:21 sifec-intranet3_node1_lx067 STARTING
14:19:52 sifec-intranet3_node1_lx067 STARTING
14:20:22 sifec-intranet3_node1_lx067 STARTING
14:20:53 sifec-intranet3_node1_lx067 STARTING
14:21:24 sifec-intranet3_node1_lx067 STARTING
14:21:54 sifec-intranet3_node1_lx067 STARTING
14:22:25 sifec-intranet3_node1_lx067 STARTING
14:22:56 sifec-intranet3_node1_lx067 STARTING
14:23:27 sifec-intranet3_node1_lx067 STARTING
14:23:57 sifec-intranet3_node1_lx067 STARTING
14:24:28 sifec-intranet3_node1_lx067 STARTING
14:24:59 sifec-intranet3_node1_lx067 STARTING
14:25:29 sifec-intranet3_node1_lx067 STARTING
14:26:00 sifec-intranet3_node1_lx067 STARTING
14:26:31 sifec-intranet3_node1_lx067 STARTING
14:27:01 sifec-intranet3_node1_lx067 STARTING

