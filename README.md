ps -ef | grep '[j]boss' | grep -oE 'standalone[a-z-]*\.xml|-Djboss\.(home|server\.base)\.dir=[^ ]+' | sort -u
find / -xdev \( -name 'VAULT.dat' -o -iname '*vault*.keystore' -o -iname '*vault*.jks' -o -iname '*vault*.jceks' \) -ls 2>/dev/null


CADDEAPLLX1713:
