Login Cluster

View raw log
Starting: Login Cluster
==============================================================================
Task         : Bash
Description  : Run a Bash script on macOS, Linux, or Windows
Version      : 3.227.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
==============================================================================
Generating script.
========================== Starting Command Output ===========================
/usr/bin/bash /opt/ads-agent/_work/_temp/ef4c2352-9236-4cc5-98ff-789adc2a3473.sh
+ echo okd4_nprd
+ egrep -q '^(okd4|ocp)'
+ oc login api.produtos4.caixa:6443 --insecure-skip-tls-verify=true --token=***
Finishing: Login Cluster


o backentd passou
