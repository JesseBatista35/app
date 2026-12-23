2026-12-23T15:49:48.8993116Z ##[section]Starting: Terraform apply
2026-12-23T15:49:48.8996932Z ==============================================================================
2026-12-23T15:49:48.8997021Z Task         : Bash
2026-12-23T15:49:48.8997084Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-23T15:49:48.8997157Z Version      : 3.227.0
2026-12-23T15:49:48.8997219Z Author       : Microsoft Corporation
2026-12-23T15:49:48.8997279Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-23T15:49:48.8997380Z ==============================================================================
2026-12-23T15:49:49.0544915Z Generating script.
2026-12-23T15:49:49.0558184Z ========================== Starting Command Output ===========================
2026-12-23T15:49:49.0567053Z [command]/bin/bash /opt/ads-agent/_work/_temp/0ee25243-dc70-4a97-adfd-2a7bccf61e63.sh
2026-12-23T15:50:20.6127466Z data.vsphere_tag_category.addr: Reading...
2026-12-23T15:50:20.6127745Z data.vsphere_datacenter.dc: Reading...
2026-12-23T15:50:20.6128377Z data.vsphere_folder.folder: Reading...
2026-12-23T15:50:20.6203231Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-23T15:50:21.0303826Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-23T15:50:21.0319682Z data.external.consulta_tag: Reading...
2026-12-23T15:50:21.0427084Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-23T15:50:21.2902300Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-23T15:50:21.2902600Z data.vsphere_network.network_bck_1: Reading...
2026-12-23T15:50:21.2902769Z data.vsphere_resource_pool.pool: Reading...
2026-12-23T15:50:21.2918633Z data.vsphere_network.network_bck: Reading...
2026-12-23T15:50:21.2922855Z data.vsphere_virtual_machine.template: Reading...
2026-12-23T15:50:21.2923489Z data.vsphere_datastore.datastore: Reading...
2026-12-23T15:50:21.2924711Z data.vsphere_network.network: Reading...
2026-12-23T15:50:21.3293762Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-23T15:50:21.3294162Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-23T15:50:21.3338322Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-23T15:50:21.3340436Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-23T15:50:21.3379469Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-23T15:50:21.3558858Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-23T15:50:23.1699879Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421d9631-a4a6-5e2c-a926-0bed90e01fa6]
2026-12-23T15:50:26.8651678Z data.external.consulta_tag: Read complete after 6s [id=-]
2026-12-23T15:50:27.1684165Z 
2026-12-23T15:50:27.1684949Z Terraform used the selected providers to generate the following execution
2026-12-23T15:50:27.1685187Z plan. Resource actions are indicated with the following symbols:
2026-12-23T15:50:27.1686430Z   + create
2026-12-23T15:50:27.1686637Z 
2026-12-23T15:50:27.1686985Z Terraform will perform the following actions:
2026-12-23T15:50:27.1687063Z 
2026-12-23T15:50:27.1815177Z   # vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"] will be created
2026-12-23T15:50:27.1815489Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-23T15:50:27.1816303Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIGEC-COMERCIAL-WEB-TQS - Template: eap71-jdk8-apache24-rhel79-v017 - caddeapllx1893.agil.nprd.caixa.gov.br"
2026-12-23T15:50:27.1816605Z       + boot_retry_delay                        = 10000
2026-12-23T15:50:27.1816865Z       + change_version                          = (known after apply)
2026-12-23T15:50:27.1818197Z       + cpu_limit                               = -1
2026-12-23T15:50:27.1818428Z       + cpu_share_count                         = (known after apply)
2026-12-23T15:50:27.1819198Z       + cpu_share_level                         = "normal"
2026-12-23T15:50:27.1819803Z       + datastore_id                            = "datastore-829894"
2026-12-23T15:50:27.1820029Z       + default_ip_address                      = (known after apply)
2026-12-23T15:50:27.1820223Z       + ept_rvi_mode                            = (known after apply)
2026-12-23T15:50:27.1820379Z       + extra_config                            = {
2026-12-23T15:50:27.1820558Z           + "default_ip"                 = "10.116.198.157"
2026-12-23T15:50:27.1820716Z           + "default_password"           = (sensitive value)
2026-12-23T15:50:27.1820884Z           + "default_satellite_password" = (sensitive value)
2026-12-23T15:50:27.1821053Z           + "default_satellite_url"      = (sensitive value)
2026-12-23T15:50:27.1821556Z           + "default_satellite_user"     = "***"
2026-12-23T15:50:27.1821712Z           + "default_user"               = (sensitive value)
2026-12-23T15:50:27.1821857Z         }
2026-12-23T15:50:27.1821997Z       + extra_config_reboot_required            = true
2026-12-23T15:50:27.1822394Z       + firmware                                = "bios"
2026-12-23T15:50:27.1822602Z       + force_power_off                         = true
2026-12-23T15:50:27.1822754Z       + guest_id                                = "rhel7_64Guest"
2026-12-23T15:50:27.1822924Z       + guest_ip_addresses                      = (known after apply)
2026-12-23T15:50:27.1823358Z       + hardware_version                        = (known after apply)
2026-12-23T15:50:27.1823513Z       + host_system_id                          = (known after apply)
2026-12-23T15:50:27.1823667Z       + hv_mode                                 = (known after apply)
2026-12-23T15:50:27.1823809Z       + id                                      = (known after apply)
2026-12-23T15:50:27.1823966Z       + ide_controller_count                    = 2
2026-12-23T15:50:27.1824120Z       + imported                                = (known after apply)
2026-12-23T15:50:27.1824270Z       + latency_sensitivity                     = "normal"
2026-12-23T15:50:27.1824417Z       + memory                                  = 4096
2026-12-23T15:50:27.1824569Z       + memory_limit                            = -1
2026-12-23T15:50:27.1824717Z       + memory_share_count                      = (known after apply)
2026-12-23T15:50:27.1824870Z       + memory_share_level                      = "normal"
2026-12-23T15:50:27.1825021Z       + migrate_wait_timeout                    = 30
2026-12-23T15:50:27.1825176Z       + moid                                    = (known after apply)
2026-12-23T15:50:27.1825326Z       + name                                    = "CADDEAPLLX1893"
2026-12-23T15:50:27.1825475Z       + num_cores_per_socket                    = 1
2026-12-23T15:50:27.1825625Z       + num_cpus                                = 2
2026-12-23T15:50:27.1825778Z       + nvme_controller_count                   = 0
2026-12-23T15:50:27.1825925Z       + power_state                             = (known after apply)
2026-12-23T15:50:27.1826071Z       + poweron_timeout                         = 300
2026-12-23T15:50:27.1826215Z       + reboot_required                         = (known after apply)
2026-12-23T15:50:27.1826455Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-23T15:50:27.1826615Z       + run_tools_scripts_after_power_on        = true
2026-12-23T15:50:27.1826887Z       + run_tools_scripts_after_resume          = true
2026-12-23T15:50:27.1827051Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-23T15:50:27.1827219Z       + run_tools_scripts_before_guest_standby  = true
2026-12-23T15:50:27.1827370Z       + sata_controller_count                   = 0
2026-12-23T15:50:27.1827520Z       + scsi_bus_sharing                        = "noSharing"
2026-12-23T15:50:27.1827671Z       + scsi_controller_count                   = 1
2026-12-23T15:50:27.1827812Z       + scsi_type                               = "pvscsi"
2026-12-23T15:50:27.1828066Z       + shutdown_wait_timeout                   = 3
2026-12-23T15:50:27.1828222Z       + storage_policy_id                       = (known after apply)
2026-12-23T15:50:27.1828374Z       + swap_placement_policy                   = "inherit"
2026-12-23T15:50:27.1829365Z       + sync_time_with_host                     = true
2026-12-23T15:50:27.1829587Z       + tools_upgrade_policy                    = "manual"
2026-12-23T15:50:27.1829749Z       + uuid                                    = (known after apply)
2026-12-23T15:50:27.1830157Z       + vapp_transport                          = (known after apply)
2026-12-23T15:50:27.1830327Z       + vmware_tools_status                     = (known after apply)
2026-12-23T15:50:27.1830505Z       + vmx_path                                = (known after apply)
2026-12-23T15:50:27.1830656Z       + wait_for_guest_ip_timeout               = 0
2026-12-23T15:50:27.1830835Z       + wait_for_guest_net_routable             = true
2026-12-23T15:50:27.1830991Z       + wait_for_guest_net_timeout              = 5
2026-12-23T15:50:27.1831061Z 
2026-12-23T15:50:27.1831229Z       + clone {
2026-12-23T15:50:27.1831510Z           + template_uuid = "421d9631-a4a6-5e2c-a926-0bed90e01fa6"
2026-12-23T15:50:27.1831662Z           + timeout       = 30
2026-12-23T15:50:27.1831715Z 
2026-12-23T15:50:27.1831845Z           + customize {
2026-12-23T15:50:27.1832026Z               + dns_***_list = [
2026-12-23T15:50:27.1832198Z                   + "10.116.193.77",
2026-12-23T15:50:27.1832572Z                   + "10.116.193.78",
2026-12-23T15:50:27.1832706Z                 ]
2026-12-23T15:50:27.1832844Z               + ipv4_gateway    = "10.116.192.1"
2026-12-23T15:50:27.1832981Z               + timeout         = 10
2026-12-23T15:50:27.1833032Z 
2026-12-23T15:50:27.1833168Z               + linux_options {
2026-12-23T15:50:27.1833310Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-23T15:50:27.1833466Z                   + host_name    = "caddeapllx1893"
2026-12-23T15:50:27.1833612Z                   + hw_clock_utc = true
2026-12-23T15:50:27.1833742Z                 }
2026-12-23T15:50:27.1833789Z 
2026-12-23T15:50:27.1833912Z               + network_interface {
2026-12-23T15:50:27.1834057Z                   + ipv4_address = "10.116.198.157"
2026-12-23T15:50:27.1834209Z                   + ipv4_netmask = 19
2026-12-23T15:50:27.1834335Z                 }
2026-12-23T15:50:27.1834457Z               + network_interface {
2026-12-23T15:50:27.1834638Z                   + ipv4_address = "192.168.242.65"
2026-12-23T15:50:27.1834863Z                   + ipv4_netmask = 19
2026-12-23T15:50:27.1834986Z                 }
2026-12-23T15:50:27.1835095Z             }
2026-12-23T15:50:27.1835207Z         }
2026-12-23T15:50:27.1835260Z 
2026-12-23T15:50:27.1835369Z       + disk {
2026-12-23T15:50:27.1835494Z           + attach            = false
2026-12-23T15:50:27.1835632Z           + controller_type   = "scsi"
2026-12-23T15:50:27.1835852Z           + datastore_id      = "datastore-829894"
2026-12-23T15:50:27.1836006Z           + device_address    = (known after apply)
2026-12-23T15:50:27.1836150Z           + disk_mode         = "persistent"
2026-12-23T15:50:27.1836295Z           + disk_sharing      = "sharingNone"
2026-12-23T15:50:27.1836435Z           + eagerly_scrub     = false
2026-12-23T15:50:27.1836576Z           + io_limit          = -1
2026-12-23T15:50:27.1836872Z           + io_reservation    = 0
2026-12-23T15:50:27.1837079Z           + io_share_count    = 0
2026-12-23T15:50:27.1837230Z           + io_share_level    = "normal"
2026-12-23T15:50:27.1837385Z           + keep_on_remove    = false
2026-12-23T15:50:27.1837533Z           + key               = 0
2026-12-23T15:50:27.1837663Z           + label             = "disk0"
2026-12-23T15:50:27.1837802Z           + path              = (known after apply)
2026-12-23T15:50:27.1837938Z           + size              = 32
2026-12-23T15:50:27.1838089Z           + storage_policy_id = (known after apply)
2026-12-23T15:50:27.1838331Z           + thin_provisioned  = true
2026-12-23T15:50:27.1838465Z           + unit_number       = 0
2026-12-23T15:50:27.1838658Z           + uuid              = (known after apply)
2026-12-23T15:50:27.1838814Z           + write_through     = false
2026-12-23T15:50:27.1838937Z         }
2026-12-23T15:50:27.1839052Z       + disk {
2026-12-23T15:50:27.1839179Z           + attach            = false
2026-12-23T15:50:27.1839325Z           + controller_type   = "scsi"
2026-12-23T15:50:27.1839530Z           + datastore_id      = "datastore-829894"
2026-12-23T15:50:27.1839682Z           + device_address    = (known after apply)
2026-12-23T15:50:27.1839827Z           + disk_mode         = "persistent"
2026-12-23T15:50:27.1839973Z           + disk_sharing      = "sharingNone"
2026-12-23T15:50:27.1840132Z           + eagerly_scrub     = false
2026-12-23T15:50:27.1840266Z           + io_limit          = -1
2026-12-23T15:50:27.1840396Z           + io_reservation    = 0
2026-12-23T15:50:27.1840527Z           + io_share_count    = 0
2026-12-23T15:50:27.1840680Z           + io_share_level    = "normal"
2026-12-23T15:50:27.1840822Z           + keep_on_remove    = false
2026-12-23T15:50:27.1840994Z           + key               = 0
2026-12-23T15:50:27.1841182Z           + label             = "disk1"
2026-12-23T15:50:27.1841387Z           + path              = (known after apply)
2026-12-23T15:50:27.1841553Z           + size              = 1
2026-12-23T15:50:27.1841699Z           + storage_policy_id = (known after apply)
2026-12-23T15:50:27.1841918Z           + thin_provisioned  = true
2026-12-23T15:50:27.1842051Z           + unit_number       = 2
2026-12-23T15:50:27.1842242Z           + uuid              = (known after apply)
2026-12-23T15:50:27.1842431Z           + write_through     = false
2026-12-23T15:50:27.1842547Z         }
2026-12-23T15:50:27.1842590Z 
2026-12-23T15:50:27.1842724Z       + network_interface {
2026-12-23T15:50:27.1842867Z           + adapter_type          = "vmxnet3"
2026-12-23T15:50:27.1843015Z           + bandwidth_limit       = -1
2026-12-23T15:50:27.1843155Z           + bandwidth_reservation = 0
2026-12-23T15:50:27.1843319Z           + bandwidth_share_count = (known after apply)
2026-12-23T15:50:27.1843476Z           + bandwidth_share_level = "normal"
2026-12-23T15:50:27.1843630Z           + device_address        = (known after apply)
2026-12-23T15:50:27.1843779Z           + key                   = (known after apply)
2026-12-23T15:50:27.1843940Z           + mac_address           = (known after apply)
2026-12-23T15:50:27.1844147Z           + network_id            = "dvportgroup-68733"
2026-12-23T15:50:27.1844274Z         }
2026-12-23T15:50:27.1844394Z       + network_interface {
2026-12-23T15:50:27.1844546Z           + adapter_type          = "vmxnet3"
2026-12-23T15:50:27.1844771Z           + bandwidth_limit       = -1
2026-12-23T15:50:27.1844932Z           + bandwidth_reservation = 0
2026-12-23T15:50:27.1845082Z           + bandwidth_share_count = (known after apply)
2026-12-23T15:50:27.1845234Z           + bandwidth_share_level = "normal"
2026-12-23T15:50:27.1845400Z           + device_address        = (known after apply)
2026-12-23T15:50:27.1845538Z           + key                   = (known after apply)
2026-12-23T15:50:27.1845677Z           + mac_address           = (known after apply)
2026-12-23T15:50:27.1845872Z           + network_id            = "dvportgroup-72342"
2026-12-23T15:50:27.1846008Z         }
2026-12-23T15:50:27.1846123Z     }
2026-12-23T15:50:27.1846167Z 
2026-12-23T15:50:27.1846302Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-23T15:50:27.1846376Z 
2026-12-23T15:50:27.1846496Z Changes to Outputs:
2026-12-23T15:50:27.1846629Z   + log_consulta_tag = <<-EOT
2026-12-23T15:50:27.1846870Z         Response: <Response [201]>
2026-12-23T15:50:27.1847092Z         Autenticação realizada com sucesso v-center
2026-12-23T15:50:27.1847241Z         Response: <Response [200]>
2026-12-23T15:50:27.1847474Z          Headers:  {'vmware-api-session-id': '5b279a5cd5c87ccdb21b92af4d7d06f6'}
2026-12-23T15:50:27.1847722Z         Url Vcenter: 10.122.144.195
2026-12-23T15:50:27.1847874Z         Total de Categorias encontradas: 496
2026-12-23T15:50:27.1848031Z         Total de itens verificados: 496
2026-12-23T15:50:27.1848236Z         Sistema não encontrada na categoria ADDR
2026-12-23T15:50:27.1848369Z     EOT
2026-12-23T15:50:27.1848430Z 
2026-12-23T15:50:27.1848948Z ─────────────────────────────────────────────────────────────────────────────
2026-12-23T15:50:27.1849034Z 
2026-12-23T15:50:27.1849180Z Saved the plan to: tfplan.binary
2026-12-23T15:50:27.1849240Z 
2026-12-23T15:50:27.1849389Z To perform exactly these actions, run the following command to apply:
2026-12-23T15:50:27.1849568Z     terraform apply "tfplan.binary"
2026-12-23T15:50:28.3695068Z Recursos serão alterados. Abrindo mudança de HSI!
2026-12-23T15:52:08.2103349Z 
2026-12-23T15:52:08.2107431Z PLAY [Mudança de HSI] **********************************************************
2026-12-23T15:52:08.2351717Z Wednesday 23 December 2026  12:52:08 -0300 (0:00:00.087)       0:00:00.087 **** 
2026-12-23T15:52:38.1673093Z 
2026-12-23T15:52:38.1673722Z TASK [Gathering Facts] *********************************************************
2026-12-23T15:52:38.1673904Z ok: [localhost]
2026-12-23T15:52:38.2045806Z Wednesday 23 December 2026  12:52:38 -0300 (0:00:29.969)       0:00:30.056 **** 
2026-12-23T15:52:38.9602579Z 
2026-12-23T15:52:38.9603740Z TASK [Lendo arquivo tfplan.txt] ************************************************
2026-12-23T15:52:38.9604420Z ok: [localhost]
2026-12-23T15:52:38.9869347Z Wednesday 23 December 2026  12:52:38 -0300 (0:00:00.782)       0:00:30.838 **** 
2026-12-23T15:52:39.0728436Z 
2026-12-23T15:52:39.0729092Z TASK [Decodiciar conteudo do arquivo] ******************************************
2026-12-23T15:52:39.0729460Z ok: [localhost]
2026-12-23T15:52:39.1027363Z Wednesday 23 December 2026  12:52:39 -0300 (0:00:00.115)       0:00:30.954 **** 
2026-12-23T15:52:39.1872480Z 
2026-12-23T15:52:39.1873454Z TASK [Definindo variáveis de horários] *****************************************
2026-12-23T15:52:39.1873686Z ok: [localhost]
2026-12-23T15:52:39.2141093Z Wednesday 23 December 2026  12:52:39 -0300 (0:00:00.111)       0:00:31.065 **** 
2026-12-23T15:52:44.0650883Z 
2026-12-23T15:52:44.0652014Z TASK [Registrando Mudança de HSI] **********************************************
2026-12-23T15:52:44.0652349Z ok: [localhost]
2026-12-23T15:52:44.0912579Z Wednesday 23 December 2026  12:52:44 -0300 (0:00:04.877)       0:00:35.943 **** 
2026-12-23T15:52:44.1873523Z 
2026-12-23T15:52:44.1874986Z TASK [Mudança criada] **********************************************************
2026-12-23T15:52:44.1875258Z ok: [localhost] => {
2026-12-23T15:52:44.1875550Z     "msg": "Criado a Mudança de número: CRQ000001570409"
2026-12-23T15:52:44.1877668Z }
2026-12-23T15:52:44.1889716Z 
2026-12-23T15:52:44.1891783Z PLAY RECAP *********************************************************************
2026-12-23T15:52:44.1892346Z localhost                  : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2026-12-23T15:52:44.1892686Z 
2026-12-23T15:52:44.1893579Z Wednesday 23 December 2026  12:52:44 -0300 (0:00:00.098)       0:00:36.041 **** 
2026-12-23T15:52:44.1893878Z =============================================================================== 
2026-12-23T15:52:44.1894207Z Gathering Facts -------------------------------------------------------- 29.97s
2026-12-23T15:52:44.1894559Z Registrando Mudança de HSI ---------------------------------------------- 4.88s
2026-12-23T15:52:44.1894983Z Lendo arquivo tfplan.txt ------------------------------------------------ 0.78s
2026-12-23T15:52:44.1895390Z Decodiciar conteudo do arquivo ------------------------------------------ 0.12s
2026-12-23T15:52:44.1895644Z Definindo variáveis de horários ----------------------------------------- 0.11s
2026-12-23T15:52:44.1895891Z Mudança criada ---------------------------------------------------------- 0.10s
2026-12-23T15:52:44.1896087Z Playbook run took 0 days, 0 hours, 0 minutes, 35 seconds
2026-12-23T15:52:45.7248745Z data.vsphere_tag_category.addr: Reading...
2026-12-23T15:52:45.7249054Z data.vsphere_datacenter.dc: Reading...
2026-12-23T15:52:45.7249228Z data.vsphere_folder.folder: Reading...
2026-12-23T15:52:45.7329397Z data.vsphere_folder.folder: Read complete after 0s [id=group-v22]
2026-12-23T15:52:46.1142304Z data.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21]
2026-12-23T15:52:46.1177000Z data.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL]
2026-12-23T15:52:46.1192841Z data.external.consulta_tag: Reading...
2026-12-23T15:52:46.3564322Z data.vsphere_compute_cluster.cluster: Reading...
2026-12-23T15:52:46.3568317Z data.vsphere_network.network_bck_1: Reading...
2026-12-23T15:52:46.3570924Z data.vsphere_resource_pool.pool: Reading...
2026-12-23T15:52:46.3576520Z data.vsphere_network.network: Reading...
2026-12-23T15:52:46.3586031Z data.vsphere_network.network_bck: Reading...
2026-12-23T15:52:46.3594026Z data.vsphere_virtual_machine.template: Reading...
2026-12-23T15:52:46.3606480Z data.vsphere_datastore.datastore: Reading...
2026-12-23T15:52:46.3804771Z data.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342]
2026-12-23T15:52:46.3836016Z data.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714]
2026-12-23T15:52:46.3863717Z data.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077]
2026-12-23T15:52:46.3867193Z data.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733]
2026-12-23T15:52:46.4028379Z data.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514]
2026-12-23T15:52:46.4122920Z data.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894]
2026-12-23T15:52:47.7394958Z data.vsphere_virtual_machine.template: Read complete after 2s [id=421d9631-a4a6-5e2c-a926-0bed90e01fa6]
2026-12-23T15:52:56.1208757Z data.external.consulta_tag: Still reading... [10s elapsed]
2026-12-23T15:53:06.1213234Z data.external.consulta_tag: Still reading... [20s elapsed]
2026-12-23T15:53:16.1215745Z data.external.consulta_tag: Still reading... [30s elapsed]
2026-12-23T15:53:22.0072678Z data.external.consulta_tag: Read complete after 36s [id=-]
2026-12-23T15:53:22.3011045Z 
2026-12-23T15:53:22.3011802Z Terraform used the selected providers to generate the following execution
2026-12-23T15:53:22.3012137Z plan. Resource actions are indicated with the following symbols:
2026-12-23T15:53:22.3012759Z   + create
2026-12-23T15:53:22.3012861Z 
2026-12-23T15:53:22.3013058Z Terraform will perform the following actions:
2026-12-23T15:53:22.3013169Z 
2026-12-23T15:53:22.3160880Z   # vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"] will be created
2026-12-23T15:53:22.3161191Z   + resource "vsphere_virtual_machine" "vm" {
2026-12-23T15:53:22.3161758Z       + annotation                              = "Provisionado via automação : Terraform/Packer - Esteiras Ageis - SIGEC-COMERCIAL-WEB-TQS - Template: eap71-jdk8-apache24-rhel79-v017 - caddeapllx1893.agil.nprd.caixa.gov.br"
2026-12-23T15:53:22.3162020Z       + boot_retry_delay                        = 10000
2026-12-23T15:53:22.3162288Z       + change_version                          = (known after apply)
2026-12-23T15:53:22.3162442Z       + cpu_limit                               = -1
2026-12-23T15:53:22.3162594Z       + cpu_share_count                         = (known after apply)
2026-12-23T15:53:22.3162754Z       + cpu_share_level                         = "normal"
2026-12-23T15:53:22.3162999Z       + datastore_id                            = "datastore-829894"
2026-12-23T15:53:22.3163351Z       + default_ip_address                      = (known after apply)
2026-12-23T15:53:22.3163513Z       + ept_rvi_mode                            = (known after apply)
2026-12-23T15:53:22.3163663Z       + extra_config                            = {
2026-12-23T15:53:22.3163817Z           + "default_ip"                 = "10.116.198.157"
2026-12-23T15:53:22.3164362Z           + "default_password"           = (sensitive value)
2026-12-23T15:53:22.3164579Z           + "default_satellite_password" = (sensitive value)
2026-12-23T15:53:22.3164752Z           + "default_satellite_url"      = (sensitive value)
2026-12-23T15:53:22.3170844Z           + "default_satellite_user"     = "***"
2026-12-23T15:53:22.3171098Z           + "default_user"               = (sensitive value)
2026-12-23T15:53:22.3171234Z         }
2026-12-23T15:53:22.3171374Z       + extra_config_reboot_required            = true
2026-12-23T15:53:22.3171628Z       + firmware                                = "bios"
2026-12-23T15:53:22.3171810Z       + force_power_off                         = true
2026-12-23T15:53:22.3171956Z       + guest_id                                = "rhel7_64Guest"
2026-12-23T15:53:22.3172116Z       + guest_ip_addresses                      = (known after apply)
2026-12-23T15:53:22.3172359Z       + hardware_version                        = (known after apply)
2026-12-23T15:53:22.3172630Z       + host_system_id                          = (known after apply)
2026-12-23T15:53:22.3172810Z       + hv_mode                                 = (known after apply)
2026-12-23T15:53:22.3172954Z       + id                                      = (known after apply)
2026-12-23T15:53:22.3173165Z       + ide_controller_count                    = 2
2026-12-23T15:53:22.3173329Z       + imported                                = (known after apply)
2026-12-23T15:53:22.3173623Z       + latency_sensitivity                     = "normal"
2026-12-23T15:53:22.3174147Z       + memory                                  = 4096
2026-12-23T15:53:22.3174316Z       + memory_limit                            = -1
2026-12-23T15:53:22.3174500Z       + memory_share_count                      = (known after apply)
2026-12-23T15:53:22.3174690Z       + memory_share_level                      = "normal"
2026-12-23T15:53:22.3176359Z       + migrate_wait_timeout                    = 30
2026-12-23T15:53:22.3176586Z       + moid                                    = (known after apply)
2026-12-23T15:53:22.3176853Z       + name                                    = "CADDEAPLLX1893"
2026-12-23T15:53:22.3177006Z       + num_cores_per_socket                    = 1
2026-12-23T15:53:22.3177154Z       + num_cpus                                = 2
2026-12-23T15:53:22.3177294Z       + nvme_controller_count                   = 0
2026-12-23T15:53:22.3177439Z       + power_state                             = (known after apply)
2026-12-23T15:53:22.3177587Z       + poweron_timeout                         = 300
2026-12-23T15:53:22.3177741Z       + reboot_required                         = (known after apply)
2026-12-23T15:53:22.3178044Z       + resource_pool_id                        = "resgroup-1062077"
2026-12-23T15:53:22.3178207Z       + run_tools_scripts_after_power_on        = true
2026-12-23T15:53:22.3178368Z       + run_tools_scripts_after_resume          = true
2026-12-23T15:53:22.3178602Z       + run_tools_scripts_before_guest_shutdown = true
2026-12-23T15:53:22.3178793Z       + run_tools_scripts_before_guest_standby  = true
2026-12-23T15:53:22.3178973Z       + sata_controller_count                   = 0
2026-12-23T15:53:22.3179122Z       + scsi_bus_sharing                        = "noSharing"
2026-12-23T15:53:22.3179301Z       + scsi_controller_count                   = 1
2026-12-23T15:53:22.3179446Z       + scsi_type                               = "pvscsi"
2026-12-23T15:53:22.3179678Z       + shutdown_wait_timeout                   = 3
2026-12-23T15:53:22.3179836Z       + storage_policy_id                       = (known after apply)
2026-12-23T15:53:22.3179991Z       + swap_placement_policy                   = "inherit"
2026-12-23T15:53:22.3180193Z       + sync_time_with_host                     = true
2026-12-23T15:53:22.3180354Z       + tools_upgrade_policy                    = "manual"
2026-12-23T15:53:22.3180502Z       + uuid                                    = (known after apply)
2026-12-23T15:53:22.3180648Z       + vapp_transport                          = (known after apply)
2026-12-23T15:53:22.3180966Z       + vmware_tools_status                     = (known after apply)
2026-12-23T15:53:22.3181192Z       + vmx_path                                = (known after apply)
2026-12-23T15:53:22.3181430Z       + wait_for_guest_ip_timeout               = 0
2026-12-23T15:53:22.3181587Z       + wait_for_guest_net_routable             = true
2026-12-23T15:53:22.3181748Z       + wait_for_guest_net_timeout              = 5
2026-12-23T15:53:22.3181815Z 
2026-12-23T15:53:22.3181934Z       + clone {
2026-12-23T15:53:22.3182159Z           + template_uuid = "421d9631-a4a6-5e2c-a926-0bed90e01fa6"
2026-12-23T15:53:22.3182316Z           + timeout       = 30
2026-12-23T15:53:22.3182368Z 
2026-12-23T15:53:22.3182488Z           + customize {
2026-12-23T15:53:22.3182667Z               + dns_***_list = [
2026-12-23T15:53:22.3182801Z                   + "10.116.193.77",
2026-12-23T15:53:22.3182937Z                   + "10.116.193.78",
2026-12-23T15:53:22.3183061Z                 ]
2026-12-23T15:53:22.3183203Z               + ipv4_gateway    = "10.116.192.1"
2026-12-23T15:53:22.3183339Z               + timeout         = 10
2026-12-23T15:53:22.3183393Z 
2026-12-23T15:53:22.3183509Z               + linux_options {
2026-12-23T15:53:22.3183655Z                   + domain       = "agil.nprd.caixa.gov.br"
2026-12-23T15:53:22.3183808Z                   + host_name    = "caddeapllx1893"
2026-12-23T15:53:22.3183946Z                   + hw_clock_utc = true
2026-12-23T15:53:22.3184156Z                 }
2026-12-23T15:53:22.3184210Z 
2026-12-23T15:53:22.3184335Z               + network_interface {
2026-12-23T15:53:22.3184476Z                   + ipv4_address = "10.116.198.157"
2026-12-23T15:53:22.3184615Z                   + ipv4_netmask = 19
2026-12-23T15:53:22.3184745Z                 }
2026-12-23T15:53:22.3184930Z               + network_interface {
2026-12-23T15:53:22.3185075Z                   + ipv4_address = "192.168.242.65"
2026-12-23T15:53:22.3185218Z                   + ipv4_netmask = 19
2026-12-23T15:53:22.3185348Z                 }
2026-12-23T15:53:22.3185457Z             }
2026-12-23T15:53:22.3185566Z         }
2026-12-23T15:53:22.3185610Z 
2026-12-23T15:53:22.3185726Z       + disk {
2026-12-23T15:53:22.3185849Z           + attach            = false
2026-12-23T15:53:22.3185981Z           + controller_type   = "scsi"
2026-12-23T15:53:22.3186185Z           + datastore_id      = "datastore-829894"
2026-12-23T15:53:22.3186382Z           + device_address    = (known after apply)
2026-12-23T15:53:22.3186550Z           + disk_mode         = "persistent"
2026-12-23T15:53:22.3186767Z           + disk_sharing      = "sharingNone"
2026-12-23T15:53:22.3186919Z           + eagerly_scrub     = false
2026-12-23T15:53:22.3187053Z           + io_limit          = -1
2026-12-23T15:53:22.3187191Z           + io_reservation    = 0
2026-12-23T15:53:22.3187321Z           + io_share_count    = 0
2026-12-23T15:53:22.3187456Z           + io_share_level    = "normal"
2026-12-23T15:53:22.3187592Z           + keep_on_remove    = false
2026-12-23T15:53:22.3187724Z           + key               = 0
2026-12-23T15:53:22.3187854Z           + label             = "disk0"
2026-12-23T15:53:22.3187991Z           + path              = (known after apply)
2026-12-23T15:53:22.3188122Z           + size              = 32
2026-12-23T15:53:22.3188268Z           + storage_policy_id = (known after apply)
2026-12-23T15:53:22.3188412Z           + thin_provisioned  = true
2026-12-23T15:53:22.3188548Z           + unit_number       = 0
2026-12-23T15:53:22.3188682Z           + uuid              = (known after apply)
2026-12-23T15:53:22.3188816Z           + write_through     = false
2026-12-23T15:53:22.3188959Z         }
2026-12-23T15:53:22.3189094Z       + disk {
2026-12-23T15:53:22.3189218Z           + attach            = false
2026-12-23T15:53:22.3189345Z           + controller_type   = "scsi"
2026-12-23T15:53:22.3189555Z           + datastore_id      = "datastore-829894"
2026-12-23T15:53:22.3189705Z           + device_address    = (known after apply)
2026-12-23T15:53:22.3190017Z           + disk_mode         = "persistent"
2026-12-23T15:53:22.3190208Z           + disk_sharing      = "sharingNone"
2026-12-23T15:53:22.3190358Z           + eagerly_scrub     = false
2026-12-23T15:53:22.3190487Z           + io_limit          = -1
2026-12-23T15:53:22.3190615Z           + io_reservation    = 0
2026-12-23T15:53:22.3190742Z           + io_share_count    = 0
2026-12-23T15:53:22.3190943Z           + io_share_level    = "normal"
2026-12-23T15:53:22.3191091Z           + keep_on_remove    = false
2026-12-23T15:53:22.3191218Z           + key               = 0
2026-12-23T15:53:22.3192294Z           + label             = "disk1"
2026-12-23T15:53:22.3192471Z           + path              = (known after apply)
2026-12-23T15:53:22.3192615Z           + size              = 1
2026-12-23T15:53:22.3192756Z           + storage_policy_id = (known after apply)
2026-12-23T15:53:22.3192900Z           + thin_provisioned  = true
2026-12-23T15:53:22.3193040Z           + unit_number       = 2
2026-12-23T15:53:22.3193235Z           + uuid              = (known after apply)
2026-12-23T15:53:22.3193377Z           + write_through     = false
2026-12-23T15:53:22.3193496Z         }
2026-12-23T15:53:22.3193541Z 
2026-12-23T15:53:22.3193728Z       + network_interface {
2026-12-23T15:53:22.3193870Z           + adapter_type          = "vmxnet3"
2026-12-23T15:53:22.3194006Z           + bandwidth_limit       = -1
2026-12-23T15:53:22.3194142Z           + bandwidth_reservation = 0
2026-12-23T15:53:22.3194407Z           + bandwidth_share_count = (known after apply)
2026-12-23T15:53:22.3194561Z           + bandwidth_share_level = "normal"
2026-12-23T15:53:22.3194719Z           + device_address        = (known after apply)
2026-12-23T15:53:22.3194870Z           + key                   = (known after apply)
2026-12-23T15:53:22.3195011Z           + mac_address           = (known after apply)
2026-12-23T15:53:22.3195258Z           + network_id            = "dvportgroup-68733"
2026-12-23T15:53:22.3195381Z         }
2026-12-23T15:53:22.3195503Z       + network_interface {
2026-12-23T15:53:22.3195635Z           + adapter_type          = "vmxnet3"
2026-12-23T15:53:22.3195774Z           + bandwidth_limit       = -1
2026-12-23T15:53:22.3195910Z           + bandwidth_reservation = 0
2026-12-23T15:53:22.3196074Z           + bandwidth_share_count = (known after apply)
2026-12-23T15:53:22.3196292Z           + bandwidth_share_level = "normal"
2026-12-23T15:53:22.3196449Z           + device_address        = (known after apply)
2026-12-23T15:53:22.3196599Z           + key                   = (known after apply)
2026-12-23T15:53:22.3196864Z           + mac_address           = (known after apply)
2026-12-23T15:53:22.3197092Z           + network_id            = "dvportgroup-72342"
2026-12-23T15:53:22.3197213Z         }
2026-12-23T15:53:22.3197329Z     }
2026-12-23T15:53:22.3197373Z 
2026-12-23T15:53:22.3197504Z Plan: 1 to add, 0 to change, 0 to destroy.
2026-12-23T15:53:22.3197583Z 
2026-12-23T15:53:22.3197709Z Changes to Outputs:
2026-12-23T15:53:22.3197840Z   + log_consulta_tag = <<-EOT
2026-12-23T15:53:22.3197980Z         Response: <Response [201]>
2026-12-23T15:53:22.3198212Z         Autenticação realizada com sucesso v-center
2026-12-23T15:53:22.3198364Z         Response: <Response [200]>
2026-12-23T15:53:22.3198600Z          Headers:  {'vmware-api-session-id': '741497c159dc5098ce0250ea4410970f'}
2026-12-23T15:53:22.3198763Z         Url Vcenter: 10.122.144.195
2026-12-23T15:53:22.3198983Z         Total de Categorias encontradas: 496
2026-12-23T15:53:22.3199200Z         Total de itens verificados: 496
2026-12-23T15:53:22.3199483Z         Sistema não encontrada na categoria ADDR
2026-12-23T15:53:22.3199641Z     EOT
2026-12-23T15:53:52.8637879Z vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"]: Creating...
2026-12-23T15:53:53.3205484Z 
2026-12-23T15:53:53.3208138Z Error: error cloning virtual machine: The name 'CADDEAPLLX1893' already exists.
2026-12-23T15:53:53.3208689Z 
2026-12-23T15:53:53.3208991Z   with vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"],
2026-12-23T15:53:53.3209190Z   on main.tf line 88, in resource "vsphere_virtual_machine" "vm":
2026-12-23T15:53:53.3210428Z   88: resource "vsphere_virtual_machine" "vm" {
2026-12-23T15:53:53.3210529Z 
2026-12-23T15:53:53.4605906Z ##[error]Bash exited with code '1'.
2026-12-23T15:53:53.4607398Z ##[error]Bash wrote one or more lines to the standard error stream.
2026-12-23T15:53:53.4608174Z ##[error]
Error: error cloning virtual machine: The name 'CADDEAPLLX1893' already exists.

  with vsphere_virtual_machine.vm["caddeapllx1893.agil.nprd.caixa.gov.br"],
  on main.tf line 88, in resource "vsphere_virtual_machine" "vm":
  88: resource "vsphere_virtual_machine" "vm" {


2026-12-23T15:53:53.4615981Z ##[section]Finishing: Terraform apply



eu rodei ela com destroyner na vm

eu 
