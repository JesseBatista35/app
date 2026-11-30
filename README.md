# 1. criar o módulo com o jar que já está no servidor
mkdir -p /opt/jboss-eap/modules/com/oracle/ojdbc6/main
cp /opt/jboss-eap/standalone/deployments/ojdbc.jar /opt/jboss-eap/modules/com/oracle/ojdbc6/main/ojdbc6.jar
cat > /opt/jboss-eap/modules/com/oracle/ojdbc6/main/module.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.1" name="com.oracle.ojdbc6">
  <resources>
    <resource-root path="ojdbc6.jar"/>
  </resources>
  <dependencies>
    <module name="javax.api"/>
    <module name="javax.transaction.api"/>
  </dependencies>
</module>
EOF
chown -R jboss:jboss /opt/jboss-eap/modules/com

# 2. apontar o datasource para o módulo (com backup)
cd /opt/jboss-eap/standalone/configuration
cp standalone-full-ha.xml standalone-full-ha.xml.bkp-$(date +%H%M)
sed -i 's#<driver>ojdbc.jar</driver>#<driver>ojdbc6</driver>#' standalone-full-ha.xml
sed -i '/<driver name="h2"/,/<\/driver>/{/<\/driver>/a\          <driver name="ojdbc6" module="com.oracle.ojdbc6"><xa-datasource-class>oracle.jdbc.xa.client.OracleXADataSource</xa-datasource-class></driver>
}' standalone-full-ha.xml
grep -n "ojdbc" standalone-full-ha.xml

# 3. reiniciar
systemctl list-units | grep -i jboss
systemctl restart <nome-do-serviço>
