sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ P=$(oc get pods -l name=siico-infocorp-privadas-unidades-des --no-headers | awk '/Init/{print $1}')
-sh-4.2$ oc logs $P -c secrets-agent-sidecar
2026-12-24 13:45:17,917 INFO Getting secrets just once, POLLING_WAIT_BETWEEN_REQUESTS_MINUTES was not configured
2026-12-24 13:45:17,917 INFO (413710c0-ffa0-11f1-ae40-0a5819001796) APP VERSION: 2.1.0
2026-12-24 13:45:17,917 INFO (413710c0-ffa0-11f1-ae40-0a5819001796) Starting Execution...413710c0-ffa0-11f1-ae40-0a5819001796
2026-12-24 13:45:17,917 INFO (413710c0-ffa0-11f1-ae40-0a5819001796) You are using: <,> as List delimiter
2026-12-24 13:45:17,917 WARNING (413710c0-ffa0-11f1-ae40-0a5819001796) InsecureRequestWarning: Unverified HTTPS request is being made to host https://sicsn.caixa/BeyondTrust/api/public/v3'. Adding certificate verification isstrongly advised. See: https://urllib3.readthedocs.io/en/1.26.x/advanced-usage.html#ssl-warnings
2026-12-24 13:45:17,917 INFO (413710c0-ffa0-11f1-ae40-0a5819001796) Certificate was not configured
2026-12-24 13:45:17,921 DEBUG (413710c0-ffa0-11f1-ae40-0a5819001796) How long to wait for the server to connect and send data before giving up: connection timeout: 30 seconds, request timeout 30 seconds
2026-12-24 13:45:17,921 WARNING (413710c0-ffa0-11f1-ae40-0a5819001796) verify_ca=false is insecure, it instructs the caller to not verify the certificate authority when making API calls.
urllib3.exceptions.ResponseError: too many 400 error responses

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/usr/local/lib/python3.13/site-packages/requests/adapters.py", line 667, in send
    resp = conn.urlopen(
        method=request.method,
    ...<9 lines>...
        chunked=chunked,
    )
  File "/usr/local/lib/python3.13/site-packages/urllib3/connectionpool.py", line 942, in urlopen
    return self.urlopen(
           ~~~~~~~~~~~~^
        method,
        ^^^^^^^
    ...<13 lines>...
        **response_kw,
        ^^^^^^^^^^^^^^
    )
    ^
  File "/usr/local/lib/python3.13/site-packages/urllib3/connectionpool.py", line 942, in urlopen
    return self.urlopen(
           ~~~~~~~~~~~~^
        method,
        ^^^^^^^
    ...<13 lines>...
        **response_kw,
        ^^^^^^^^^^^^^^
    )
    ^
  File "/usr/local/lib/python3.13/site-packages/urllib3/connectionpool.py", line 942, in urlopen
    return self.urlopen(
           ~~~~~~~~~~~~^
        method,
        ^^^^^^^
    ...<13 lines>...
        **response_kw,
        ^^^^^^^^^^^^^^
    )
    ^
  File "/usr/local/lib/python3.13/site-packages/urllib3/connectionpool.py", line 932, in urlopen
    retries = retries.increment(method, url, response=response, _pool=self)
  File "/usr/local/lib/python3.13/site-packages/urllib3/util/retry.py", line 519, in increment
    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/usr/src/app/get_secrets_from_secret_safe.py", line 78, in main
    get_api_access_response = authentication_obj.get_api_access()
  File "/usr/local/lib/python3.13/site-packages/secrets_safe_library/authentication.py", line 159, in get_api_access
    oauth_response = self.oauth()
  File "/usr/local/lib/python3.13/site-packages/secrets_safe_library/authentication.py", line 125, in oauth
    response = self._req.post(
        endpoint_url,
    ...<3 lines>...
        timeout=(self._timeout_connection_seconds, self._timeout_request_seconds),
    )
  File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 637, in post
    return self.request("POST", url, data=data, json=json, **kwargs)
           ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 589, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/lib/python3.13/site-packages/requests/sessions.py", line 703, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/lib/python3.13/site-packages/requests/adapters.py", line 691, in send
    raise RetryError(e, request=request)
