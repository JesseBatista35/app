grep -c "Token is not active" server.log
grep "Token is not active" server.log | tail -5
grep -nE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token signature" server.log | tail -20
