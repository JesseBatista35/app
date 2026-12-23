D=/opt/jboss-eap/modules/security/WO0000082707146
ip -4 -br a
ls -la --time-style=long-iso $D
grep -rInE 'vault-option|KEYSTORE_|SALT|ITERATION|ENC_FILE_DIR' $D 2>/dev/null | sed -E 's/MASK-[^"<[:space:]]+/MASK-***/g'


hostname; ip -4 -br a
ls -l --time-style=long-iso /opt/jboss-eap/standalone/deployments/ | grep -iE 'trf|war|ear'


WO0000082707146

