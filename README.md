hostname; hostname -I      # caddeapllx2865 / 10.116.202.55
cd /opt/jboss-eap/standalone/deployments && ls -la

# o EAR tem mesmo o sirotcon dentro?
for e in *.ear; do echo "== $e"; unzip -l "$e" | grep -i sirotcon; done

# alguém depende do jar avulso?
grep -n -i sirotcon ../configuration/standalone*.xml
for e in *.ear *.war; do [ -f "$e" ] && unzip -p "$e" '*jboss-deployment-structure.xml' 2>/dev/null | grep -i sirotcon; done

# quem são as duas origens do conflito?
grep -n -A3 WFLYEE0047 ../log/server.log | tail -20
systemctl list-units --type=service | grep -i -E 'jboss|eap'
