find /opt/jboss-eap/modules -path '*org/postgresql*' -type f
grep "resource-root" /opt/jboss-eap/modules/system/layers/base/org/postgresql/main/module.xml
