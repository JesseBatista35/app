D=/opt/open/jboss/7.0.0/domain/servers
LOG=$D/srjdeapllx156_sicnl_inter_8083/log
ls -lhL $LOG/

grep -c "Token is not active" $LOG/server.log*
grep -h "Token is not active" $LOG/server.log* | sort | tail -10
grep -nE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token signature" $LOG/server.log* | tail -20


date; date -u
chronyc tracking || ntpq -p

grep -c "Token is not active" $D/*/log/server.log
