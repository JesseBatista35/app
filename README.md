📚 LIBRARY SIACG-AGENDA-GDE-DES

No caixinhas ficam na library as variáveis da aplicação: banco, NFS, JVM, batch. As 19 que você já cadastrou continuam lá. Acrescente:

Nome	Valor
BATCH_HOME	/opt/batch/deploy
BATCH_LOG_DIR	/logs/siacg-agenda-gde
BATCH_PROFILE	des
JVM_HEAP_MIN	1024m
JVM_HEAP_MAX	2048m
JVM_METASPACE_MIN	256m
JVM_METASPACE_MAX	512m
VERSAO	$(Build.BuildNumber)
