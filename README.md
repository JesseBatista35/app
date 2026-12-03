2026-12-03T14:45:07.2253759Z ##[debug]Evaluating condition for step: 'Upload de App - Faixa Teste Fechado'
2026-12-03T14:45:07.2255168Z ##[debug]Evaluating: succeeded()
2026-12-03T14:45:07.2255621Z ##[debug]Evaluating succeeded:
2026-12-03T14:45:07.2257011Z ##[debug]=> True
2026-12-03T14:45:07.2257821Z ##[debug]Result: True
2026-12-03T14:45:07.2258531Z ##[section]Starting: Upload de App - Faixa Teste Fechado
2026-12-03T14:45:07.2267280Z ==============================================================================
2026-12-03T14:45:07.2267625Z Task         : Google Play - Release
2026-12-03T14:45:07.2267814Z Description  : Release an app to the Google Play Store
2026-12-03T14:45:07.2267968Z Version      : 4.226.0
2026-12-03T14:45:07.2268170Z Author       : Microsoft Corporation
2026-12-03T14:45:07.2268377Z Help         : https://marketplace.visualstudio.com/items?itemName=ms-vsclient.google-play
2026-12-03T14:45:07.2268655Z ==============================================================================
2026-12-03T14:45:07.2324488Z ##[debug]Using node path: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/externals/node10/bin/node
2026-12-03T14:45:07.4141550Z ##[debug]agent.TempDirectory=/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_temp
2026-12-03T14:45:07.4184065Z ##[debug]loading inputs and endpoints
2026-12-03T14:45:07.4184937Z ##[debug]loading INPUT_AUTHTYPE
2026-12-03T14:45:07.4188845Z ##[debug]loading INPUT_SERVICEACCOUNTKEY
2026-12-03T14:45:07.4189970Z ##[debug]loading INPUT_APPLICATIONID
2026-12-03T14:45:07.4190803Z ##[debug]loading INPUT_ACTION
2026-12-03T14:45:07.4191888Z ##[debug]loading INPUT_APKFILE
2026-12-03T14:45:07.4192628Z ##[debug]loading INPUT_SHOULDPICKOBBFILE
2026-12-03T14:45:07.4193774Z ##[debug]loading INPUT_TRACK
2026-12-03T14:45:07.4194735Z ##[debug]loading INPUT_SHOULDATTACHMETADATA
2026-12-03T14:45:07.4196249Z ##[debug]loading INPUT_CHANGELOGFILE
2026-12-03T14:45:07.4196854Z ##[debug]loading INPUT_LANGUAGECODE
2026-12-03T14:45:07.4197281Z ##[debug]loading INPUT_RELEASENOTESCONTAINLANGUAGETAGS
2026-12-03T14:45:07.4197812Z ##[debug]loading INPUT_METADATAROOTPATH
2026-12-03T14:45:07.4198288Z ##[debug]loading INPUT_CHANGEUPDATEPRIORITY
2026-12-03T14:45:07.4198691Z ##[debug]loading INPUT_UPDATEPRIORITY
2026-12-03T14:45:07.4199090Z ##[debug]loading INPUT_ROLLOUTTOUSERFRACTION
2026-12-03T14:45:07.4199500Z ##[debug]loading INPUT_USERFRACTION
2026-12-03T14:45:07.4199931Z ##[debug]loading INPUT_SHOULDUPLOADMAPPINGFILE
2026-12-03T14:45:07.4200388Z ##[debug]loading INPUT_SHOULDUPLOADNATIVEDEBUGSYMBOLS
2026-12-03T14:45:07.4200824Z ##[debug]loading INPUT_CHANGESNOTSENTFORREVIEW
2026-12-03T14:45:07.4201242Z ##[debug]loading INPUT_RESCUECHANGESNOTSENTFORREVIEW
2026-12-03T14:45:07.4201664Z ##[debug]loading INPUT_VERSIONCODEFILTERTYPE
2026-12-03T14:45:07.4202055Z ##[debug]loading INPUT_ISDRAFTRELEASE
2026-12-03T14:45:07.4202522Z ##[debug]loading ENDPOINT_AUTH_SYSTEMVSSCONNECTION
2026-12-03T14:45:07.4203073Z ##[debug]loading ENDPOINT_AUTH_SCHEME_SYSTEMVSSCONNECTION
2026-12-03T14:45:07.4203583Z ##[debug]loading ENDPOINT_AUTH_PARAMETER_SYSTEMVSSCONNECTION_ACCESSTOKEN
2026-12-03T14:45:07.4208348Z ##[debug]loading SECRET_KEYSTOREPASS
2026-12-03T14:45:07.4208846Z ##[debug]loading SECRET_BT_SECRETS_PATH
2026-12-03T14:45:07.4209247Z ##[debug]loading SECRET_GITTOKEN
2026-12-03T14:45:07.4209650Z ##[debug]loading SECRET_FORTIFY_PASS
2026-12-03T14:45:07.4210084Z ##[debug]loading SECRET_AZPAT
2026-12-03T14:45:07.4210876Z ##[debug]loading SECRET_APIJSONGOOGLE
2026-12-03T14:45:07.4211329Z ##[debug]loading SECRET_FIREBASE_TOKEN
2026-12-03T14:45:07.4211971Z ##[debug]loading SECRET_TOKEN_CRQ
2026-12-03T14:45:07.4212376Z ##[debug]loading SECRET_FORTIFY_APITOKEN
2026-12-03T14:45:07.4212789Z ##[debug]loading SECRET_OKD_TOKEN_KAFKA
2026-12-03T14:45:07.4213491Z ##[debug]loaded 35
2026-12-03T14:45:07.4217917Z ##[debug]Agent.ProxyUrl=undefined
2026-12-03T14:45:07.4218399Z ##[debug]Agent.CAInfo=undefined
2026-12-03T14:45:07.4218898Z ##[debug]Agent.ClientCert=undefined
2026-12-03T14:45:07.4219331Z ##[debug]Agent.SkipCertValidation=True
2026-12-03T14:45:09.4536258Z ##[debug]check path : /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0/task.json
2026-12-03T14:45:09.4544649Z ##[debug]adding resource file: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0/task.json
2026-12-03T14:45:09.4545465Z ##[debug]system.culture=en-US
2026-12-03T14:45:09.4569535Z ##[debug]Prepare task inputs.
2026-12-03T14:45:09.4569956Z ##[debug]authType=JsonFile
2026-12-03T14:45:09.4570748Z ##[debug]serviceAccountKey=***
2026-12-03T14:45:09.4571248Z ##[debug]check path : ***
2026-12-03T14:45:09.4596714Z ##[debug]action=SingleApk
2026-12-03T14:45:09.4597071Z ##[debug]Action: SingleApk
2026-12-03T14:45:09.4597455Z ##[debug]applicationId=br.gov.caixa.ecobrancamobile
2026-12-03T14:45:09.4597855Z ##[debug]Application identifier: br.gov.caixa.ecobrancamobile
2026-12-03T14:45:09.4598329Z ##[debug]Bundles: 
2026-12-03T14:45:09.4599115Z ##[debug]apkFile=/opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk
2026-12-03T14:45:09.4622119Z ##[debug]APKs: /opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk
2026-12-03T14:45:09.4622748Z ##[debug]shouldPickObbFile=false
2026-12-03T14:45:09.4623442Z ##[debug]track=alpha
2026-12-03T14:45:09.4624047Z ##[debug]shouldAttachMetadata=false
2026-12-03T14:45:09.4624800Z ##[debug]changelogFile=/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a
2026-12-03T14:45:09.4625276Z ##[debug]languageCode=pt-BR
2026-12-03T14:45:09.4625647Z ##[debug]releaseNotesContainLanguageTags=false
2026-12-03T14:45:09.4626141Z ##[debug]changeUpdatePriority=false
2026-12-03T14:45:09.4626664Z ##[debug]rolloutToUserFraction=false
2026-12-03T14:45:09.4627138Z ##[debug]shouldUploadMappingFile=false
2026-12-03T14:45:09.4627488Z ##[debug]mappingFilePath=undefined
2026-12-03T14:45:09.4627846Z ##[debug]shouldUploadNativeDebugSymbols=false
2026-12-03T14:45:09.4628282Z ##[debug]nativeDebugSymbolsFile=undefined
2026-12-03T14:45:09.4628760Z ##[debug]changesNotSentForReview=true
2026-12-03T14:45:09.4629225Z ##[debug]changesNotSentForReview: true
2026-12-03T14:45:09.4629863Z ##[debug]rescueChangesNotSentForReview=true
2026-12-03T14:45:09.4630351Z ##[debug]rescueChangesNotSentForReview: true
2026-12-03T14:45:09.4630811Z ##[debug]releaseName=undefined
2026-12-03T14:45:09.4631229Z ##[debug]versionCodeFilterType=all
2026-12-03T14:45:09.4632840Z ##[debug]Checking if unused input bundleFile is set...
2026-12-03T14:45:09.4633303Z ##[debug]bundleFile=undefined
2026-12-03T14:45:09.4633644Z ##[debug]Checking if unused input bundleFiles is set...
2026-12-03T14:45:09.4634006Z ##[debug]bundleFiles=undefined
2026-12-03T14:45:09.4634334Z ##[debug]Checking if unused input apkFiles is set...
2026-12-03T14:45:09.4634661Z ##[debug]apkFiles=undefined
2026-12-03T14:45:09.4634982Z ##[debug]Updating Global Parameters
2026-12-03T14:45:09.4635434Z ##[debug]SETTING packageName TO "br.gov.caixa.ecobrancamobile"
2026-12-03T14:45:09.4635881Z ##[debug]Global Params set to {"auth":null,"params":{"packageName":"br.gov.caixa.ecobrancamobile"}}
2026-12-03T14:45:09.4636266Z ##[debug]Initializing JWT.
2026-12-03T14:45:09.4636644Z ##[debug]Initializing Google Play publisher API.
2026-12-03T14:45:09.4636982Z ##[debug]Authorize JWT.
2026-12-03T14:45:09.7343664Z ##[debug]Processed: ##vso[task.setsecret]***
2026-12-03T14:45:09.7373718Z Authenticated with Google Play and getting new edit
2026-12-03T14:45:09.7375336Z ##[debug]Creating a new edit transaction in Google Play.
2026-12-03T14:45:09.7375984Z ##[debug]Creating a new edit
2026-12-03T14:45:09.7376535Z ##[debug]Additional Parameters: {"packageName":"br.gov.caixa.ecobrancamobile"}
2026-12-03T14:45:10.8515240Z ##[debug]Updating Global Parameters
2026-12-03T14:45:10.8547404Z ##[debug]SETTING editId TO "00938779943502155356"
2026-12-03T14:45:10.8557252Z ##[debug]Global Params set to {"auth":{"_events":{},"_eventsCount":0,"transporter":{},"credentials":{"access_token":"***","token_type":"Bearer","expiry_date":1796312708000,"refresh_token":"jwt-placeholder"},"eagerRefreshThresholdMillis":300000,"forceRefreshOnFailure":false,"certificateCache":{},"certificateExpiry":null,"certificateCacheFormat":"PEM","refreshTokenPromises":{},"email":"integracao-continua-geceq-599@api-6332033116394374004-556229.iam.gserviceaccount.com","keyFile":null,"key":"-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQC3ij4BtpbW4yP1\nEWT7EFQZWSfIKvxqdlBgfWSm8S6dvlEzSF5CTzbzHG2yVBxazUux6g/2vHf/pNsH\nIDW9H6ueqKPgQmliKgborSZIJ7NkTFlza4awopcVq1troF80NhO4hjf9kYKzicB1\nQFEnpMwTMeM35RPGkkpcHrL4NpUXlbKd15Nce5Is02XJ6tGbA1lenR8Juov2nsLI\nHAgNLNGIovIfje322NzIjzxCVxmzXId8FI231MlRgN+fPYbxpSutG3UAwdlxMKZ3\nmEuEkIZ4vIhN6db3coZE70Ms5bu4mtB7Gav5te4t8KX0wxHhMR0l0uth7V5LGHwQ\ndDuV0/kfAgMBAAECggEAA9X4y8e0Hqjqmcw+RFz9VPZJtY49w5UrbYjRWgfVBejy\nANS0sPAU4ZR+L77q73Q2Q8afhMmVkcXb6f82AE4xeQRklbhC7uaanwbss49Y2XIb\nCyV70CSQbHHYsZwiwTrsGJbS2WgkHM/L3Od2NWeP+Eq6SUhurF9m/HE2ePzdtXtw\ntkhp5P0JiP7SngjXxiSO9IuvKrp00T6nKDlUBp9BBF7gEl3xyr1iCUdcdGYNosOF\nMyo+bJtz9fMmu8mMjW2KqO+hYsD3MNPQARAVL9/qxqv+mIRVgVkGcauHyDsowzuB\nMKKZi7ucKIuuYoXMCZLMVGS5wvSL22n1hCuL55Ef+QKBgQDa4+rvkjx8zl9zcBu4\nawP2Nko1+c+2UGBrxWiajWCkX8P1aUeqGR2LTNpuWREjIzqhJxW8QkVxsahNSDdU\ncT4SfTD7b0wP1RVef/553y918K/WX7p8oKenKgPPe5qpnDoCl+2QMwc9TKjWBlBL\nxXEOq6To4vGIQ0IxAdkjHlpCMwKBgQDWqBUaZpNXxu3h3g2PoHQPpy0livjv/y9/\nx3w+WH6tcqgz/bttC23LOQfnMEPmleW4+PRNt791RG14jus4HPNi/QXj2KsQ/A0r\nhLMBMMrLY/UIT3OxvwyznOMUydnuVqSif7cCO3hSRq0g8tZ6N6FMHuWF835k9Z3s\nNXiA/Ru5ZQKBgGKpgOfjXmhTDSsXSSdi9TIxXlnd9AYVTKDHJlMjjoAIumcPwUGm\neG6lgX9jnhncczzYRS/KH0sT7OyItIfXU0c6Lq3miL5KKYui3a1JMDdU+a0DESfD\nsk3i3jzTVe9Ff9BTcr0ggw7aUu/FgMPmhwM50uc2A/CLgHZeguUVdVGJAoGAWxFc\nQqMaB7dh3N10K2cLVki6op7fFhLReAiN8XVh6Pwn2EbhaVXb8sfzTmXvqLgXie40\n13QJShsJxof7ywadS3XFNfEKQl5sx/W4a9zjbH6vyiLLFrHTFbCNtpgcWT1xA2/j\nmJLabS2G7d+YlqlbSQwinD29dd+ubDQTN8YqKPECgYARPTSQO5GqejP/1lZ5LhS0\nVrylnl4FrEdQSgm47JVHqf5z2Tjlf//wo4/sW22xEaASkYfbJ4cAVrw1+9WiYBST\nsoSrRXHTKAH0zsk6fT991JaGhxB2EpC+lLUAG5e3SRzxvg2iEPqLj7K4W8SS1avO\n4ZOjnuVlewaXgm2F+9vXQQ==\n-----END PRIVATE KEY-----\n","scopes":["https://www.googleapis.com/auth/androidpublisher"],"subject":null,"gtoken":{"keyFile":null,"key":"-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQC3ij4BtpbW4yP1\nEWT7EFQZWSfIKvxqdlBgfWSm8S6dvlEzSF5CTzbzHG2yVBxazUux6g/2vHf/pNsH\nIDW9H6ueqKPgQmliKgborSZIJ7NkTFlza4awopcVq1troF80NhO4hjf9kYKzicB1\nQFEnpMwTMeM35RPGkkpcHrL4NpUXlbKd15Nce5Is02XJ6tGbA1lenR8Juov2nsLI\nHAgNLNGIovIfje322NzIjzxCVxmzXId8FI231MlRgN+fPYbxpSutG3UAwdlxMKZ3\nmEuEkIZ4vIhN6db3coZE70Ms5bu4mtB7Gav5te4t8KX0wxHhMR0l0uth7V5LGHwQ\ndDuV0/kfAgMBAAECggEAA9X4y8e0Hqjqmcw+RFz9VPZJtY49w5UrbYjRWgfVBejy\nANS0sPAU4ZR+L77q73Q2Q8afhMmVkcXb6f82AE4xeQRklbhC7uaanwbss49Y2XIb\nCyV70CSQbHHYsZwiwTrsGJbS2WgkHM/L3Od2NWeP+Eq6SUhurF9m/HE2ePzdtXtw\ntkhp5P0JiP7SngjXxiSO9IuvKrp00T6nKDlUBp9BBF7gEl3xyr1iCUdcdGYNosOF\nMyo+bJtz9fMmu8mMjW2KqO+hYsD3MNPQARAVL9/qxqv+mIRVgVkGcauHyDsowzuB\nMKKZi7ucKIuuYoXMCZLMVGS5wvSL22n1hCuL55Ef+QKBgQDa4+rvkjx8zl9zcBu4\nawP2Nko1+c+2UGBrxWiajWCkX8P1aUeqGR2LTNpuWREjIzqhJxW8QkVxsahNSDdU\ncT4SfTD7b0wP1RVef/553y918K/WX7p8oKenKgPPe5qpnDoCl+2QMwc9TKjWBlBL\nxXEOq6To4vGIQ0IxAdkjHlpCMwKBgQDWqBUaZpNXxu3h3g2PoHQPpy0livjv/y9/\nx3w+WH6tcqgz/bttC23LOQfnMEPmleW4+PRNt791RG14jus4HPNi/QXj2KsQ/A0r\nhLMBMMrLY/UIT3OxvwyznOMUydnuVqSif7cCO3hSRq0g8tZ6N6FMHuWF835k9Z3s\nNXiA/Ru5ZQKBgGKpgOfjXmhTDSsXSSdi9TIxXlnd9AYVTKDHJlMjjoAIumcPwUGm\neG6lgX9jnhncczzYRS/KH0sT7OyItIfXU0c6Lq3miL5KKYui3a1JMDdU+a0DESfD\nsk3i3jzTVe9Ff9BTcr0ggw7aUu/FgMPmhwM50uc2A/CLgHZeguUVdVGJAoGAWxFc\nQqMaB7dh3N10K2cLVki6op7fFhLReAiN8XVh6Pwn2EbhaVXb8sfzTmXvqLgXie40\n13QJShsJxof7ywadS3XFNfEKQl5sx/W4a9zjbH6vyiLLFrHTFbCNtpgcWT1xA2/j\nmJLabS2G7d+YlqlbSQwinD29dd+ubDQTN8YqKPECgYARPTSQO5GqejP/1lZ5LhS0\nVrylnl4FrEdQSgm47JVHqf5z2Tjlf//wo4/sW22xEaASkYfbJ4cAVrw1+9WiYBST\nsoSrRXHTKAH0zsk6fT991JaGhxB2EpC+lLUAG5e3SRzxvg2iEPqLj7K4W8SS1avO\n4ZOjnuVlewaXgm2F+9vXQQ==\n-----END PRIVATE KEY-----\n","rawToken":{"access_token":"***","expires_in":3599,"token_type":"Bearer"},"iss":"integracao-continua-geceq-599@api-6332033116394374004-556229.iam.gserviceaccount.com","sub":null,"scope":"https://www.googleapis.com/auth/androidpublisher","expiresAt":1796312708000}},"params":{"packageName":"br.gov.caixa.ecobrancamobile","editId":"00938779943502155356"}}
2026-12-03T14:45:10.8562864Z ##[debug]Uploading 0 AAB(s).
2026-12-03T14:45:10.8563469Z ##[debug]Uploading 1 APK(s).
2026-12-03T14:45:10.8564142Z ##[debug]Uploading APK /opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk
2026-12-03T14:45:10.8565554Z ##[debug]Request Parameters: {"packageName":"br.gov.caixa.ecobrancamobile","media":{"body":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":null,"ended":false,"endEmitted":false,"reading":false,"sync":true,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":false,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":true,"_events":{},"_eventsCount":1,"path":"/opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":0,"closed":false},"mimeType":"application/vnd.android.package-archive"}}
2026-12-03T14:45:20.2545102Z ##[debug]Returned: {"config":{"params":{"uploadType":"media"},"url":"https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/br.gov.caixa.ecobrancamobile/edits/00938779943502155356/apks?uploadType=media","method":"POST","userAgentDirectives":[{"product":"google-api-nodejs-client","version":"5.1.0","comment":"gzip"}],"data":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":false,"ended":true,"endEmitted":true,"reading":false,"sync":false,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":true,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":false,"_events":{},"_eventsCount":2,"path":"/opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":11352498,"closed":true},"headers":{"x-goog-api-client":"gdcl/5.1.0 gl-node/10.23.3 auth/7.14.1","content-type":"application/vnd.android.package-archive","Accept-Encoding":"gzip","User-Agent":"google-api-nodejs-client/5.1.0 (gzip)","Authorization":"Bearer ***","Accept":"application/json"},"retry":true,"body":{"_readableState":{"objectMode":false,"highWaterMark":65536,"buffer":{"head":null,"tail":null,"length":0},"length":0,"pipes":null,"pipesCount":0,"flowing":false,"ended":true,"endEmitted":true,"reading":false,"sync":false,"needReadable":false,"emittedReadable":false,"readableListening":false,"resumeScheduled":false,"paused":true,"emitClose":false,"autoDestroy":false,"destroyed":true,"defaultEncoding":"utf8","awaitDrain":0,"readingMore":false,"decoder":null,"encoding":null},"readable":false,"_events":{},"_eventsCount":2,"path":"/opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk","fd":null,"flags":"r","mode":438,"end":null,"autoClose":true,"bytesRead":11352498,"closed":true},"responseType":"json","agent":{"_events":{},"_eventsCount":0,"timeout":null,"maxFreeSockets":1,"maxSockets":1,"maxTotalSockets":null,"sockets":{},"freeSockets":{},"requests":{},"options":{},"secureProxy":false,"proxy":{"protocol":"http:","slashes":true,"auth":null,"host":"proxyprd.caixa","port":80,"hostname":"proxyprd.caixa","hash":null,"search":null,"query":null,"href":"http://proxyprd.caixa:80/"}}},"data":{"versionCode":271564865,"binary":{"sha1":"85a6febee17da8a89f4a0b3252dd291091d1024b","sha256":"2475d4a20b946e11b760cef12c1772bf9eb41c83eb8671cc72b62a2b6257b261"}},"headers":{"alt-svc":"h3=\":443\"; ma=2592000,h3-29=\":443\"; ma=2592000","connection":"close","content-length":"187","content-type":"application/json; charset=UTF-8","date":"Thu, 03 Dec 2026 14:45:20 GMT","server":"UploadServer","vary":"Origin, X-Origin, Referer","x-guploader-uploadid":"AFy3sg043Yh-5XbJr5OZso2TwQ93h-1oojhwEDuT62XL5xsoIc1sGCgjONL1feHoen4U5pCjtMJ05PA"},"status":200,"statusText":"OK","request":{"responseURL":"https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/br.gov.caixa.ecobrancamobile/edits/00938779943502155356/apks?uploadType=media"}}
2026-12-03T14:45:20.2550443Z ##[debug]Uploaded /opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk with the version code 271564865
2026-12-03T14:45:20.2551043Z ##[debug]Uploading the common change log /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a to all versions
2026-12-03T14:45:20.2551741Z ##[debug]The change log path /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a either does not exist or points to a directory. Ignoring...
2026-12-03T14:45:20.2552198Z ##[debug]isDraftRelease=false
2026-12-03T14:45:20.2552441Z Updating track information...
2026-12-03T14:45:20.2552712Z ##[debug]Updating the track alpha.
2026-12-03T14:45:20.2553163Z ##[debug]New alpha track version codes: [271564865]
2026-12-03T14:45:20.2553514Z ##[debug]Updating track
2026-12-03T14:45:20.2553865Z ##[debug]User fraction is more than 100%AZP25 marking rollout "completed"
2026-12-03T14:45:20.2557098Z ##[warning]%AZP25 detected in ##vso command. In March 2021, the agent command parser will be updated to unescape this to %. To opt out of this behavior, set a job level variable DECODE_PERCENTS to false. Setting to true will force this behavior immediately. More information can be found at https://github.com/microsoft/azure-pipelines-agent/blob/master/docs/design/percentEncoding.md
2026-12-03T14:45:20.2558669Z ##[debug]Additional Parameters: {"packageName":"br.gov.caixa.ecobrancamobile","track":"alpha","requestBody":{"track":"alpha","releases":[{"versionCodes":["271564865"],"inAppUpdatePriority":0,"status":"completed"}]}}
2026-12-03T14:45:21.8797794Z ##[debug]Updated track info: {"track":"alpha","releases":[{"versionCodes":["271564865"],"status":"completed"}]}
2026-12-03T14:45:21.8799319Z ##[debug]Committing the edit transaction in Google Play.
2026-12-03T14:45:23.5053919Z ##[debug]Try to rescue commit enabled.
2026-12-03T14:45:23.5054658Z Try to rescue commit without sending changesNotSentForReview flag.
2026-12-03T14:45:24.6651962Z ##[debug]task result: Failed
2026-12-03T14:45:24.6653674Z ##[error]Error: Target SDK of artifact is too low: 271564865.
2026-12-03T14:45:24.6654750Z ##[debug]Processed: ##vso[task.issue type=error;]Error: Target SDK of artifact is too low: 271564865.
2026-12-03T14:45:24.6656737Z ##[debug]Processed: ##vso[task.complete result=Failed;]Error: Target SDK of artifact is too low: 271564865.
2026-12-03T14:45:24.6736784Z ##[section]Finishing: Upload de App - Faixa Teste Fechado