requests.exceptions.RetryError: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))
2026-12-24 13:45:19,235 ERROR (413710c0-ffa0-11f1-ae40-0a5819001796) There was an error in the execution: HTTPSConnectionPool(host='sicsn.caixa', port=443): Max retries exceeded with url: /BeyondTrust/api/public/v3/Auth/connect/token (Caused by ResponseError('too many 400 error responses'))
-sh-4.2$ oc logs $P -c secrets-check

ERRO: Nao foram encontrados arquivos com segredos no diretorio '/usr/src/app/secrets_files'.
-sh-4.2$ oc describe pod $P | grep -A12 "Last State"
E1224 10:53:57.522733   19931 describe.go:612] Unable to construct reference to '&core.Pod{TypeMeta:v1.TypeMeta{Kind:"", APIVersion:""}, ObjectMeta:v1.ObjectMeta{Name:"siico-infocorp-privadas-unidades-des-15-pzc69", GenerateName:"siico-infocorp-privadas-unidades-des-15-", Namespace:"siico-des", SelfLink:"", UID:"37059693-c6bc-4176-a287-b632f8e5bb4a", ResourceVersion:"2405752870", Generation:0, CreationTimestamp:v1.Time{Time:time.Time{wall:0x0, ext:63933716714, loc:(*time.Location)(0x49403c0)}}, DeletionTimestamp:(*v1.Time)(nil), DeletionGracePeriodSeconds:(*int64)(nil), Labels:map[string]string{"CGC_DES":"7390", "CGC_OPS":"7259", "app":"siico-infocorp-privadas-unidades-des", "deployment":"siico-infocorp-privadas-unidades-des-15", "deploymentconfig":"siico-infocorp-privadas-unidades-des", "name":"siico-infocorp-privadas-unidades-des"}, Annotations:map[string]string{"openshift.io/deployment.name":"siico-infocorp-privadas-unidades-des-15", "openshift.io/scc":"anyuid", "k8s.v1.cni.cncf.io/network-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.0.23.150\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "k8s.v1.cni.cncf.io/networks-status":"[{\n    \"name\": \"openshift-sdn\",\n    \"interface\": \"eth0\",\n    \"ips\": [\n        \"25.0.23.150\"\n    ],\n    \"default\": true,\n    \"dns\": {}\n}]", "openshift.io/deployment-config.latest-version":"15", "openshift.io/deployment-config.name":"siico-infocorp-privadas-unidades-des"}, OwnerReferences:[]v1.OwnerReference{v1.OwnerReference{APIVersion:"v1", Kind:"ReplicationController", Name:"siico-infocorp-privadas-unidades-des-15", UID:"c41cb62c-931f-4656-bbf4-f5fef3d00b1d", Controller:(*bool)(0xc421c3683a), BlockOwnerDeletion:(*bool)(0xc421c3683b)}}, Initializers:(*v1.Initializers)(nil), Finalizers:[]string(nil), ClusterName:""}, Spec:core.PodSpec{Volumes:[]core.Volume{core.Volume{Name:"secrets", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(0xc421c44cc0), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"script-bt-volume", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(0xc421c0d6c0), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(nil), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}, core.Volume{Name:"kube-api-access-6t6bf", VolumeSource:core.VolumeSource{HostPath:(*core.HostPathVolumeSource)(nil), EmptyDir:(*core.EmptyDirVolumeSource)(nil), GCEPersistentDisk:(*core.GCEPersistentDiskVolumeSource)(nil), AWSElasticBlockStore:(*core.AWSElasticBlockStoreVolumeSource)(nil), GitRepo:(*core.GitRepoVolumeSource)(nil), Secret:(*core.SecretVolumeSource)(nil), NFS:(*core.NFSVolumeSource)(nil), ISCSI:(*core.ISCSIVolumeSource)(nil), Glusterfs:(*core.GlusterfsVolumeSource)(nil), PersistentVolumeClaim:(*core.PersistentVolumeClaimVolumeSource)(nil), RBD:(*core.RBDVolumeSource)(nil), Quobyte:(*core.QuobyteVolumeSource)(nil), FlexVolume:(*core.FlexVolumeSource)(nil), Cinder:(*core.CinderVolumeSource)(nil), CephFS:(*core.CephFSVolumeSource)(nil), Flocker:(*core.FlockerVolumeSource)(nil), DownwardAPI:(*core.DownwardAPIVolumeSource)(nil), FC:(*core.FCVolumeSource)(nil), AzureFile:(*core.AzureFileVolumeSource)(nil), ConfigMap:(*core.ConfigMapVolumeSource)(nil), VsphereVolume:(*core.VsphereVirtualDiskVolumeSource)(nil), AzureDisk:(*core.AzureDiskVolumeSource)(nil), PhotonPersistentDisk:(*core.PhotonPersistentDiskVolumeSource)(nil), Projected:(*core.ProjectedVolumeSource)(0xc421c45400), PortworxVolume:(*core.PortworxVolumeSource)(nil), ScaleIO:(*core.ScaleIOVolumeSource)(nil), StorageOS:(*core.StorageOSVolumeSource)(nil)}}}, InitContainers:[]core.Container{core.Container{Name:"secrets-agent-sidecar", Image:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2", Command:[]string(nil), Args:[]string(nil), WorkingDir:"", Ports:[]core.ContainerPort(nil), EnvFrom:[]core.EnvFromSource(nil), Env:[]core.EnvVar{core.EnvVar{Name:"SECRETS_PATH", Value:"/usr/src/app/secrets_files", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"BT_API_URL", Value:"https://sicsn.caixa/BeyondTrust/api/public/v3", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"CLIENT_ID", Value:"", ValueFrom:(*core.EnvVarSource)(0xc421c44ee0)}, core.EnvVar{Name:"CLIENT_SECRET", Value:"", ValueFrom:(*core.EnvVarSource)(0xc421c44f00)}, core.EnvVar{Name:"BT_API_VERSION", Value:"3.1", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SECRETS_LIST", Value:"SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"BT_VERIFY_CA", Value:"False", ValueFrom:(*core.EnvVarSource)(nil)}}, Resources:core.ResourceRequirements{Limits:core.ResourceList{"memory":resource.Quantity{i:resource.int64Amount{value:419430400, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"", Format:"BinarySI"}}, Requests:core.ResourceList{"memory":resource.Quantity{i:resource.int64Amount{value:419430400, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"", Format:"BinarySI"}}}, VolumeMounts:[]core.VolumeMount{core.VolumeMount{Name:"secrets", ReadOnly:false, MountPath:"/usr/src/app/secrets_files", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"kube-api-access-6t6bf", ReadOnly:true, MountPath:"/var/run/secrets/kubernetes.io/serviceaccount", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}}, VolumeDevices:[]core.VolumeDevice(nil), LivenessProbe:(*core.Probe)(nil), ReadinessProbe:(*core.Probe)(nil), Lifecycle:(*core.Lifecycle)(nil), TerminationMessagePath:"/dev/termination-log", TerminationMessagePolicy:"File", ImagePullPolicy:"IfNotPresent", SecurityContext:(*core.SecurityContext)(0xc421c0dac0), Stdin:false, StdinOnce:false, TTY:false}, core.Container{Name:"secrets-check", Image:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552", Command:[]string{"/bin/bash", "/script/bt-check.sh"}, Args:[]string(nil), WorkingDir:"", Ports:[]core.ContainerPort(nil), EnvFrom:[]core.EnvFromSource(nil), Env:[]core.EnvVar{core.EnvVar{Name:"SECRETS_PATH", Value:"/usr/src/app/secrets_files", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SECRETS_LIST", Value:"SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2", ValueFrom:(*core.EnvVarSource)(nil)}}, Resources:core.ResourceRequirements{Limits:core.ResourceList(nil), Requests:core.ResourceList(nil)}, VolumeMounts:[]core.VolumeMount{core.VolumeMount{Name:"secrets", ReadOnly:false, MountPath:"/usr/src/app/secrets_files", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"script-bt-volume", ReadOnly:false, MountPath:"/script", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"kube-api-access-6t6bf", ReadOnly:true, MountPath:"/var/run/secrets/kubernetes.io/serviceaccount", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}}, VolumeDevices:[]core.VolumeDevice(nil), LivenessProbe:(*core.Probe)(nil), ReadinessProbe:(*core.Probe)(nil), Lifecycle:(*core.Lifecycle)(nil), TerminationMessagePath:"/dev/termination-log", TerminationMessagePolicy:"File", ImagePullPolicy:"IfNotPresent", SecurityContext:(*core.SecurityContext)(0xc421c0db00), Stdin:false, StdinOnce:false, TTY:false}}, Containers:[]core.Container{core.Container{Name:"siico-infocorp-privadas-unidades-des", Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siico-infocorp-privadas-unidades:0.0.0.6-SNAPSHOT", Command:[]string(nil), Args:[]string(nil), WorkingDir:"", Ports:[]core.ContainerPort{core.ContainerPort{Name:"", HostPort:0, ContainerPort:8080, Protocol:"TCP", HostIP:""}}, EnvFrom:[]core.EnvFromSource(nil), Env:[]core.EnvVar{core.EnvVar{Name:"TZ", Value:"America/Sao_Paulo", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"BEYONDTRUST_LOGGING_ENABLED", Value:"true", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"DB_DATABASE_001", Value:"RJKDB2DSD0", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"DB_SERVER_001", Value:"10.216.80.110:448", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"DB_TYPE", Value:"DB2", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"DB_USERID_001", Value:"SICODR01", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"ELASTIC_APM_ENVIRONMENT", Value:"des", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"ELASTIC_APM_GLOBAL_LABELS", Value:"deployment=siico-infocorp-privadas-unidades", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"ELASTIC_APM_SERVER_URL", Value:"http://apm-server-devops.produtos.caixa", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"ELASTIC_APM_SERVICE_NAME", Value:"siico-infocorp-privadas-unidades", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"LD_LIBRARY_PATH", Value:"/opt/app-root/app/clidriver/lib", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"LOGGING_DATABASE_ENABLED", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"LOGGING_REQUEST_ENABLED", Value:"false", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SIICO_API_KEY", Value:"", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SSO_SIICO_CLIENT_ID", Value:"cli-ser-ico", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SSO_SIICO_CLIENT_SECRET", Value:"", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"SSO_TOKEN_URL", Value:"https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token", ValueFrom:(*core.EnvVarSource)(nil)}, core.EnvVar{Name:"VAULT_LOCATION", Value:"/usr/src/app/secrets_files/SIICO_DES", ValueFrom:(*core.EnvVarSource)(nil)}}, Resources:core.ResourceRequirements{Limits:core.ResourceList{"cpu":resource.Quantity{i:resource.int64Amount{value:500, scale:-3}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"500m", Format:"DecimalSI"}, "memory":resource.Quantity{i:resource.int64Amount{value:2147483648, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"2Gi", Format:"BinarySI"}}, Requests:core.ResourceList{"cpu":resource.Quantity{i:resource.int64Amount{value:50, scale:-3}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"50m", Format:"DecimalSI"}, "memory":resource.Quantity{i:resource.int64Amount{value:268435456, scale:0}, d:resource.infDecAmount{Dec:(*inf.Dec)(nil)}, s:"", Format:"BinarySI"}}}, VolumeMounts:[]core.VolumeMount{core.VolumeMount{Name:"secrets", ReadOnly:false, MountPath:"/usr/src/app/secrets_files", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}, core.VolumeMount{Name:"kube-api-access-6t6bf", ReadOnly:true, MountPath:"/var/run/secrets/kubernetes.io/serviceaccount", SubPath:"", MountPropagation:(*core.MountPropagationMode)(nil)}}, VolumeDevices:[]core.VolumeDevice(nil), LivenessProbe:(*core.Probe)(0xc421c48510), ReadinessProbe:(*core.Probe)(0xc421c48570), Lifecycle:(*core.Lifecycle)(nil), TerminationMessagePath:"/dev/termination-log", TerminationMessagePolicy:"File", ImagePullPolicy:"Always", SecurityContext:(*core.SecurityContext)(0xc421c0db40), Stdin:false, StdinOnce:false, TTY:false}}, RestartPolicy:"Always", TerminationGracePeriodSeconds:(*int64)(0xc421c37878), ActiveDeadlineSeconds:(*int64)(nil), DNSPolicy:"ClusterFirst", NodeSelector:map[string]string(nil), ServiceAccountName:"default", AutomountServiceAccountToken:(*bool)(nil), NodeName:"ceadecldlx047.nprd.caixa", SecurityContext:(*core.PodSecurityContext)(0xc420877f10), ImagePullSecrets:[]core.LocalObjectReference{core.LocalObjectReference{Name:"registry-secret"}}, Hostname:"", Subdomain:"", Affinity:(*core.Affinity)(nil), SchedulerName:"default-scheduler", Tolerations:[]core.Toleration{core.Toleration{Key:"node.kubernetes.io/not-ready", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc421c37930)}, core.Toleration{Key:"node.kubernetes.io/unreachable", Operator:"Exists", Value:"", Effect:"NoExecute", TolerationSeconds:(*int64)(0xc421c37950)}, core.Toleration{Key:"node.kubernetes.io/memory-pressure", Operator:"Exists", Value:"", Effect:"NoSchedule", TolerationSeconds:(*int64)(nil)}}, HostAliases:[]core.HostAlias(nil), PriorityClassName:"", Priority:(*int32)(0xc421c37978), DNSConfig:(*core.PodDNSConfig)(nil), ReadinessGates:[]core.PodReadinessGate(nil)}, Status:core.PodStatus{Phase:"Pending", Conditions:[]core.PodCondition{core.PodCondition{Type:"Initialized", Status:"False", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933716714, loc:(*time.Location)(0x49403c0)}}, Reason:"ContainersNotInitialized", Message:"containers with incomplete status: [secrets-check]"}, core.PodCondition{Type:"Ready", Status:"False", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933716714, loc:(*time.Location)(0x49403c0)}}, Reason:"ContainersNotReady", Message:"containers with unready status: [siico-infocorp-privadas-unidades-des]"}, core.PodCondition{Type:"ContainersReady", Status:"False", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933716714, loc:(*time.Location)(0x49403c0)}}, Reason:"ContainersNotReady", Message:"containers with unready status: [siico-infocorp-privadas-unidades-des]"}, core.PodCondition{Type:"PodScheduled", Status:"True", LastProbeTime:v1.Time{Time:time.Time{wall:0x0, ext:0, loc:(*time.Location)(nil)}}, LastTransitionTime:v1.Time{Time:time.Time{wall:0x0, ext:63933716714, loc:(*time.Location)(0x49403c0)}}, Reason:"", Message:""}}, Message:"", Reason:"", NominatedNodeName:"", HostIP:"10.116.208.67", PodIP:"25.0.23.150", StartTime:(*v1.Time)(0xc421c45320), QOSClass:"Burstable", InitContainerStatuses:[]core.ContainerStatus{core.ContainerStatus{Name:"secrets-agent-sidecar", State:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(0xc420877e30)}, LastTerminationState:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, Ready:true, RestartCount:0, Image:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2", ImageID:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent@sha256:7b923d384a51e0055063443839ed66a11d4980a96e85285c62500c314b01c813", ContainerID:"cri-o://0501c4cee4a4057846f5e785cb1d6b589f7cc5c0437c3ce32f865f5f81cf8d24"}, core.ContainerStatus{Name:"secrets-check", State:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(0xc421c45380), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, LastTerminationState:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(0xc420877ea0)}, Ready:false, RestartCount:6, Image:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi:9.3-1552", ImageID:"default-route-openshift-image-registry.apps.produtos4.caixa/openshift/ubi@sha256:f5983f7c7878cc9b26a3962be7756e3c810e9831b0b9f9613e6f6b445f884e74", ContainerID:"cri-o://e9b78e42486c8992cc87ff682436bd3a7b6de419c6eca7729d785c58f79df447"}}, ContainerStatuses:[]core.ContainerStatus{core.ContainerStatus{Name:"siico-infocorp-privadas-unidades-des", State:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(0xc421c453c0), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, LastTerminationState:core.ContainerState{Waiting:(*core.ContainerStateWaiting)(nil), Running:(*core.ContainerStateRunning)(nil), Terminated:(*core.ContainerStateTerminated)(nil)}, Ready:false, RestartCount:0, Image:"default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siico-infocorp-privadas-unidades:0.0.0.6-SNAPSHOT", ImageID:"", ContainerID:""}}}}': selfLink was empty, can't make reference
    Last State:     Terminated
      Reason:       Error
      Exit Code:    4
      Started:      Thu, 24 Dec 2026 10:50:58 -0300
      Finished:     Thu, 24 Dec 2026 10:50:58 -0300
    Ready:          False
    Restart Count:  6
    Environment:
      SECRETS_PATH:  /usr/src/app/secrets_files
      SECRETS_LIST:  SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
    Mounts:
      /script from script-bt-volume (rw)
      /usr/src/app/secrets_files from secrets (rw)
