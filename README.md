[p585600@cadsvitrlx100 ~]$ ssh-keygen -lf ~/.ssh/known_hosts | grep 26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW
[p585600@cadsvitrlx100 ~]$



     68                 <permgen size="512m" max-size="512m"/>
[root@sbrdeapllx0001 bin]# for g in sifec-intranet2 sifec-intranet3 sifec-intranet4 sifec-intranet5 sifec-internet; do
>   echo "== $g"
>   $C --command="/server-group=$g/jvm=*:read-resource" </dev/null | grep -E '"(heap-size|max-heap-size|max-permgen-size)"|Xmx'
> done
== sifec-intranet2
            "heap-size" => "4096m",
            "max-heap-size" => "4096m",
            "max-permgen-size" => "1024m",
== sifec-intranet3
            "heap-size" => "2048m",
            "max-heap-size" => "2048m",
            "max-permgen-size" => "512m",
== sifec-intranet4
            "heap-size" => "2048m",
            "max-heap-size" => "2048m",
            "max-permgen-size" => "1024m",
== sifec-intranet5
            "heap-size" => "4096m",
            "max-heap-size" => "4096m",
            "max-permgen-size" => "1024m",
== sifec-internet
            "heap-size" => "2048m",
            "max-heap-size" => "2048m",
            "max-permgen-size" => "512m",
[root@sbrdeapllx0001 bin]#
