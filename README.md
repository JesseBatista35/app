2026-12-23T13:18:00.4980572Z ##[section]Starting: Terraform apply
2026-12-23T13:18:00.4984733Z ==============================================================================
2026-12-23T13:18:00.4984825Z Task         : Bash
2026-12-23T13:18:00.4984880Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T13:18:00.4984974Z Version      : 3.227.0
2026-12-23T13:18:00.4985030Z Author       : Microsoft Corporation
2026-12-23T13:18:00.4985104Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T13:18:00.4985191Z ==============================================================================
2026-12-23T13:18:01.4165739Z Generating script.
2026-12-23T13:18:01.4184880Z ========================== Starting Command Output ===========================
2026-12-23T13:18:01.4197546Z [command]/bin/bash /opt/ads-agent/_work/_temp/2a5331e2-61b2-444a-a4b3-5bcf0b704c4f.sh
2026-12-23T13:18:02.4050754Z 
2026-12-23T13:18:02.4051440Z Error: Error acquiring the state lock
2026-12-23T13:18:02.4051546Z 
2026-12-23T13:18:02.4051813Z Error message: state blob is already locked
2026-12-23T13:18:02.4051966Z Lock Info:
2026-12-23T13:18:02.4052377Z   ID:        9eb40f24-c311-7456-551e-a51294886d1b
2026-12-23T13:18:02.4052942Z   Path:      esteiratfstate/sigec-comercial-web/app.tfstateenv:tqs
2026-12-23T13:18:02.4053130Z   Operation: OperationTypeApply
2026-12-23T13:18:02.4053305Z   Who:       sadscp01@cadsvaprlx068.intra.caixa.gov.br
2026-12-23T13:18:02.4053461Z   Version:   1.3.5
2026-12-23T13:18:02.4053677Z   Created:   2026-12-19 02:49:59.518138525 +0000 UTC
2026-12-23T13:18:02.4053844Z   Info:      
2026-12-23T13:18:02.4053893Z 
2026-12-23T13:18:02.4053937Z 
2026-12-23T13:18:02.4054110Z Terraform acquires a state lock to protect the state from being written
2026-12-23T13:18:02.4054306Z by multiple users at the same time. Please resolve the issue above and try
2026-12-23T13:18:02.4054553Z again. For most commands, you can disable locking with the "-lock=false"
2026-12-23T13:18:02.4055308Z flag, but this is not recommended.
2026-12-23T13:18:02.4109286Z grep: tfplan.json: Arquivo ou diretório não encontrado
2026-12-23T13:18:03.3674256Z 
2026-12-23T13:18:03.3675110Z Error: Error acquiring the state lock
2026-12-23T13:18:03.3675209Z 
2026-12-23T13:18:03.3675594Z Error message: state blob is already locked
2026-12-23T13:18:03.3675780Z Lock Info:
2026-12-23T13:18:03.3676203Z   ID:        9eb40f24-c311-7456-551e-a51294886d1b
2026-12-23T13:18:03.3676469Z   Path:      esteiratfstate/sigec-comercial-web/app.tfstateenv:tqs
2026-12-23T13:18:03.3676649Z   Operation: OperationTypeApply
2026-12-23T13:18:03.3676815Z   Who:       sadscp01@cadsvaprlx068.intra.caixa.gov.br
2026-12-23T13:18:03.3677011Z   Version:   1.3.5
2026-12-23T13:18:03.3677219Z   Created:   2026-12-19 02:49:59.518138525 +0000 UTC
2026-12-23T13:18:03.3677388Z   Info:      
2026-12-23T13:18:03.3677437Z 
2026-12-23T13:18:03.3677479Z 
2026-12-23T13:18:03.3677644Z Terraform acquires a state lock to protect the state from being written
2026-12-23T13:18:03.3677867Z by multiple users at the same time. Please resolve the issue above and try
2026-12-23T13:18:03.3678135Z again. For most commands, you can disable locking with the "-lock=false"
2026-12-23T13:18:03.3678300Z flag, but this is not recommended.
2026-12-23T13:18:03.3759547Z ##[error]Bash exited with code '1'.
2026-12-23T13:18:03.3760855Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-23T13:18:03.3762031Z ##[error]
Error: Error acquiring the state lock

Error message: state blob is already locked
Lock Info:
  ID:        9eb40f24-c311-7456-551e-a51294886d1b
  Path:      esteiratfstate/sigec-comercial-web/app.tfstateenv:tqs
  Operation: OperationTypeApply
  Who:       sadscp01@cadsvaprlx068.intra.caixa.gov.br
  Version:   1.3.5
  Created:   2026-12-19 02:49:59.518138525 +0000 UTC
  Info:      


Terraform acquires a state lock to protect the state from being written
by multiple users at the same time. Please resolve the issue above and try
again. For most commands, you can disable locking with the "-lock=false"
flag, but this is not recommended.

2026-12-23T13:18:03.3763634Z ##[error]grep: tfplan.json
2026-12-23T13:18:03.3764121Z ##[error]: Arquivo ou diretório não encontrado

2026-12-23T13:18:03.3765205Z ##[error]
Error: Error acquiring the state lock

Error message: state blob is already locked
Lock Info:
  ID:        9eb40f24-c311-7456-551e-a51294886d1b
  Path:      esteiratfstate/sigec-comercial-web/app.tfstateenv:tqs
  Operation: OperationTypeApply
  Who:       sadscp01@cadsvaprlx068.intra.caixa.gov.br
  Version:   1.3.5
  Created:   2026-12-19 02:49:59.518138525 +0000 UTC
  Info:      


Terraform acquires a state lock to protect the state from being written
by multiple users at the same time. Please resolve the issue above and try
again. For most commands, you can disable locking with the "-lock=false"
flag, but this is not recommended.

2026-12-23T13:18:03.3784070Z ##[section]Finishing: Terraform apply



rodie uma relase nova cnforme o kjuliano falou porem da esse erro



<img width="624" height="244" alt="image" src="https://github.com/user-attachments/assets/cb72c998-8ef2-42d9-8564-8277794f9e76" />

