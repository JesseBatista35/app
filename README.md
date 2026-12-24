/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999 --command="/host=*/server-config=*:read-attribute(name=group)" | grep -c '"server-config"'