-sh-4.2$
-sh-4.2$
-sh-4.2$ for m in unidades basicas empregados produtos; do
>   D=siico-infocorp-privadas-$m-des
>   echo "== $m"
>   oc get secret bt-client-secret-$D -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
>   oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_ID}' | md5sum
>   oc get secret bt-client-secret-$D -o jsonpath='{.data.BT_CLIENT_SECRET}' | md5sum
>   oc describe dc $D | grep -E "SECRETS_LIST|BT_API_URL" | sort -u
> done
== unidades
2026-01-12T14:34:50Z
35b2bb980276b787433219043d0c8943  -
f1684f2387d6762ddd0b56d138275265  -
      BT_API_URL:       https://sicsn.caixa/BeyondTrust/api/public/v3
      SECRETS_LIST:     SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
== basicas
2026-01-08T13:37:48Z
cd746432931afa7ddac77f6ae2e7ab22  -
27deec120a88f14b446acc23b26fe094  -
      BT_API_URL:       https://sicsn.caixa/BeyondTrust/api/public/v3
      SECRETS_LIST:     SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
== empregados
2026-01-08T13:55:46Z
cd746432931afa7ddac77f6ae2e7ab22  -
27deec120a88f14b446acc23b26fe094  -
      BT_API_URL:       https://sicsn.caixa/BeyondTrust/api/public/v3
      SECRETS_LIST:     SIICO_DES/CLISERICO_SSO_INTRA,SIICO_DES/SIICO_BT_APIKEY,SIICO_DES/SICODR01_DB2
== produtos
2025-12-30T19:04:30Z
d41d8cd98f00b204e9800998ecf8427e  -
d41d8cd98f00b204e9800998ecf8427e  -
      BT_API_URL:               https://sicsn.caixa/BeyondTrust/api/public/v3
-sh-4.2$
