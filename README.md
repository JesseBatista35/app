

Removing debug pod ...
-sh-4.2$ oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml | grep -i -A8 -E 'envFrom|SMALLRYE'
        - name: SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS
          valueFrom:
            secretKeyRef:
              key: SMALLRYE_CONFIG_SOURCE_FILE_LOCATIONS
              name: sipcs-auditoria-produz-des
        image: default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sipcs-auditoria-produz:20261201.2255-1.0.0.2-SNAPSHOT
        imagePullPolicy: Always
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /cartoes/cartao-credito/auditoria/produz/health/live
            port: 8080
-sh-4.2$ POD=$(oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -o name | head -1)
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get $POD -n sipcs-des -o jsonpath='{.spec.initContainers[*].name}{"\n"}'
secrets-agent-sidecar secrets-check
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
