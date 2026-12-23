
exit
-sh-4.2$ ssh 10.116.198.157
The authenticity of host '10.116.198.157 (10.116.198.157)' can't be established.
ECDSA key fingerprint is SHA256:mJVYs5C0QPETU+/Vb07kaIU/LZ6UlnUtX8p+belX3jo.
ECDSA key fingerprint is MD5:a0:b5:34:8e:77:7f:8d:99:66:2e:9c:41:70:ad:be:c3.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '10.116.198.157' (ECDSA) to the list of known hosts.
p585600@10.116.198.157's password:
Permission denied, please try again.
p585600@10.116.198.157's password:



2026-12-23T13:36:43.1022355Z ##[section]Starting: Terraform apply
2026-12-23T13:36:43.1026796Z ==============================================================================
2026-12-23T13:36:43.1026924Z Task         : Bash
2026-12-23T13:36:43.1026998Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T13:36:43.1027227Z Version      : 3.227.0
2026-12-23T13:36:43.1027301Z Author       : Microsoft Corporation
2026-12-23T13:36:43.1027363Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T13:36:43.1027468Z ==============================================================================
2026-12-23T13:36:43.2351592Z Generating script.
2026-12-23T13:36:43.2519443Z ========================== Starting Command Output ===========================
2026-12-23T13:36:43.2522499Z [command]/bin/bash /opt/ads-agent/_work/_temp/c1c5bdca-26a9-4fbc-b6ad-e899e552a183.sh
2026-12-23T13:36:44.8985401Z data.vsphere_tag_category.addr: Reading...
2026-12-23T13:36:44.8988781Z data.vsphere_folder.folder: Reading...
2026-12-23T13:36:44.8989108Z data.vsphere_datacenter.dc: Reading...
2026-12-23T13:36:44.9051628Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-23T13:36:45.2980213Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-23T13:36:45.2997271Z data.external.consulta_tag: Reading...
2026-12-23T13:36:45.3414657Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-23T13:36:45.6025317Z data.vsphere_virtual_machine.template: Reading...
2026-12-23T13:36:45.6025847Z data.vsphere_network.network_bck_1: Reading...
2026-12-23T13:36:45.6026399Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-23T13:36:45.6026767Z data.vsphere_network.network_bck: Reading...
2026-12-23T13:36:45.6027553Z data.vsphere_network.network: Reading...
2026-12-23T13:36:45.6036539Z data.vsphere_resource_pool.pool: Reading...
2026-12-23T13:36:45.6038762Z data.vsphere_datastore.datastore: Reading...
2026-12-23T13:36:45.6233590Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-23T13:36:45.6233970Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-23T13:36:45.6260697Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-23T13:36:45.6281624Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-23T13:36:45.6510617Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-23T13:36:45.6579962Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-23T13:36:47.0044115Z data.vsphere_virtual_machine.template: Read complete after 1s [id=421d9631-a4a6-5e2c-a926-0bed90e01fa6]
2026-12-23T13:36:55.3011174Z data.external.consulta_tag: Still reading... [10s elapsed]
2026-12-23T13:37:05.3016063Z data.external.consulta_tag: Still reading... [20s elapsed]
2026-12-23T13:37:15.3017252Z data.external.consulta_tag: Still reading... [30s elapsed]
2026-12-23T13:37:25.3025421Z data.external.consulta_tag: Still reading... [40s elapsed]
2026-12-23T13:37:35.3026886Z data.external.consulta_tag: Still reading... [50s elapsed]
2026-12-23T13:37:45.3036156Z data.external.consulta_tag: Still reading... [1m0s elapsed]
2026-12-23T13:37:50.8130046Z data.external.consulta_tag: Read complete after 1m6s [id=-]
2026-12-23T13:37:50.8265506Z vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42020cbf-4ad7-b635-0f1d-67770c026779]
2026-12-23T13:37:51.1811988Z 
2026-12-23T13:37:51.1812523Z Terraform used the selected providers to generate the following execution
2026-12-23T13:37:51.1812725Z plan. Resource actions are indicated with the following symbols:
2026-12-23T13:37:51.1815143Z   + create
2026-12-23T13:37:51.1815261Z 
2026-12-23T13:37:51.1815490Z Terraform will perform the following actions:
2026-12-23T13:37:51.1815602Z 
2026-12-23T13:37:51.1914696Z   # vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"] will be created
2026-12-23T13:37:51.1915436Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-23T13:37:51.1915987Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIGEC-COMERCIAL-WEB-TQS - Template: eap71-jdk8-apache24-rhel79-v017 - caddeapllx1893.agil.nprd.caixa.gov.br"
2026-12-23T13:37:51.1916258Z       + boot_retry_delay                        = 10000
2026-12-23T13:37:51.1916417Z       + change_version                          = (known after apply)
2026-12-23T13:37:51.1916583Z       + cpu_limit                               = -1
2026-12-23T13:37:51.1916736Z       + cpu_share_count                         = (known after apply)
2026-12-23T13:37:51.1916893Z       + cpu_share_level                         = "normal"
2026-12-23T13:37:51.1917224Z       + datastore_id                            = "datastore-829894"
2026-12-23T13:37:51.1917398Z       + default_ip_address                      = (known after apply)
2026-12-23T13:37:51.1918405Z       + ept_rvi_mode                            = (known after apply)
2026-12-23T13:37:51.1918560Z       + extra_config                            = {
2026-12-23T13:37:51.1918716Z           + "default_ip"                 = "10.116.198.157"
2026-12-23T13:37:51.1918875Z           + "default_password"           = (sensitive value)
2026-12-23T13:37:51.1919039Z           + "default_satellite_password" = (sensitive value)
2026-12-23T13:37:51.1919237Z           + "default_satellite_url"      = (sensitive value)
2026-12-23T13:37:51.1919467Z           + "default_satellite_user"     = "***"
2026-12-23T13:37:51.1919621Z           + "default_user"               = (sensitive value)
2026-12-23T13:37:51.1919747Z         }
2026-12-23T13:37:51.1919898Z       + extra_config_reboot_required            = true
2026-12-23T13:37:51.1920053Z       + firmware                                = "bios"
2026-12-23T13:37:51.1920195Z       + force_power_off                         = true
2026-12-23T13:37:51.1920345Z       + guest_id                                = "rhel7_64Guest"
2026-12-23T13:37:51.1920499Z       + guest_ip_addresses                      = (known after apply)
2026-12-23T13:37:51.1920671Z       + hardware_version                        = (known after apply)
2026-12-23T13:37:51.1920961Z       + host_system_id                          = (known after apply)
2026-12-23T13:37:51.1921112Z       + hv_mode                                 = (known after apply)
2026-12-23T13:37:51.1921253Z       + id                                      = (known after apply)
2026-12-23T13:37:51.1921391Z       + ide_controller_count                    = 2
2026-12-23T13:37:51.1921545Z       + imported                                = (known after apply)
2026-12-23T13:37:51.1921702Z       + latency_sensitivity                     = "normal"
2026-12-23T13:37:51.1921853Z       + memory                                  = 4096
2026-12-23T13:37:51.1921992Z       + memory_limit                            = -1
2026-12-23T13:37:51.1922140Z       + memory_share_count                      = (known after apply)
2026-12-23T13:37:51.1922304Z       + memory_share_level                      = "normal"
2026-12-23T13:37:51.1922453Z       + migrate_wait_timeout                    = 30
2026-12-23T13:37:51.1922602Z       + moid                                    = (known after apply)
2026-12-23T13:37:51.1922754Z       + name                                    = "CADDEAPLLX1893"
2026-12-23T13:37:51.1922898Z       + num_cores_per_socket                    = 1
2026-12-23T13:37:51.1923051Z       + num_cpus                                = 2
2026-12-23T13:37:51.1923183Z       + nvme_controller_count                   = 0
2026-12-23T13:37:51.1923323Z       + power_state                             = (known after apply)
2026-12-23T13:37:51.1923474Z       + poweron_timeout                         = 300
2026-12-23T13:37:51.1923622Z       + reboot_required                         = (known after apply)
2026-12-23T13:37:51.1923890Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-23T13:37:51.1924180Z       + run_tools_scripts_after_power_on        = true
2026-12-23T13:37:51.1924342Z       + run_tools_scripts_after_resume          = true
2026-12-23T13:37:51.1924496Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-23T13:37:51.1924671Z       + run_tools_scripts_before_guest_standby  = true
2026-12-23T13:37:51.1924824Z       + sata_controller_count                   = 0
2026-12-23T13:37:51.1924976Z       + scsi_bus_sharing                        = "noSharing"
2026-12-23T13:37:51.1925132Z       + scsi_controller_count                   = 1
2026-12-23T13:37:51.1925273Z       + scsi_type                               = "pvscsi"
2026-12-23T13:37:51.1925431Z       + shutdown_wait_timeout                   = 3
2026-12-23T13:37:51.1925582Z       + storage_policy_id                       = (known after apply)
2026-12-23T13:37:51.1925734Z       + swap_placement_policy                   = "inherit"
2026-12-23T13:37:51.1925884Z       + sync_time_with_host                     = true
2026-12-23T13:37:51.1926031Z       + tools_upgrade_policy                    = "manual"
2026-12-23T13:37:51.1926188Z       + uuid                                    = (known after apply)
2026-12-23T13:37:51.1926339Z       + vapp_transport                          = (known after apply)
2026-12-23T13:37:51.1926497Z       + vmware_tools_status                     = (known after apply)
2026-12-23T13:37:51.1926649Z       + vmx_path                                = (known after apply)
2026-12-23T13:37:51.1926794Z       + wait_for_guest_ip_timeout               = 0
2026-12-23T13:37:51.1926955Z       + wait_for_guest_net_routable             = true
2026-12-23T13:37:51.1927193Z       + wait_for_guest_net_timeout              = 5
2026-12-23T13:37:51.1927257Z 
2026-12-23T13:37:51.1927380Z       + clone {
2026-12-23T13:37:51.1927598Z           + template_uuid = "421d9631-a4a6-5e2c-a926-0bed90e01fa6"
2026-12-23T13:37:51.1927762Z           + timeout       = 30
2026-12-23T13:37:51.1927816Z 
2026-12-23T13:37:51.1927934Z           + customize {
2026-12-23T13:37:51.1928095Z               + dns_***_list = [
2026-12-23T13:37:51.1928230Z                   + "10.116.193.77",
2026-12-23T13:37:51.1928372Z                   + "10.116.193.78",
2026-12-23T13:37:51.1928560Z                 ]
2026-12-23T13:37:51.1928695Z               + ipv4_gateway    = "10.116.192.1"
2026-12-23T13:37:51.1928838Z               + timeout         = 10
2026-12-23T13:37:51.1928900Z 
2026-12-23T13:37:51.1929022Z               + linux_options {
2026-12-23T13:37:51.1929164Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-23T13:37:51.1929312Z                   + host_name    = "caddeapllx1893"
2026-12-23T13:37:51.1929461Z                   + hw_clock_utc = true
2026-12-23T13:37:51.1929588Z                 }
2026-12-23T13:37:51.1929634Z 
2026-12-23T13:37:51.1929754Z               + network_interface {
2026-12-23T13:37:51.1929907Z                   + ipv4_address = "10.116.198.157"
2026-12-23T13:37:51.1930051Z                   + ipv4_netmask = 19
2026-12-23T13:37:51.1930174Z                 }
2026-12-23T13:37:51.1930300Z               + network_interface {
2026-12-23T13:37:51.1930441Z                   + ipv4_address = "192.168.242.65"
2026-12-23T13:37:51.1930579Z                   + ipv4_netmask = 19
2026-12-23T13:37:51.1930713Z                 }
2026-12-23T13:37:51.1930822Z             }
2026-12-23T13:37:51.1930937Z         }
2026-12-23T13:37:51.1930982Z 
2026-12-23T13:37:51.1931104Z       + disk {
2026-12-23T13:37:51.1931230Z           + attach            = false
2026-12-23T13:37:51.1931367Z           + controller_type   = "scsi"
2026-12-23T13:37:51.1931597Z           + datastore_id      = "datastore-829894"
2026-12-23T13:37:51.1931760Z           + device_address    = (known after apply)
2026-12-23T13:37:51.1931905Z           + disk_mode         = "persistent"
2026-12-23T13:37:51.1932049Z           + disk_sharing      = "sharingNone"
2026-12-23T13:37:51.1932190Z           + eagerly_scrub     = false
2026-12-23T13:37:51.1932375Z           + io_limit          = -1
2026-12-23T13:37:51.1932505Z           + io_reservation    = 0
2026-12-23T13:37:51.1932640Z           + io_share_count    = 0
2026-12-23T13:37:51.1932783Z           + io_share_level    = "normal"
2026-12-23T13:37:51.1932917Z           + keep_on_remove    = false
2026-12-23T13:37:51.1933046Z           + key               = 0
2026-12-23T13:37:51.1933171Z           + label             = "disk0"
2026-12-23T13:37:51.1933309Z           + path              = (known after apply)
2026-12-23T13:37:51.1933450Z           + size              = 32
2026-12-23T13:37:51.1933594Z           + storage_policy_id = (known after apply)
2026-12-23T13:37:51.1933750Z           + thin_provisioned  = true
2026-12-23T13:37:51.1933881Z           + unit_number       = 0
2026-12-23T13:37:51.1934015Z           + uuid              = (known after apply)
2026-12-23T13:37:51.1934163Z           + write_through     = false
2026-12-23T13:37:51.1934280Z         }
2026-12-23T13:37:51.1934397Z       + disk {
2026-12-23T13:37:51.1934526Z           + attach            = false
2026-12-23T13:37:51.1934657Z           + controller_type   = "scsi"
2026-12-23T13:37:51.1934856Z           + datastore_id      = "datastore-829894"
2026-12-23T13:37:51.1935018Z           + device_address    = (known after apply)
2026-12-23T13:37:51.1935165Z           + disk_mode         = "persistent"
2026-12-23T13:37:51.1935308Z           + disk_sharing      = "sharingNone"
2026-12-23T13:37:51.1935448Z           + eagerly_scrub     = false
2026-12-23T13:37:51.1935578Z           + io_limit          = -1
2026-12-23T13:37:51.1935715Z           + io_reservation    = 0
2026-12-23T13:37:51.1935848Z           + io_share_count    = 0
2026-12-23T13:37:51.1935985Z           + io_share_level    = "normal"
2026-12-23T13:37:51.1936125Z           + keep_on_remove    = false
2026-12-23T13:37:51.1936247Z           + key               = 0
2026-12-23T13:37:51.1936372Z           + label             = "disk1"
2026-12-23T13:37:51.1936519Z           + path              = (known after apply)
2026-12-23T13:37:51.1936653Z           + size              = 1
2026-12-23T13:37:51.1936792Z           + storage_policy_id = (known after apply)
2026-12-23T13:37:51.1936933Z           + thin_provisioned  = true
2026-12-23T13:37:51.1937135Z           + unit_number       = 2
2026-12-23T13:37:51.1937313Z           + uuid              = (known after apply)
2026-12-23T13:37:51.1937459Z           + write_through     = false
2026-12-23T13:37:51.1937576Z         }
2026-12-23T13:37:51.1937619Z 
2026-12-23T13:37:51.1937740Z       + network_interface {
2026-12-23T13:37:51.1937886Z           + adapter_type          = "vmxnet3"
2026-12-23T13:37:51.1938026Z           + bandwidth_limit       = -1
2026-12-23T13:37:51.1938161Z           + bandwidth_reservation = 0
2026-12-23T13:37:51.1938316Z           + bandwidth_share_count = (known after apply)
2026-12-23T13:37:51.1938470Z           + bandwidth_share_level = "normal"
2026-12-23T13:37:51.1938634Z           + device_address        = (known after apply)
2026-12-23T13:37:51.1938789Z           + key                   = (known after apply)
2026-12-23T13:37:51.1938933Z           + mac_address           = (known after apply)
2026-12-23T13:37:51.1939142Z           + network_id            = "dvportgroup-68733"
2026-12-23T13:37:51.1939269Z         }
2026-12-23T13:37:51.1939393Z       + network_interface {
2026-12-23T13:37:51.1939541Z           + adapter_type          = "vmxnet3"
2026-12-23T13:37:51.1939677Z           + bandwidth_limit       = -1
2026-12-23T13:37:51.1939822Z           + bandwidth_reservation = 0
2026-12-23T13:37:51.1939971Z           + bandwidth_share_count = (known after apply)
2026-12-23T13:37:51.1940120Z           + bandwidth_share_level = "normal"
2026-12-23T13:37:51.1940282Z           + device_address        = (known after apply)
2026-12-23T13:37:51.1940422Z           + key                   = (known after apply)
2026-12-23T13:37:51.1940566Z           + mac_address           = (known after apply)
2026-12-23T13:37:51.1940761Z           + network_id            = "dvportgroup-72342"
2026-12-23T13:37:51.1940997Z         }
2026-12-23T13:37:51.1941108Z     }
2026-12-23T13:37:51.1941161Z 
2026-12-23T13:37:51.1941294Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-23T13:37:51.1941357Z 
2026-12-23T13:37:51.1941490Z Changes to Outputs:
2026-12-23T13:37:51.1941629Z   ~ log_consulta_tag = <<-EOT
2026-12-23T13:37:51.1941770Z         Response: <Response [201]>
2026-12-23T13:37:51.1941980Z         Autenticação realizada com sucesso v-center
2026-12-23T13:37:51.1942135Z         Response: <Response [200]>
2026-12-23T13:37:51.1942379Z       -  Headers:  {'vmware-api-session-id': 'a74904676af4789746934c04d926d4e7'}
2026-12-23T13:37:51.1942642Z       +  Headers:  {'vmware-api-session-id': '5afc701f9f829396a35298a695d5e48f'}
2026-12-23T13:37:51.1942815Z         Url Vcenter: 10.122.144.195
2026-12-23T13:37:51.1942967Z         Total de Categorias encontradas: 496
2026-12-23T13:37:51.1943118Z         Total de itens verificados: 496
2026-12-23T13:37:51.1943320Z         Sistema não encontrada na categoria ADDR
2026-12-23T13:37:51.1943464Z     EOT
2026-12-23T13:37:51.1943510Z 
2026-12-23T13:37:51.1943884Z ─────────────────────────────────────────────────────────────────────────────
2026-12-23T13:37:51.1943971Z 
2026-12-23T13:37:51.1944113Z Saved the plan to: tfplan.binary
2026-12-23T13:37:51.1944173Z 
2026-12-23T13:37:51.1944319Z To perform exactly these actions, run the following command to apply:
2026-12-23T13:37:51.1944491Z     terraform apply "tfplan.binary"
2026-12-23T13:37:52.3298426Z Recursos serão alterados. Abrindo mudança de HSI!
2026-12-23T13:38:32.6654937Z 
2026-12-23T13:38:32.6655993Z PLAY [Mudança de HSI] **********************************************************
2026-12-23T13:38:32.6934887Z Wednesday 23 December 2026  10:38:32 -0300 (0:00:00.098)       0:00:00.098 **** 
2026-12-23T13:39:03.5997752Z 
2026-12-23T13:39:03.5998421Z TASK [Gathering Facts] *********************************************************
2026-12-23T13:39:03.6001165Z ok: [localhost]
2026-12-23T13:39:03.6313650Z Wednesday 23 December 2026  10:39:03 -0300 (0:00:30.937)       0:00:31.036 **** 
2026-12-23T13:39:04.3118181Z 
2026-12-23T13:39:04.3118770Z TASK [Lendo arquivo tfplan.txt] ************************************************
2026-12-23T13:39:04.3119377Z ok: [localhost]
2026-12-23T13:39:04.3335487Z Wednesday 23 December 2026  10:39:04 -0300 (0:00:00.702)       0:00:31.738 **** 
2026-12-23T13:39:04.4170327Z 
2026-12-23T13:39:04.4170884Z TASK [Decodiciar conteudo do arquivo] ******************************************
2026-12-23T13:39:04.4172786Z ok: [localhost]
2026-12-23T13:39:04.4382158Z Wednesday 23 December 2026  10:39:04 -0300 (0:00:00.104)       0:00:31.843 **** 
2026-12-23T13:39:04.5202890Z 
2026-12-23T13:39:04.5204141Z TASK [Definindo variáveis de horários] *****************************************
2026-12-23T13:39:04.5204404Z ok: [localhost]
2026-12-23T13:39:04.5422366Z Wednesday 23 December 2026  10:39:04 -0300 (0:00:00.103)       0:00:31.947 **** 
2026-12-23T13:39:12.8969780Z 
2026-12-23T13:39:12.8970566Z TASK [Registrando Mudança de HSI] **********************************************
2026-12-23T13:39:12.8970758Z ok: [localhost]
2026-12-23T13:39:12.9211947Z Wednesday 23 December 2026  10:39:12 -0300 (0:00:08.378)       0:00:40.326 **** 
2026-12-23T13:39:13.0031684Z 
2026-12-23T13:39:13.0032445Z TASK [Mudança criada] **********************************************************
2026-12-23T13:39:13.0032640Z ok: [localhost] => {
2026-12-23T13:39:13.0032881Z     "msg": "Criado a Mudança de número: CRQ000001570604"
2026-12-23T13:39:13.0033024Z }
2026-12-23T13:39:13.0047870Z 
2026-12-23T13:39:13.0048378Z PLAY RECAP *********************************************************************
2026-12-23T13:39:13.0048672Z localhost                  : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T13:39:13.0048766Z 
2026-12-23T13:39:13.0049949Z Wednesday 23 December 2026  10:39:13 -0300 (0:00:00.084)       0:00:40.410 **** 
2026-12-23T13:39:13.0050612Z =============================================================================== 
2026-12-23T13:39:13.0050872Z Gathering Facts -------------------------------------------------------- 30.94s
2026-12-23T13:39:13.0051145Z Registrando Mudança de HSI ---------------------------------------------- 8.38s
2026-12-23T13:39:13.0051418Z Lendo arquivo tfplan.txt ------------------------------------------------ 0.70s
2026-12-23T13:39:13.0051668Z Decodiciar conteudo do arquivo ------------------------------------------ 0.10s
2026-12-23T13:39:13.0051942Z Definindo variáveis de horários ----------------------------------------- 0.10s
2026-12-23T13:39:13.0052195Z Mudança criada ---------------------------------------------------------- 0.08s
2026-12-23T13:39:13.0052385Z Playbook run took 0 days, 0 hours, 0 minutes, 40 seconds
2026-12-23T13:39:14.6658783Z data.vsphere_folder.folder: Reading...
2026-12-23T13:39:14.6672794Z data.vsphere_datacenter.dc: Reading...
2026-12-23T13:39:14.6683419Z data.vsphere_tag_category.addr: Reading...
2026-12-23T13:39:14.6750487Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-23T13:39:15.1012303Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-23T13:39:15.1030255Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-23T13:39:15.1048165Z data.external.consulta_tag: Reading...
2026-12-23T13:39:15.3512168Z data.vsphere_network.network_bck: Reading...
2026-12-23T13:39:15.3601037Z data.vsphere_virtual_machine.template: Reading...
2026-12-23T13:39:15.3635143Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-23T13:39:15.3635517Z data.vsphere_network.network: Reading...
2026-12-23T13:39:15.3658162Z data.vsphere_resource_pool.pool: Reading...
2026-12-23T13:39:15.3658486Z data.vsphere_network.network_bck_1: Reading...
2026-12-23T13:39:15.3672356Z data.vsphere_datastore.datastore: Reading...
2026-12-23T13:39:15.3706152Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-23T13:39:15.3878948Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-23T13:39:15.3890378Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-23T13:39:15.3919421Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-23T13:39:15.4080808Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-23T13:39:15.4246992Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-23T13:39:16.8560197Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421d9631-a4a6-5e2c-a926-0bed90e01fa6]
2026-12-23T13:39:20.5958105Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-23T13:39:20.6059513Z vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42020cbf-4ad7-b635-0f1d-67770c026779]
2026-12-23T13:39:20.9437368Z 
2026-12-23T13:39:20.9438127Z Terraform used the selected providers to generate the following execution
2026-12-23T13:39:20.9438490Z plan. Resource actions are indicated with the following symbols:
2026-12-23T13:39:20.9439514Z   + create
2026-12-23T13:39:20.9439851Z 
2026-12-23T13:39:20.9440210Z Terraform will perform the following actions:
2026-12-23T13:39:20.9440363Z 
2026-12-23T13:39:20.9545636Z   # vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"] will be created
2026-12-23T13:39:20.9546173Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-23T13:39:20.9547185Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIGEC-COMERCIAL-WEB-TQS - Template: eap71-jdk8-apache24-rhel79-v017 - caddeapllx1893.agil.nprd.caixa.gov.br"
2026-12-23T13:39:20.9547501Z       + boot_retry_delay                        = 10000
2026-12-23T13:39:20.9547668Z       + change_version                          = (known after apply)
2026-12-23T13:39:20.9547825Z       + cpu_limit                               = -1
2026-12-23T13:39:20.9549508Z       + cpu_share_count                         = (known after apply)
2026-12-23T13:39:20.9549715Z       + cpu_share_level                         = "normal"
2026-12-23T13:39:20.9550029Z       + datastore_id                            = "datastore-829894"
2026-12-23T13:39:20.9550234Z       + default_ip_address                      = (known after apply)
2026-12-23T13:39:20.9550393Z       + ept_rvi_mode                            = (known after apply)
2026-12-23T13:39:20.9550540Z       + extra_config                            = {
2026-12-23T13:39:20.9551196Z           + "default_ip"                 = "10.116.198.157"
2026-12-23T13:39:20.9551395Z           + "default_password"           = (sensitive value)
2026-12-23T13:39:20.9551576Z           + "default_satellite_password" = (sensitive value)
2026-12-23T13:39:20.9551745Z           + "default_satellite_url"      = (sensitive value)
2026-12-23T13:39:20.9552108Z           + "default_satellite_user"     = "***"
2026-12-23T13:39:20.9552288Z           + "default_user"               = (sensitive value)
2026-12-23T13:39:20.9552438Z         }
2026-12-23T13:39:20.9552582Z       + extra_config_reboot_required            = true
2026-12-23T13:39:20.9552733Z       + firmware                                = "bios"
2026-12-23T13:39:20.9552882Z       + force_power_off                         = true
2026-12-23T13:39:20.9553027Z       + guest_id                                = "rhel7_64Guest"
2026-12-23T13:39:20.9553253Z       + guest_ip_addresses                      = (known after apply)
2026-12-23T13:39:20.9553427Z       + hardware_version                        = (known after apply)
2026-12-23T13:39:20.9553590Z       + host_system_id                          = (known after apply)
2026-12-23T13:39:20.9553741Z       + hv_mode                                 = (known after apply)
2026-12-23T13:39:20.9553887Z       + id                                      = (known after apply)
2026-12-23T13:39:20.9554120Z       + ide_controller_count                    = 2
2026-12-23T13:39:20.9554267Z       + imported                                = (known after apply)
2026-12-23T13:39:20.9554415Z       + latency_sensitivity                     = "normal"
2026-12-23T13:39:20.9554565Z       + memory                                  = 4096
2026-12-23T13:39:20.9554950Z       + memory_limit                            = -1
2026-12-23T13:39:20.9555124Z       + memory_share_count                      = (known after apply)
2026-12-23T13:39:20.9555276Z       + memory_share_level                      = "normal"
2026-12-23T13:39:20.9555419Z       + migrate_wait_timeout                    = 30
2026-12-23T13:39:20.9555567Z       + moid                                    = (known after apply)
2026-12-23T13:39:20.9555709Z       + name                                    = "CADDEAPLLX1893"
2026-12-23T13:39:20.9555864Z       + num_cores_per_socket                    = 1
2026-12-23T13:39:20.9556005Z       + num_cpus                                = 2
2026-12-23T13:39:20.9556146Z       + nvme_controller_count                   = 0
2026-12-23T13:39:20.9556295Z       + power_state                             = (known after apply)
2026-12-23T13:39:20.9556443Z       + poweron_timeout                         = 300
2026-12-23T13:39:20.9556603Z       + reboot_required                         = (known after apply)
2026-12-23T13:39:20.9556840Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-23T13:39:20.9556995Z       + run_tools_scripts_after_power_on        = true
2026-12-23T13:39:20.9557259Z       + run_tools_scripts_after_resume          = true
2026-12-23T13:39:20.9557418Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-23T13:39:20.9557585Z       + run_tools_scripts_before_guest_standby  = true
2026-12-23T13:39:20.9557740Z       + sata_controller_count                   = 0
2026-12-23T13:39:20.9557891Z       + scsi_bus_sharing                        = "noSharing"
2026-12-23T13:39:20.9558041Z       + scsi_controller_count                   = 1
2026-12-23T13:39:20.9558289Z       + scsi_type                               = "pvscsi"
2026-12-23T13:39:20.9558449Z       + shutdown_wait_timeout                   = 3
2026-12-23T13:39:20.9558714Z       + storage_policy_id                       = (known after apply)
2026-12-23T13:39:20.9559153Z       + swap_placement_policy                   = "inherit"
2026-12-23T13:39:20.9559305Z       + sync_time_with_host                     = true
2026-12-23T13:39:20.9559454Z       + tools_upgrade_policy                    = "manual"
2026-12-23T13:39:20.9559616Z       + uuid                                    = (known after apply)
2026-12-23T13:39:20.9559770Z       + vapp_transport                          = (known after apply)
2026-12-23T13:39:20.9559934Z       + vmware_tools_status                     = (known after apply)
2026-12-23T13:39:20.9560085Z       + vmx_path                                = (known after apply)
2026-12-23T13:39:20.9560233Z       + wait_for_guest_ip_timeout               = 0
2026-12-23T13:39:20.9560398Z       + wait_for_guest_net_routable             = true
2026-12-23T13:39:20.9560551Z       + wait_for_guest_net_timeout              = 5
2026-12-23T13:39:20.9560610Z 
2026-12-23T13:39:20.9560729Z       + clone {
2026-12-23T13:39:20.9560963Z           + template_uuid = "421d9631-a4a6-5e2c-a926-0bed90e01fa6"
2026-12-23T13:39:20.9561116Z           + timeout       = 30
2026-12-23T13:39:20.9561166Z 
2026-12-23T13:39:20.9561283Z           + customize {
2026-12-23T13:39:20.9561448Z               + dns_***_list = [
2026-12-23T13:39:20.9561585Z                   + "10.116.193.77",
2026-12-23T13:39:20.9561717Z                   + "10.116.193.78",
2026-12-23T13:39:20.9561834Z                 ]
2026-12-23T13:39:20.9561971Z               + ipv4_gateway    = "10.116.192.1"
2026-12-23T13:39:20.9562122Z               + timeout         = 10
2026-12-23T13:39:20.9562176Z 
2026-12-23T13:39:20.9562294Z               + linux_options {
2026-12-23T13:39:20.9562449Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-23T13:39:20.9562612Z                   + host_name    = "caddeapllx1893"
2026-12-23T13:39:20.9562755Z                   + hw_clock_utc = true
2026-12-23T13:39:20.9562878Z                 }
2026-12-23T13:39:20.9562924Z 
2026-12-23T13:39:20.9563113Z               + network_interface {
2026-12-23T13:39:20.9563253Z                   + ipv4_address = "10.116.198.157"
2026-12-23T13:39:20.9563389Z                   + ipv4_netmask = 19
2026-12-23T13:39:20.9563511Z                 }
2026-12-23T13:39:20.9563632Z               + network_interface {
2026-12-23T13:39:20.9563772Z                   + ipv4_address = "192.168.242.65"
2026-12-23T13:39:20.9563914Z                   + ipv4_netmask = 19
2026-12-23T13:39:20.9564033Z                 }
2026-12-23T13:39:20.9564142Z             }
2026-12-23T13:39:20.9564251Z         }
2026-12-23T13:39:20.9564305Z 
2026-12-23T13:39:20.9564728Z       + disk {
2026-12-23T13:39:20.9564863Z           + attach            = false
2026-12-23T13:39:20.9565003Z           + controller_type   = "scsi"
2026-12-23T13:39:20.9565260Z           + datastore_id      = "datastore-829894"
2026-12-23T13:39:20.9565418Z           + device_address    = (known after apply)
2026-12-23T13:39:20.9565578Z           + disk_mode         = "persistent"
2026-12-23T13:39:20.9565730Z           + disk_sharing      = "sharingNone"
2026-12-23T13:39:20.9565871Z           + eagerly_scrub     = false
2026-12-23T13:39:20.9566005Z           + io_limit          = -1
2026-12-23T13:39:20.9566137Z           + io_reservation    = 0
2026-12-23T13:39:20.9566276Z           + io_share_count    = 0
2026-12-23T13:39:20.9566457Z           + io_share_level    = "normal"
2026-12-23T13:39:20.9566609Z           + keep_on_remove    = false
2026-12-23T13:39:20.9566736Z           + key               = 0
2026-12-23T13:39:20.9566865Z           + label             = "disk0"
2026-12-23T13:39:20.9567004Z           + path              = (known after apply)
2026-12-23T13:39:20.9567249Z           + size              = 32
2026-12-23T13:39:20.9567459Z           + storage_policy_id = (known after apply)
2026-12-23T13:39:20.9567601Z           + thin_provisioned  = true
2026-12-23T13:39:20.9567736Z           + unit_number       = 0
2026-12-23T13:39:20.9567884Z           + uuid              = (known after apply)
2026-12-23T13:39:20.9568028Z           + write_through     = false
2026-12-23T13:39:20.9568146Z         }
2026-12-23T13:39:20.9568262Z       + disk {
2026-12-23T13:39:20.9568391Z           + attach            = false
2026-12-23T13:39:20.9568531Z           + controller_type   = "scsi"
2026-12-23T13:39:20.9568733Z           + datastore_id      = "datastore-829894"
2026-12-23T13:39:20.9568886Z           + device_address    = (known after apply)
2026-12-23T13:39:20.9569030Z           + disk_mode         = "persistent"
2026-12-23T13:39:20.9569176Z           + disk_sharing      = "sharingNone"
2026-12-23T13:39:20.9569319Z           + eagerly_scrub     = false
2026-12-23T13:39:20.9569464Z           + io_limit          = -1
2026-12-23T13:39:20.9569597Z           + io_reservation    = 0
2026-12-23T13:39:20.9569728Z           + io_share_count    = 0
2026-12-23T13:39:20.9569865Z           + io_share_level    = "normal"
2026-12-23T13:39:20.9570004Z           + keep_on_remove    = false
2026-12-23T13:39:20.9570141Z           + key               = 0
2026-12-23T13:39:20.9570270Z           + label             = "disk1"
2026-12-23T13:39:20.9570409Z           + path              = (known after apply)
2026-12-23T13:39:20.9570541Z           + size              = 1
2026-12-23T13:39:20.9570679Z           + storage_policy_id = (known after apply)
2026-12-23T13:39:20.9570823Z           + thin_provisioned  = true
2026-12-23T13:39:20.9570961Z           + unit_number       = 2
2026-12-23T13:39:20.9571098Z           + uuid              = (known after apply)
2026-12-23T13:39:20.9571234Z           + write_through     = false
2026-12-23T13:39:20.9571349Z         }
2026-12-23T13:39:20.9571481Z 
2026-12-23T13:39:20.9571615Z       + network_interface {
2026-12-23T13:39:20.9571756Z           + adapter_type          = "vmxnet3"
2026-12-23T13:39:20.9571894Z           + bandwidth_limit       = -1
2026-12-23T13:39:20.9572034Z           + bandwidth_reservation = 0
2026-12-23T13:39:20.9572182Z           + bandwidth_share_count = (known after apply)
2026-12-23T13:39:20.9572510Z           + bandwidth_share_level = "normal"
2026-12-23T13:39:20.9572680Z           + device_address        = (known after apply)
2026-12-23T13:39:20.9572827Z           + key                   = (known after apply)
2026-12-23T13:39:20.9572973Z           + mac_address           = (known after apply)
2026-12-23T13:39:20.9573180Z           + network_id            = "dvportgroup-68733"
2026-12-23T13:39:20.9573317Z         }
2026-12-23T13:39:20.9573446Z       + network_interface {
2026-12-23T13:39:20.9573586Z           + adapter_type          = "vmxnet3"
2026-12-23T13:39:20.9573773Z           + bandwidth_limit       = -1
2026-12-23T13:39:20.9573913Z           + bandwidth_reservation = 0
2026-12-23T13:39:20.9574062Z           + bandwidth_share_count = (known after apply)
2026-12-23T13:39:20.9574223Z           + bandwidth_share_level = "normal"
2026-12-23T13:39:20.9574414Z           + device_address        = (known after apply)
2026-12-23T13:39:20.9574569Z           + key                   = (known after apply)
2026-12-23T13:39:20.9574709Z           + mac_address           = (known after apply)
2026-12-23T13:39:20.9574909Z           + network_id            = "dvportgroup-72342"
2026-12-23T13:39:20.9575043Z         }
2026-12-23T13:39:20.9575148Z     }
2026-12-23T13:39:20.9575191Z 
2026-12-23T13:39:20.9575321Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-23T13:39:20.9575393Z 
2026-12-23T13:39:20.9575566Z Changes to Outputs:
2026-12-23T13:39:20.9575702Z   ~ log_consulta_tag = <<-EOT
2026-12-23T13:39:20.9575842Z         Response: <Response [201]>
2026-12-23T13:39:20.9576054Z         Autenticação realizada com sucesso v-center
2026-12-23T13:39:20.9576210Z         Response: <Response [200]>
2026-12-23T13:39:20.9576500Z       -  Headers:  {'vmware-api-session-id': 'a74904676af4789746934c04d926d4e7'}
2026-12-23T13:39:20.9576755Z       +  Headers:  {'vmware-api-session-id': 'cdb50d539b43f25ac994ea240acd69d3'}
2026-12-23T13:39:20.9576922Z         Url Vcenter: 10.122.144.195
2026-12-23T13:39:20.9577132Z         Total de Categorias encontradas: 496
2026-12-23T13:39:20.9577301Z         Total de itens verificados: 496
2026-12-23T13:39:20.9577504Z         Sistema não encontrada na categoria ADDR
2026-12-23T13:39:20.9577637Z     EOT
2026-12-23T13:39:21.5078073Z vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"]: Creating...
2026-12-23T13:39:22.0218792Z 
2026-12-23T13:39:22.0219790Z Error: error cloning virtual machine: The name 'CADDEAPLLX1893' already exists.
2026-12-23T13:39:22.0219883Z 
2026-12-23T13:39:22.0220106Z   with vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"],
2026-12-23T13:39:22.0220399Z   on main.tf line 88, in resource "vsphere_virtual_machine" "vm":
2026-12-23T13:39:22.0220694Z   88: resource "vsphere_virtual_machine" "vm" {
2026-12-23T13:39:22.0220780Z 
2026-12-23T13:39:22.1610656Z ##[error]Bash exited with code '1'.
2026-12-23T13:39:22.1612128Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-23T13:39:22.1612936Z ##[error]
Error: error cloning virtual machine: The name 'CADDEAPLLX1893' already exists.

  with vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"],
  on main.tf line 88, in resource "vsphere_virtual_machine" "vm":
  88: resource "vsphere_virtual_machine" "vm" {


2026-12-23T13:39:22.1617442Z ##[section]Finishing: Terraform apply
