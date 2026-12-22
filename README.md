
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ NS=siacc-des
-sh-4.2$ APP=dc/siacc-api-pix-des
-sh-4.2$
-sh-4.2$ oc create secret generic siacc-api-pix-mq-keystore \
>   --from-file=siacc-api-pix.p12 -n $NS
error: error reading siacc-api-pix.p12: no such file or directory
-sh-4.2$
-sh-4.2$ oc set volume $APP -n $NS --add --name=siacc-api-pix-mq-keystore \
>   --type=secret --secret-name=siacc-api-pix-mq-keystore \
>   --mount-path=/deployments/siacc-api-pix.p12 \
>   --sub-path=siacc-api-pix.p12 --read-only
deploymentconfig.apps.openshift.io/siacc-api-pix-des volume updated
-sh-4.2$
-sh-4.2$ oc rollout status $APP -n $NS
replication controller "siacc-api-pix-des-250" successfully rolled out
-sh-4.2$ oc rsh -n $NS $APP ls -l /deployments/siacc-api-pix.p12
ls: cannot access '/deployments/siacc-api-pix.p12': No such file or directory
command terminated with exit code 2
-sh-4.2$
