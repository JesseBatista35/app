
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc logs sipcs-auditoria-produz-des-72-dbkt8 -n sipcs-des -c sipcs-auditoria-produz-des --previous | grep -E 'SRCFG|Caused by|Listening|started in' | head
Caused by: java.lang.ExceptionInInitializerError
Caused by: io.smallrye.config.ConfigValidationException: Configuration validation failed:
        java.util.NoSuchElementException: SRCFG00011: Could not expand value SIPCS_KEYSTORE_ESTEIRA_MQ in property SIPCS_KEYSTORE_MQ_PASSWORD
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
