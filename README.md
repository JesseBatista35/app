grep -E "Xmx|<heap|<permgen" /opt/jboss/jboss-eap/dc/configuration/domain.xml | sort | uniq -c
for g in sifec-intranet2 sifec-intranet3 sifec-intranet4 sifec-intranet5 sifec-internet; do
  echo "== $g"
  $C --command="/server-group=$g/jvm=*:read-resource" </dev/null | grep -E '"(heap-size|max-heap-size|max-permgen-size)"|Xmx'
done


ssh-keygen -lf ~/.ssh/known_hosts | grep 26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW
