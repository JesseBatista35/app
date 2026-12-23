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
/usr/bin/bash /opt/ads-agent/_work/_temp/16b1f27a-b55a-46d6-8fa0-6d15bccd13e9.sh
+ echo okd4_nprd
+ egrep -q '^(okd4|ocp)'
+ oc login api.produtos4.caixa:6443 --insecure-skip-tls-verify=true --token=***
error: The token provided is invalid or expired.

##[error]Bash exited with code '1'.
Finishing: Login Cluster

