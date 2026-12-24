2025-02-18T14:37:33.2880324Z ##[section]Starting: Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
2025-02-18T14:37:33.2883456Z ==============================================================================
2025-02-18T14:37:33.2883540Z Task         : Bash
2025-02-18T14:37:33.2883584Z Description  : Run a Bash script on macOS, Linux, or Windows
2025-02-18T14:37:33.2883646Z Version      : 3.227.0
2025-02-18T14:37:33.2883700Z Author       : Microsoft Corporation
2025-02-18T14:37:33.2883750Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2025-02-18T14:37:33.2883835Z ==============================================================================
2025-02-18T14:37:34.2825396Z Generating script.
2025-02-18T14:37:34.2836231Z ========================== Starting Command Output ===========================
2025-02-18T14:37:34.2843589Z [command]/bin/bash /opt/ads-agent/_work/_temp/5bc36bbf-0e4b-4974-96ab-0770bb3b406a.sh
2025-02-18T14:37:34.2895762Z + egrep -q '^(okd4|ocp)'
2025-02-18T14:37:34.2899365Z ++ SITE
2025-02-18T14:37:34.2901811Z /opt/ads-agent/_work/_temp/5bc36bbf-0e4b-4974-96ab-0770bb3b406a.sh: line 4: SITE: comando não encontrado
2025-02-18T14:37:34.2901975Z + echo ''
2025-02-18T14:37:34.2921485Z + build=sipar-inter-esteiras
2025-02-18T14:37:34.2921652Z + app=sipar-inter-des-esteiras
2025-02-18T14:37:34.2922281Z + oc tag build-images-ads/sipar-inter-esteiras:0.0.1-snapshot sipar-des/sipar-inter-des-esteiras:0.0.1-snapshot
2025-02-18T14:37:34.4582601Z error: "build-images-ads/sipar-inter-esteiras:0.0.1-snapshot" is not currently pointing to an image, cannot use it as the source of a tag
2025-02-18T14:37:34.4606531Z + '[' 1 -ne 0 ']'
2025-02-18T14:37:34.4606695Z + echo ''
2025-02-18T14:37:34.4606950Z + echo 'A imagem não foi encontrada no ImageStream de Build: build-images-ads/sipar-inter-esteiras:0.0.1-snapshot'
2025-02-18T14:37:34.4607192Z + echo 'Verifique se a imagem foi gerada corretamente durante a Build'
2025-02-18T14:37:34.4607313Z + exit 1
2025-02-18T14:37:34.4615516Z 
2025-02-18T14:37:34.4616336Z A imagem não foi encontrada no ImageStream de Build: build-images-ads/sipar-inter-esteiras:0.0.1-snapshot
2025-02-18T14:37:34.4616652Z Verifique se a imagem foi gerada corretamente durante a Build
2025-02-18T14:37:34.4657409Z ##[error]Bash exited with code '1'.
2025-02-18T14:37:34.4678852Z ##[section]Finishing: Executando Tag na Imagem do ambiente de build OKD3, OKD4 e OCP
