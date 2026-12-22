
-sh-4.2$ find /opt/jboss-eap/modules -path '*org/postgresql*' -type f
/opt/jboss-eap/modules/system/layers/base/org/postgresql/main/postgresql-42.7.8.jar
/opt/jboss-eap/modules/system/layers/base/org/postgresql/main/module.xml
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep "resource-root" /opt/jboss-eap/modules/system/layers/base/org/postgresql/main/module.xml
        <resource-root path="postgresql-42.7.8.jar"/>
-sh-4.2$
