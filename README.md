sudo -i

XML=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml

cat /opt/jboss-eap/version.txt
ls -l --time-style=long-iso $XML
ps -eo user:20,lstart,cmd | grep '[j]boss.home.dir' | cut -c1-60

echo "--- vault no XML"
grep -nE '<vault|</vault>|VAULT::|credential-store|<system-properties|</system-properties>|<management>' $XML | sed -E 's/MASK-[^"]+/MASK-***/g; s/(clear-text=")[^"]*/\1***/g'

echo "--- arquivos do vault"
find / \( -path /proc -o -path /sys -o -path /dev \) -prune -o \
  -type f \( -iname 'VAULT.dat' -o -iname '*vault*' -o -iname '*.jceks' -o -iname '*.keystore' \) -print 2>/dev/null \
  | grep -vE '/modules/|/usr/(lib|share)|\.(jar|pyc?|adoc|html)$' | xargs -r -d '\n' ls -l
