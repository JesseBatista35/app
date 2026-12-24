
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# bash
[root@sbrdeapllx0001 bin]# H="/host=azure_teste_dr_sbrdeapllx067/server-config="
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# st() { $C --command="${H}$1:read-attribute(name=status)" </dev/null | awk -F'"' '$2=="result"{print $4}'; }
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# espera() {
>   for i in $(seq 1 40); do
>     s=$(st $1); echo "$(date +%T) $1 $s"
>     [ "$s" = "STARTED" ] && return 0
>     [ "$s" = "FAILED" ] && return 1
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
bash: --command=/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet3_node1_lx067:read-attribute(name=status): No such file or directory
14:17:37 sifec-intranet3_node1_lx067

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
[root@sbrdeapllx0001 bin]#
