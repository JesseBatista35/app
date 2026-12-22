NS=siacc-des
APP=dc/siacc-api-pix-des

oc create secret generic siacc-api-pix-mq-keystore \
  --from-file=siacc-api-pix.p12 -n $NS

oc set volume $APP -n $NS --add --name=siacc-api-pix-mq-keystore \
  --type=secret --secret-name=siacc-api-pix-mq-keystore \
  --mount-path=/deployments/siacc-api-pix.p12 \
  --sub-path=siacc-api-pix.p12 --read-only

oc rollout status $APP -n $NS
oc rsh -n $NS $APP ls -l /deployments/siacc-api-pix.p12
