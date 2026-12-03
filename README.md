2026-09-08T19:13:09.5483170Z ##[section]Starting: Logs da Aplicação
2026-09-08T19:13:09.5488706Z ==============================================================================
2026-09-08T19:13:09.5488831Z Task         : Bash
2026-09-08T19:13:09.5488944Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-09-08T19:13:09.5489010Z Version      : 3.227.0
2026-09-08T19:13:09.5489066Z Author       : Microsoft Corporation
2026-09-08T19:13:09.5489118Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-09-08T19:13:09.5489188Z ==============================================================================
2026-09-08T19:13:09.6948004Z Generating script.
2026-09-08T19:13:09.6962352Z ========================== Starting Command Output ===========================
2026-09-08T19:13:09.6970951Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/a911f643-71d7-4aba-b64d-9c256ad65a6b.sh
2026-09-08T19:13:09.7042127Z + shopt -s expand_aliases
2026-09-08T19:13:09.7042348Z + [[ -n okd4_nprd ]]
2026-09-08T19:13:09.7042535Z + [[ okd4_nprd =~ ocp ]]
2026-09-08T19:13:09.7046466Z + [[ -n okd4_nprd ]]
2026-09-08T19:13:09.7047339Z + [[ okd4_nprd =~ (okd4|openshift) ]]
2026-09-08T19:13:09.7047730Z + app=sisko-frontend-des
2026-09-08T19:13:09.7047905Z + oc version
2026-09-08T19:13:09.7889629Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-09-08T19:13:09.7890085Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-09-08T19:13:09.7890382Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-09-08T19:13:09.7936696Z ++ oc get pod -l name=sisko-frontend-des -n sisko-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-09-08T19:13:09.7938068Z ++ tac
2026-09-08T19:13:09.7939111Z ++ grep -v '^$'
2026-09-08T19:13:09.7939267Z ++ head -n1
2026-09-08T19:13:09.8732520Z + last_pod=sisko-frontend-des-87-xptgt
2026-09-08T19:13:09.8732826Z + echo 'Logs do POD: sisko-frontend-des-87-xptgt'
2026-09-08T19:13:09.8733039Z + oc logs sisko-frontend-des-87-xptgt -c sisko-frontend-des -n sisko-des
2026-09-08T19:13:09.8733241Z Logs do POD: sisko-frontend-des-87-xptgt
2026-09-08T19:13:09.9586680Z [08/Sep/2026:16:12:37 -0300] 127.0.0.1 - - - _ to: -: GET /stub_status HTTP/1.1 upstream_response_time - msec 1788894757.138 request_time 0.000 200 97 - NGINX-Prometheus-Exporter/v -
2026-09-08T19:13:09.9587103Z [08/Sep/2026:16:12:53 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1788894773.780 request_time 0.000 200 643 - kube-probe/1.25 -
2026-09-08T19:13:09.9587552Z [08/Sep/2026:16:13:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1788894783.779 request_time 0.000 200 643 - kube-probe/1.25 -
2026-09-08T19:13:09.9587913Z [08/Sep/2026:16:13:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1788894783.780 request_time 0.000 200 643 - kube-probe/1.25 -
2026-09-08T19:13:09.9678318Z ##[section]Finishing: Logs da Aplicação



[25/Nov/2026:14:10:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626603.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:11 -0300] 25.2.2.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626611.969 request_time 0.000 304 0 https://login.des.caixa/ Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0 10.116.4.153
[25/Nov/2026:14:10:13 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626613.779 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:13 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626613.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:23 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626623.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:23 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626623.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:33 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626633.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:33 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626633.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:43 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626643.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:43 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626643.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:53 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626653.779 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:53 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626653.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:11:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626663.780 request_time 0.000 200 643 - kube-probe/1.25 -




[25/Nov/2026:14:10:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626603.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:11 -0300] 25.2.2.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626611.969 request_time 0.000 304 0 https://login.des.caixa/ Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0 10.116.4.153
[25/Nov/2026:14:10:13 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626613.779 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:13 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626613.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:23 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626623.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:23 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626623.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:33 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626633.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:33 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626633.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:43 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626643.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:43 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626643.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:53 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626653.779 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:10:53 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626653.780 request_time 0.000 200 643 - kube-probe/1.25 -
[25/Nov/2026:14:11:03 -0300] 25.0.16.1 - - - _ to: -: GET / HTTP/1.1 upstream_response_time - msec 1795626663.780 request_time 0.000 200 643 - kube-probe/1.25 -



anno tem erro auqi noa
