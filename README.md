hostname; ip -4 -br a
ps -ef | grep '[j]boss.home.dir' | grep -oE 'standalone[a-z-]*\.xml|-Djboss\.home\.dir=[^ ]+' | sort -u
ls -l --time-style=long-iso /opt/jboss-eap/standalone/deployments/
grep -nE '<vault>|VAULT::|system-properties>|<management>' /opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
