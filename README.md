
O que você deseja?*:	Suporte ao ambiente de aplicação nas esteiras DevOps
Qual o nome do Sistema?*:	SIMIL-Batch
Qual o ambiente*:	TQS
Selecione a sua Comunidade*:	Habitação
Formas de contato*:	Jardiano Silva(F945155)
Descrição da necessidade*:	Bom dia, gostaria de solicitar a correção do problema no step "Terraform Apply" na release do projeto simil-batch tanto para para o ambiente de TQS.

Mensagem de erro:

Bash exited with code '1'.
Bash wrote one or more lines to the standard error stream.
Error: Invalid index
  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config["default_satellite_user"]}'|\" /etc/hammer/cli.modules.d/foreman.yml",
    ├────────────────
    │ self.extra_config is empty map of string
The given key does not identify an element in this collection value.
1 more errors. Click on expand view in the context menu to view complete logs.

Link da release com erro:

TQS
https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-environment-logs&releaseId=577812&environmentId=2687712


2026-12-24T17:28:56.9419872Z ##[section]Starting: Terraform apply
2026-12-24T17:28:56.9424307Z ==============================================================================
2026-12-24T17:28:56.9424407Z Task         : Bash
2026-12-24T17:28:56.9424475Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T17:28:56.9424563Z Version      : 3.227.0
2026-12-24T17:28:56.9424625Z Author       : Microsoft Corporation
2026-12-24T17:28:56.9424684Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T17:28:56.9424778Z ==============================================================================
2026-12-24T17:28:57.0685651Z Generating script.
2026-12-24T17:28:57.0698544Z ========================== Starting Command Output ===========================
2026-12-24T17:28:57.0707089Z [command]/bin/bash /opt/ads-agent/_work/_temp/ed1619b7-e4ef-4d36-9c50-c443adbf6646.sh
2026-12-24T17:28:59.4656109Z data.vsphere_folder.folder: Reading...
2026-12-24T17:28:59.4656866Z data.vsphere_datacenter.dc: Reading...
2026-12-24T17:28:59.4657505Z data.vsphere_tag_category.addr: Reading...
2026-12-24T17:28:59.4718766Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-24T17:28:59.8576631Z data.vsphere_datacenter.dc: Read complete after 1s [id=datacenter-21]
2026-12-24T17:28:59.8830892Z data.vsphere_tag_category.addr: Read complete after 1s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-24T17:28:59.8849153Z data.external.consulta_tag: Reading...
2026-12-24T17:29:00.0827972Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-24T17:29:00.0837159Z data.vsphere_network.network_bck: Reading...
2026-12-24T17:29:00.0868344Z data.vsphere_network.network_bck_1: Reading...
2026-12-24T17:29:00.0872244Z data.vsphere_resource_pool.pool: Reading...
2026-12-24T17:29:00.0872761Z data.vsphere_datastore.datastore: Reading...
2026-12-24T17:29:00.0878723Z data.vsphere_network.network: Reading...
2026-12-24T17:29:00.0886377Z data.vsphere_virtual_machine.template: Reading...
2026-12-24T17:29:00.1121313Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-24T17:29:00.1121691Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-24T17:29:00.1144395Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-24T17:29:00.1154807Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-24T17:29:00.1316830Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-24T17:29:00.1396058Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-24T17:29:01.4814765Z data.vsphere_virtual_machine.template: Read complete after 1s [id=421d69ff-84c5-7f69-2c8d-41d2ceb6fcbc]
2026-12-24T17:29:05.4037173Z data.external.consulta_tag: Read complete after 5s [id=-]
2026-12-24T17:29:05.4136966Z vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3]
2026-12-24T17:29:05.8297058Z 
2026-12-24T17:29:05.8297692Z Terraform used the selected providers to generate the following execution
2026-12-24T17:29:05.8297889Z plan. Resource actions are indicated with the following symbols:
2026-12-24T17:29:05.8298256Z -/+ destroy and then create replacement
2026-12-24T17:29:05.8298320Z 
2026-12-24T17:29:05.8298452Z Terraform will perform the following actions:
2026-12-24T17:29:05.8298532Z 
2026-12-24T17:29:05.8535678Z   # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"] must be replaced
2026-12-24T17:29:05.8536053Z -/+ resource "vsphere_virtual_machine" "vm" {
2026-12-24T17:29:05.8536677Z       ~ annotation                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" -> "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm-21.200-AG-DATA-openjdk17-rhel93-v004 - caddeapllx1972.agil.nprd.caixa.gov.br"
2026-12-24T17:29:05.8537537Z       - boot_delay                              = 0 -> null
2026-12-24T17:29:05.8537746Z       - boot_retry_enabled                      = false -> null
2026-12-24T17:29:05.8538216Z       ~ change_version                          = "2026-12-12T21:09:37.925363Z" -> (known after apply)
2026-12-24T17:29:05.8538472Z       - cpu_hot_add_enabled                     = false -> null
2026-12-24T17:29:05.8538684Z       - cpu_hot_remove_enabled                  = false -> null
2026-12-24T17:29:05.8538920Z       - cpu_performance_counters_enabled        = false -> null
2026-12-24T17:29:05.8539152Z       - cpu_reservation                         = 0 -> null
2026-12-24T17:29:05.8539375Z       ~ cpu_share_count                         = 2000 -> (known after apply)
2026-12-24T17:29:05.8539575Z       - custom_attributes                       = {
2026-12-24T17:29:05.8540001Z           - "203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T17:29:05.8540285Z         } -> null
2026-12-24T17:29:05.8540509Z       ~ datastore_id                            = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:05.8540900Z       ~ default_ip_address                      = "10.116.198.234" -> (known after apply)
2026-12-24T17:29:05.8541124Z       - efi_secure_boot_enabled                 = false -> null
2026-12-24T17:29:05.8541329Z       - enable_disk_uuid                        = false -> null
2026-12-24T17:29:05.8541526Z       - enable_logging                          = false -> null
2026-12-24T17:29:05.8541718Z       + ept_rvi_mode                            = (known after apply)
2026-12-24T17:29:05.8541863Z       ~ extra_config                            = {
2026-12-24T17:29:05.8542124Z           + "default_ip"                 = "10.116.198.234"
2026-12-24T17:29:05.8542275Z           + "default_password"           = (sensitive value)
2026-12-24T17:29:05.8542439Z           + "default_satellite_password" = (sensitive value)
2026-12-24T17:29:05.8542599Z           + "default_satellite_url"      = (sensitive value)
2026-12-24T17:29:05.8543028Z           + "default_satellite_user"     = "***"
2026-12-24T17:29:05.8543210Z           + "default_user"               = (sensitive value)
2026-12-24T17:29:05.8543345Z         }
2026-12-24T17:29:05.8543478Z       ~ guest_ip_addresses                      = [
2026-12-24T17:29:05.8543658Z           - "10.116.198.234",
2026-12-24T17:29:05.8543877Z           - "fe80::250:56ff:fe82:2b41",
2026-12-24T17:29:05.8544059Z         ] -> (known after apply)
2026-12-24T17:29:05.8544270Z       ~ hardware_version                        = 19 -> (known after apply)
2026-12-24T17:29:05.8544510Z       ~ host_system_id                          = "host-781570" -> (known after apply)
2026-12-24T17:29:05.8544686Z       + hv_mode                                 = (known after apply)
2026-12-24T17:29:05.8544945Z       ~ id                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" -> (known after apply)
2026-12-24T17:29:05.8545109Z       + imported                                = (known after apply)
2026-12-24T17:29:05.8545619Z       - memory_hot_add_enabled                  = false -> null
2026-12-24T17:29:05.8545861Z       - memory_reservation                      = 0 -> null
2026-12-24T17:29:05.8546071Z       - memory_reservation_locked_to_max        = false -> null
2026-12-24T17:29:05.8546309Z       ~ memory_share_count                      = 40960 -> (known after apply)
2026-12-24T17:29:05.8546530Z       ~ moid                                    = "vm-1064719" -> (known after apply)
2026-12-24T17:29:05.8546683Z         name                                    = "CADDEAPLLX1972"
2026-12-24T17:29:05.8546886Z       - nested_hv_enabled                       = false -> null
2026-12-24T17:29:05.8547083Z       - pci_device_id                           = [] -> null
2026-12-24T17:29:05.8547382Z       ~ power_state                             = "on" -> (known after apply)
2026-12-24T17:29:05.8547617Z       ~ reboot_required                         = false -> (known after apply)
2026-12-24T17:29:05.8547835Z       - run_tools_scripts_before_guest_reboot   = false -> null
2026-12-24T17:29:05.8547997Z       + storage_policy_id                       = (known after apply)
2026-12-24T17:29:05.8548210Z       - sync_time_with_host_periodically        = false -> null
2026-12-24T17:29:05.8548409Z       - tags                                    = [] -> null
2026-12-24T17:29:05.8549026Z       ~ uuid                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" -> (known after apply)
2026-12-24T17:29:05.8549309Z       ~ vapp_transport                          = [] -> (known after apply)
2026-12-24T17:29:05.8549529Z       - vbs_enabled                             = false -> null
2026-12-24T17:29:05.8549760Z       ~ vmware_tools_status                     = "guestToolsRunning" -> (known after apply)
2026-12-24T17:29:05.8550027Z       ~ vmx_path                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" -> (known after apply)
2026-12-24T17:29:05.8550244Z       - vvtd_enabled                            = false -> null
2026-12-24T17:29:05.8550393Z         # (33 unchanged attributes hidden)
2026-12-24T17:29:05.8550555Z 
2026-12-24T17:29:05.8550676Z       ~ clone {
2026-12-24T17:29:05.8550849Z           - linked_clone    = false -> null
2026-12-24T17:29:05.8551027Z           - ovf_network_map = {} -> null
2026-12-24T17:29:05.8551203Z           - ovf_storage_map = {} -> null
2026-12-24T17:29:05.8551492Z           ~ template_uuid   = "4223ae75-dbab-b31f-1d14-5759676bc695" -> "421d69ff-84c5-7f69-2c8d-41d2ceb6fcbc" # forces replacement
2026-12-24T17:29:05.8551680Z             # (1 unchanged attribute hidden)
2026-12-24T17:29:05.8551739Z 
2026-12-24T17:29:05.8551852Z           ~ customize {
2026-12-24T17:29:05.8552125Z               - dns_suffix_list = [] -> null
2026-12-24T17:29:05.8552271Z                 # (3 unchanged attributes hidden)
2026-12-24T17:29:05.8552341Z 
2026-12-24T17:29:05.8552494Z               ~ linux_options {
2026-12-24T17:29:05.8552632Z                     # (3 unchanged attributes hidden)
2026-12-24T17:29:05.8552760Z                 }
2026-12-24T17:29:05.8552819Z 
2026-12-24T17:29:05.8552936Z               ~ network_interface {
2026-12-24T17:29:05.8553136Z                   - dns_***_list = [] -> null
2026-12-24T17:29:05.8553319Z                   - ipv6_netmask    = 0 -> null
2026-12-24T17:29:05.8553472Z                     # (2 unchanged attributes hidden)
2026-12-24T17:29:05.8553601Z                 }
2026-12-24T17:29:05.8553722Z               ~ network_interface {
2026-12-24T17:29:05.8553913Z                   - dns_***_list = [] -> null
2026-12-24T17:29:05.8554100Z                   - ipv6_netmask    = 0 -> null
2026-12-24T17:29:05.8554242Z                     # (2 unchanged attributes hidden)
2026-12-24T17:29:05.8554367Z                 }
2026-12-24T17:29:05.8554481Z             }
2026-12-24T17:29:05.8554587Z         }
2026-12-24T17:29:05.8554630Z 
2026-12-24T17:29:05.8554736Z       ~ disk {
2026-12-24T17:29:05.8554948Z           ~ datastore_id      = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:05.8555182Z           ~ device_address    = "scsi:0:0" -> (known after apply)
2026-12-24T17:29:05.8555346Z           ~ io_share_count    = 1000 -> 0
2026-12-24T17:29:05.8555479Z           ~ key               = 2000 -> 0
2026-12-24T17:29:05.8555706Z           ~ path              = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" -> (known after apply)
2026-12-24T17:29:05.8555872Z           + storage_policy_id = (known after apply)
2026-12-24T17:29:05.8556062Z           ~ thin_provisioned  = true -> false
2026-12-24T17:29:05.8556300Z           ~ uuid              = "6000C299-d888-0697-8d29-39d539daa240" -> (known after apply)
2026-12-24T17:29:05.8556470Z             # (13 unchanged attributes hidden)
2026-12-24T17:29:05.8556592Z         }
2026-12-24T17:29:05.8556703Z       ~ disk {
2026-12-24T17:29:05.8556988Z           ~ datastore_id      = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:05.8557219Z           ~ device_address    = "scsi:0:2" -> (known after apply)
2026-12-24T17:29:05.8557375Z           ~ io_share_count    = 1000 -> 0
2026-12-24T17:29:05.8557507Z           ~ key               = 2002 -> 0
2026-12-24T17:29:05.8557733Z           ~ path              = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" -> (known after apply)
2026-12-24T17:29:05.8557904Z           + storage_policy_id = (known after apply)
2026-12-24T17:29:05.8558091Z           ~ thin_provisioned  = true -> false
2026-12-24T17:29:05.8558326Z           ~ uuid              = "6000C292-182f-03ca-bc62-4fc5c72c3331" -> (known after apply)
2026-12-24T17:29:05.8558482Z             # (13 unchanged attributes hidden)
2026-12-24T17:29:05.8558603Z         }
2026-12-24T17:29:05.8558653Z 
2026-12-24T17:29:05.8558768Z       ~ network_interface {
2026-12-24T17:29:05.8558967Z           ~ bandwidth_share_count = 50 -> (known after apply)
2026-12-24T17:29:05.8559191Z           ~ device_address        = "pci:0:7" -> (known after apply)
2026-12-24T17:29:05.8559403Z           ~ key                   = 4000 -> (known after apply)
2026-12-24T17:29:05.8559631Z           ~ mac_address           = "00:50:56:82:2b:41" -> (known after apply)
2026-12-24T17:29:05.8559912Z           - use_static_mac        = false -> null
2026-12-24T17:29:05.8560070Z             # (5 unchanged attributes hidden)
2026-12-24T17:29:05.8560193Z         }
2026-12-24T17:29:05.8560313Z       ~ network_interface {
2026-12-24T17:29:05.8560515Z           ~ bandwidth_share_count = 50 -> (known after apply)
2026-12-24T17:29:05.8560740Z           ~ device_address        = "pci:0:8" -> (known after apply)
2026-12-24T17:29:05.8561152Z           ~ key                   = 4001 -> (known after apply)
2026-12-24T17:29:05.8561439Z           ~ mac_address           = "00:50:56:82:60:14" -> (known after apply)
2026-12-24T17:29:05.8561771Z           - use_static_mac        = false -> null
2026-12-24T17:29:05.8562037Z             # (5 unchanged attributes hidden)
2026-12-24T17:29:05.8562213Z         }
2026-12-24T17:29:05.8562369Z     }
2026-12-24T17:29:05.8562417Z 
2026-12-24T17:29:05.8562594Z Plan: 1 to add, 0 to change, 1 to destroy.
2026-12-24T17:29:05.8562757Z 
2026-12-24T17:29:05.8562923Z Changes to Outputs:
2026-12-24T17:29:05.8563115Z   + log_consulta_tag = <<-EOT
2026-12-24T17:29:05.8563301Z         Response: <Response [201]>
2026-12-24T17:29:05.8563566Z         Autenticação realizada com sucesso v-center
2026-12-24T17:29:05.8563816Z         Response: <Response [200]>
2026-12-24T17:29:05.8564099Z          Headers:  {'vmware-api-session-id': 'aa6d52d06bf369ad4f063e4745f30b45'}
2026-12-24T17:29:05.8564347Z         Url Vcenter: 10.122.144.195
2026-12-24T17:29:05.8564550Z         Total de Categorias encontradas: 496
2026-12-24T17:29:05.8564750Z         Total de itens verificados: 496
2026-12-24T17:29:05.8564994Z         Sistema não encontrada na categoria ADDR
2026-12-24T17:29:05.8565172Z     EOT
2026-12-24T17:29:05.8565277Z 
2026-12-24T17:29:05.8565970Z ─────────────────────────────────────────────────────────────────────────────
2026-12-24T17:29:05.8566050Z 
2026-12-24T17:29:05.8656738Z Saved the plan to: tfplan.binary
2026-12-24T17:29:05.8656882Z 
2026-12-24T17:29:05.8657507Z To perform exactly these actions, run the following command to apply:
2026-12-24T17:29:05.8658163Z     terraform apply "tfplan.binary"
2026-12-24T17:29:07.0208069Z Recursos serão alterados. Abrindo mudança de HSI!
2026-12-24T17:29:16.5697800Z 
2026-12-24T17:29:16.5698535Z PLAY [Mudança de HSI] **********************************************************
2026-12-24T17:29:16.5960253Z Thursday 24 December 2026  14:29:16 -0300 (0:00:00.087)       0:00:00.087 ***** 
2026-12-24T17:29:41.5789502Z 
2026-12-24T17:29:41.5790051Z TASK [Gathering Facts] *********************************************************
2026-12-24T17:29:41.5790220Z ok: [localhost]
2026-12-24T17:29:41.6153869Z Thursday 24 December 2026  14:29:41 -0300 (0:00:25.019)       0:00:25.106 ***** 
2026-12-24T17:29:42.3276889Z 
2026-12-24T17:29:42.3277428Z TASK [Lendo arquivo tfplan.txt] ************************************************
2026-12-24T17:29:42.3277602Z ok: [localhost]
2026-12-24T17:29:42.3507975Z Thursday 24 December 2026  14:29:42 -0300 (0:00:00.735)       0:00:25.842 ***** 
2026-12-24T17:29:42.4357223Z 
2026-12-24T17:29:42.4357756Z TASK [Decodiciar conteudo do arquivo] ******************************************
2026-12-24T17:29:42.4357941Z ok: [localhost]
2026-12-24T17:29:42.4588642Z Thursday 24 December 2026  14:29:42 -0300 (0:00:00.108)       0:00:25.950 ***** 
2026-12-24T17:29:42.5476995Z 
2026-12-24T17:29:42.5477761Z TASK [Definindo variáveis de horários] *****************************************
2026-12-24T17:29:42.5477933Z ok: [localhost]
2026-12-24T17:29:42.5722901Z Thursday 24 December 2026  14:29:42 -0300 (0:00:00.113)       0:00:26.063 ***** 
2026-12-24T17:29:50.7457193Z 
2026-12-24T17:29:50.7458624Z TASK [Registrando Mudança de HSI] **********************************************
2026-12-24T17:29:50.7458863Z ok: [localhost]
2026-12-24T17:29:50.7707831Z Thursday 24 December 2026  14:29:50 -0300 (0:00:08.198)       0:00:34.262 ***** 
2026-12-24T17:29:50.9003305Z 
2026-12-24T17:29:50.9004428Z TASK [Mudança criada] **********************************************************
2026-12-24T17:29:50.9005090Z ok: [localhost] => {
2026-12-24T17:29:50.9005316Z     "msg": "Criado a Mudança de número: CRQ000001571402"
2026-12-24T17:29:50.9006729Z }
2026-12-24T17:29:50.9018686Z 
2026-12-24T17:29:50.9019063Z PLAY RECAP *********************************************************************
2026-12-24T17:29:50.9019560Z localhost                  : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-24T17:29:50.9019691Z 
2026-12-24T17:29:50.9021044Z Thursday 24 December 2026  14:29:50 -0300 (0:00:00.131)       0:00:34.393 ***** 
2026-12-24T17:29:50.9021821Z =============================================================================== 
2026-12-24T17:29:50.9022435Z Gathering Facts -------------------------------------------------------- 25.02s
2026-12-24T17:29:50.9022723Z Registrando Mudança de HSI ---------------------------------------------- 8.20s
2026-12-24T17:29:50.9022990Z Lendo arquivo tfplan.txt ------------------------------------------------ 0.74s
2026-12-24T17:29:50.9023249Z Mudança criada ---------------------------------------------------------- 0.13s
2026-12-24T17:29:50.9023498Z Definindo variáveis de horários ----------------------------------------- 0.11s
2026-12-24T17:29:50.9023741Z Decodiciar conteudo do arquivo ------------------------------------------ 0.11s
2026-12-24T17:29:50.9023915Z Playbook run took 0 days, 0 hours, 0 minutes, 34 seconds
2026-12-24T17:29:52.5394526Z data.vsphere_datacenter.dc: Reading...
2026-12-24T17:29:52.5394871Z data.vsphere_tag_category.addr: Reading...
2026-12-24T17:29:52.5395111Z data.vsphere_folder.folder: Reading...
2026-12-24T17:29:52.5459128Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-24T17:29:52.9248201Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-24T17:29:52.9640899Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-24T17:29:52.9655200Z data.external.consulta_tag: Reading...
2026-12-24T17:29:53.1538087Z data.vsphere_datastore.datastore: Reading...
2026-12-24T17:29:53.1546669Z data.vsphere_virtual_machine.template: Reading...
2026-12-24T17:29:53.1557917Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-24T17:29:53.1561408Z data.vsphere_network.network_bck: Reading...
2026-12-24T17:29:53.1561591Z data.vsphere_resource_pool.pool: Reading...
2026-12-24T17:29:53.1561765Z data.vsphere_network.network: Reading...
2026-12-24T17:29:53.1562066Z data.vsphere_network.network_bck_1: Reading...
2026-12-24T17:29:53.1795480Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-24T17:29:53.1813543Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-24T17:29:53.1840245Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-24T17:29:53.1856237Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-24T17:29:53.1981831Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-24T17:29:53.2114626Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-24T17:29:54.6418430Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421d69ff-84c5-7f69-2c8d-41d2ceb6fcbc]
2026-12-24T17:29:58.2292719Z data.external.consulta_tag: Read complete after 5s [id=-]
2026-12-24T17:29:58.2386162Z vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3]
2026-12-24T17:29:58.6797205Z 
2026-12-24T17:29:58.6797744Z Terraform used the selected providers to generate the following execution
2026-12-24T17:29:58.6797961Z plan. Resource actions are indicated with the following symbols:
2026-12-24T17:29:58.6798314Z -/+ destroy and then create replacement
2026-12-24T17:29:58.6798377Z 
2026-12-24T17:29:58.6798515Z Terraform will perform the following actions:
2026-12-24T17:29:58.6798968Z 
2026-12-24T17:29:58.7054353Z   # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"] must be replaced
2026-12-24T17:29:58.7054659Z -/+ resource "vsphere_virtual_machine" "vm" {
2026-12-24T17:29:58.7055245Z       ~ annotation                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" -> "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm-21.200-AG-DATA-openjdk17-rhel93-v004 - caddeapllx1972.agil.nprd.caixa.gov.br"
2026-12-24T17:29:58.7055649Z       - boot_delay                              = 0 -> null
2026-12-24T17:29:58.7055857Z       - boot_retry_enabled                      = false -> null
2026-12-24T17:29:58.7056157Z       ~ change_version                          = "2026-12-12T21:09:37.925363Z" -> (known after apply)
2026-12-24T17:29:58.7056394Z       - cpu_hot_add_enabled                     = false -> null
2026-12-24T17:29:58.7056728Z       - cpu_hot_remove_enabled                  = false -> null
2026-12-24T17:29:58.7057029Z       - cpu_performance_counters_enabled        = false -> null
2026-12-24T17:29:58.7058078Z       - cpu_reservation                         = 0 -> null
2026-12-24T17:29:58.7058404Z       ~ cpu_share_count                         = 2000 -> (known after apply)
2026-12-24T17:29:58.7058622Z       - custom_attributes                       = {
2026-12-24T17:29:58.7059050Z           - "203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T17:29:58.7059334Z         } -> null
2026-12-24T17:29:58.7059559Z       ~ datastore_id                            = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:58.7059861Z       ~ default_ip_address                      = "10.116.198.234" -> (known after apply)
2026-12-24T17:29:58.7061047Z       - efi_secure_boot_enabled                 = false -> null
2026-12-24T17:29:58.7061336Z       - enable_disk_uuid                        = false -> null
2026-12-24T17:29:58.7061600Z       - enable_logging                          = false -> null
2026-12-24T17:29:58.7061822Z       + ept_rvi_mode                            = (known after apply)
2026-12-24T17:29:58.7062195Z       ~ extra_config                            = {
2026-12-24T17:29:58.7062410Z           + "default_ip"                 = "10.116.198.234"
2026-12-24T17:29:58.7062628Z           + "default_password"           = (sensitive value)
2026-12-24T17:29:58.7062853Z           + "default_satellite_password" = (sensitive value)
2026-12-24T17:29:58.7063082Z           + "default_satellite_url"      = (sensitive value)
2026-12-24T17:29:58.7063808Z           + "default_satellite_user"     = "***"
2026-12-24T17:29:58.7064021Z           + "default_user"               = (sensitive value)
2026-12-24T17:29:58.7064209Z         }
2026-12-24T17:29:58.7064347Z       ~ guest_ip_addresses                      = [
2026-12-24T17:29:58.7064531Z           - "10.116.198.234",
2026-12-24T17:29:58.7064793Z           - "fe80::250:56ff:fe82:2b41",
2026-12-24T17:29:58.7065052Z         ] -> (known after apply)
2026-12-24T17:29:58.7065348Z       ~ hardware_version                        = 19 -> (known after apply)
2026-12-24T17:29:58.7065663Z       ~ host_system_id                          = "host-781570" -> (known after apply)
2026-12-24T17:29:58.7065891Z       + hv_mode                                 = (known after apply)
2026-12-24T17:29:58.7082520Z       ~ id                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" -> (known after apply)
2026-12-24T17:29:58.7082780Z       + imported                                = (known after apply)
2026-12-24T17:29:58.7083004Z       - memory_hot_add_enabled                  = false -> null
2026-12-24T17:29:58.7083224Z       - memory_reservation                      = 0 -> null
2026-12-24T17:29:58.7085156Z       - memory_reservation_locked_to_max        = false -> null
2026-12-24T17:29:58.7085397Z       ~ memory_share_count                      = 40960 -> (known after apply)
2026-12-24T17:29:58.7085642Z       ~ moid                                    = "vm-1064719" -> (known after apply)
2026-12-24T17:29:58.7085814Z         name                                    = "CADDEAPLLX1972"
2026-12-24T17:29:58.7086019Z       - nested_hv_enabled                       = false -> null
2026-12-24T17:29:58.7086223Z       - pci_device_id                           = [] -> null
2026-12-24T17:29:58.7086438Z       ~ power_state                             = "on" -> (known after apply)
2026-12-24T17:29:58.7086662Z       ~ reboot_required                         = false -> (known after apply)
2026-12-24T17:29:58.7086887Z       - run_tools_scripts_before_guest_reboot   = false -> null
2026-12-24T17:29:58.7087063Z       + storage_policy_id                       = (known after apply)
2026-12-24T17:29:58.7087280Z       - sync_time_with_host_periodically        = false -> null
2026-12-24T17:29:58.7088514Z       - tags                                    = [] -> null
2026-12-24T17:29:58.7088780Z       ~ uuid                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" -> (known after apply)
2026-12-24T17:29:58.7089053Z       ~ vapp_transport                          = [] -> (known after apply)
2026-12-24T17:29:58.7089345Z       - vbs_enabled                             = false -> null
2026-12-24T17:29:58.7089628Z       ~ vmware_tools_status                     = "guestToolsRunning" -> (known after apply)
2026-12-24T17:29:58.7089900Z       ~ vmx_path                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" -> (known after apply)
2026-12-24T17:29:58.7090125Z       - vvtd_enabled                            = false -> null
2026-12-24T17:29:58.7090275Z         # (33 unchanged attributes hidden)
2026-12-24T17:29:58.7090349Z 
2026-12-24T17:29:58.7090464Z       ~ clone {
2026-12-24T17:29:58.7090640Z           - linked_clone    = false -> null
2026-12-24T17:29:58.7090825Z           - ovf_network_map = {} -> null
2026-12-24T17:29:58.7091004Z           - ovf_storage_map = {} -> null
2026-12-24T17:29:58.7091288Z           ~ template_uuid   = "4223ae75-dbab-b31f-1d14-5759676bc695" -> "421d69ff-84c5-7f69-2c8d-41d2ceb6fcbc" # forces replacement
2026-12-24T17:29:58.7091482Z             # (1 unchanged attribute hidden)
2026-12-24T17:29:58.7091541Z 
2026-12-24T17:29:58.7091654Z           ~ customize {
2026-12-24T17:29:58.7091830Z               - dns_suffix_list = [] -> null
2026-12-24T17:29:58.7092057Z                 # (3 unchanged attributes hidden)
2026-12-24T17:29:58.7092129Z 
2026-12-24T17:29:58.7092247Z               ~ linux_options {
2026-12-24T17:29:58.7092555Z                     # (3 unchanged attributes hidden)
2026-12-24T17:29:58.7092686Z                 }
2026-12-24T17:29:58.7092738Z 
2026-12-24T17:29:58.7092857Z               ~ network_interface {
2026-12-24T17:29:58.7093094Z                   - dns_***_list = [] -> null
2026-12-24T17:29:58.7093279Z                   - ipv6_netmask    = 0 -> null
2026-12-24T17:29:58.7093420Z                     # (2 unchanged attributes hidden)
2026-12-24T17:29:58.7093544Z                 }
2026-12-24T17:29:58.7093675Z               ~ network_interface {
2026-12-24T17:29:58.7093868Z                   - dns_***_list = [] -> null
2026-12-24T17:29:58.7094054Z                   - ipv6_netmask    = 0 -> null
2026-12-24T17:29:58.7094191Z                     # (2 unchanged attributes hidden)
2026-12-24T17:29:58.7094317Z                 }
2026-12-24T17:29:58.7094424Z             }
2026-12-24T17:29:58.7094532Z         }
2026-12-24T17:29:58.7094583Z 
2026-12-24T17:29:58.7094690Z       ~ disk {
2026-12-24T17:29:58.7094903Z           ~ datastore_id      = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:58.7095152Z           ~ device_address    = "scsi:0:0" -> (known after apply)
2026-12-24T17:29:58.7095311Z           ~ io_share_count    = 1000 -> 0
2026-12-24T17:29:58.7095445Z           ~ key               = 2000 -> 0
2026-12-24T17:29:58.7095780Z           ~ path              = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" -> (known after apply)
2026-12-24T17:29:58.7095948Z           + storage_policy_id = (known after apply)
2026-12-24T17:29:58.7096173Z           ~ thin_provisioned  = true -> false
2026-12-24T17:29:58.7096512Z           ~ uuid              = "6000C299-d888-0697-8d29-39d539daa240" -> (known after apply)
2026-12-24T17:29:58.7096737Z             # (13 unchanged attributes hidden)
2026-12-24T17:29:58.7096861Z         }
2026-12-24T17:29:58.7096972Z       ~ disk {
2026-12-24T17:29:58.7097194Z           ~ datastore_id      = "datastore-734579" -> "datastore-829894"
2026-12-24T17:29:58.7097428Z           ~ device_address    = "scsi:0:2" -> (known after apply)
2026-12-24T17:29:58.7097589Z           ~ io_share_count    = 1000 -> 0
2026-12-24T17:29:58.7097721Z           ~ key               = 2002 -> 0
2026-12-24T17:29:58.7097946Z           ~ path              = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" -> (known after apply)
2026-12-24T17:29:58.7098111Z           + storage_policy_id = (known after apply)
2026-12-24T17:29:58.7098300Z           ~ thin_provisioned  = true -> false
2026-12-24T17:29:58.7098546Z           ~ uuid              = "6000C292-182f-03ca-bc62-4fc5c72c3331" -> (known after apply)
2026-12-24T17:29:58.7098709Z             # (13 unchanged attributes hidden)
2026-12-24T17:29:58.7098830Z         }
2026-12-24T17:29:58.7098874Z 
2026-12-24T17:29:58.7098990Z       ~ network_interface {
2026-12-24T17:29:58.7099264Z           ~ bandwidth_share_count = 50 -> (known after apply)
2026-12-24T17:29:58.7099492Z           ~ device_address        = "pci:0:7" -> (known after apply)
2026-12-24T17:29:58.7099725Z           ~ key                   = 4000 -> (known after apply)
2026-12-24T17:29:58.7099957Z           ~ mac_address           = "00:50:56:82:2b:41" -> (known after apply)
2026-12-24T17:29:58.7100173Z           - use_static_mac        = false -> null
2026-12-24T17:29:58.7100315Z             # (5 unchanged attributes hidden)
2026-12-24T17:29:58.7100437Z         }
2026-12-24T17:29:58.7100561Z       ~ network_interface {
2026-12-24T17:29:58.7100763Z           ~ bandwidth_share_count = 50 -> (known after apply)
2026-12-24T17:29:58.7100988Z           ~ device_address        = "pci:0:8" -> (known after apply)
2026-12-24T17:29:58.7101202Z           ~ key                   = 4001 -> (known after apply)
2026-12-24T17:29:58.7101427Z           ~ mac_address           = "00:50:56:82:60:14" -> (known after apply)
2026-12-24T17:29:58.7101636Z           - use_static_mac        = false -> null
2026-12-24T17:29:58.7101779Z             # (5 unchanged attributes hidden)
2026-12-24T17:29:58.7101971Z         }
2026-12-24T17:29:58.7102081Z     }
2026-12-24T17:29:58.7102203Z 
2026-12-24T17:29:58.7102339Z Plan: 1 to add, 0 to change, 1 to destroy.
2026-12-24T17:29:58.7102411Z 
2026-12-24T17:29:58.7102525Z Changes to Outputs:
2026-12-24T17:29:58.7102659Z   + log_consulta_tag = <<-EOT
2026-12-24T17:29:58.7102809Z         Response: <Response [201]>
2026-12-24T17:29:58.7103025Z         Autenticação realizada com sucesso v-center
2026-12-24T17:29:58.7103172Z         Response: <Response [200]>
2026-12-24T17:29:58.7103403Z          Headers:  {'vmware-api-session-id': '73323dc5baed175d39edca6a1784a631'}
2026-12-24T17:29:58.7103579Z         Url Vcenter: 10.122.144.195
2026-12-24T17:29:58.7103724Z         Total de Categorias encontradas: 496
2026-12-24T17:29:58.7103868Z         Total de itens verificados: 496
2026-12-24T17:29:58.7104061Z         Sistema não encontrada na categoria ADDR
2026-12-24T17:29:58.7104190Z     EOT
2026-12-24T17:30:28.9098749Z vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Destroying... [id=42022849-3c28-172d-8da3-9d8ab78428f3]
2026-12-24T17:30:29.1690015Z 
2026-12-24T17:30:29.1690555Z Error: Invalid index
2026-12-24T17:30:29.1690627Z 
2026-12-24T17:30:29.1690784Z   on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
2026-12-24T17:30:29.1691262Z  226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config["default_satellite_user"]}'|\" /etc/hammer/cli.modules.d/foreman.yml",
2026-12-24T17:30:29.1692168Z     ├────────────────
2026-12-24T17:30:29.1696838Z     │ self.extra_config is empty map of string
2026-12-24T17:30:29.1696923Z 
2026-12-24T17:30:29.1698400Z The given key does not identify an element in this collection value.
2026-12-24T17:30:29.1707253Z 
2026-12-24T17:30:29.1707400Z Error: Invalid index
2026-12-24T17:30:29.1707746Z 
2026-12-24T17:30:29.1708141Z   on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
2026-12-24T17:30:29.1708762Z  227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config["default_satellite_password"]}'|\" /etc/hammer/cli.modules.d/foreman.yml",
2026-12-24T17:30:29.1709275Z     ├────────────────
2026-12-24T17:30:29.1709583Z     │ self.extra_config is empty map of string
2026-12-24T17:30:29.1709693Z 
2026-12-24T17:30:29.1709944Z The given key does not identify an element in this collection value.
2026-12-24T17:30:29.3238013Z ##[error]Bash exited with code '1'.
2026-12-24T17:30:29.3239519Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-24T17:30:29.3240763Z ##[error]
Error: Invalid index

  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
 226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config["default_satellite_user"]}'|\" /etc/hammer/cli.modules.d/foreman.yml",
    ├────────────────
    │ self.extra_config is empty map of string

The given key does not identify an element in this collection value.

2026-12-24T17:30:29.3241766Z ##[error]
Error: Invalid index

  on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
 227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config["default_satellite_password"]}'|\" /etc/hammer/cli.modules.d/foreman.yml",
    ├────────────────
    │ self.extra_config is empty map of string

The given key does not identify an element in this collection value.

2026-12-24T17:30:29.3245391Z ##[section]Finishing: Terraform apply
