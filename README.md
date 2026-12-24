2026-12-24T18:18:46.6350942Z ##[section]Starting: Terraform destroy
2026-12-24T18:18:46.6355201Z ==============================================================================
2026-12-24T18:18:46.6355290Z Task         : Bash
2026-12-24T18:18:46.6355355Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-24T18:18:46.6355429Z Version      : 3.227.0
2026-12-24T18:18:46.6355495Z Author       : Microsoft Corporation
2026-12-24T18:18:46.6355556Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-24T18:18:46.6355652Z ==============================================================================
2026-12-24T18:18:46.7729118Z Generating script.
2026-12-24T18:18:46.7730304Z ========================== Starting Command Output ===========================
2026-12-24T18:18:46.7731780Z [command]/bin/bash /opt/ads-agent/_work/_temp/73443716-cc49-4e85-a82c-53b30679e34d.sh
2026-12-24T18:18:46.7784699Z /opt/ads-agent/_work/_temp/73443716-cc49-4e85-a82c-53b30679e34d.sh: line 12: vm_***s_recreate: comando não encontrado
2026-12-24T18:18:49.1981566Z [0m[1mdata.vsphere_datacenter.dc: Reading...[0m[0m
2026-12-24T18:18:49.1982325Z [0m[1mdata.vsphere_folder.folder: Reading...[0m[0m
2026-12-24T18:18:49.1982666Z [0m[1mdata.vsphere_tag_category.addr: Reading...[0m[0m
2026-12-24T18:18:49.2039291Z [0m[1mdata.vsphere_folder.folder: Read complete after 0s [id=group-v22][0m
2026-12-24T18:18:49.6213709Z [0m[1mdata.vsphere_tag_category.addr: Read complete after 1s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL][0m
2026-12-24T18:18:49.6237147Z [0m[1mdata.external.consulta_tag: Reading...[0m[0m
2026-12-24T18:18:49.6757700Z [0m[1mdata.vsphere_datacenter.dc: Read complete after 1s [id=datacenter-21][0m
2026-12-24T18:18:49.9258191Z [0m[1mdata.vsphere_network.network_bck_1: Reading...[0m[0m
2026-12-24T18:18:49.9264474Z [0m[1mdata.vsphere_compute_cluster.cluster: Reading...[0m[0m
2026-12-24T18:18:49.9304925Z [0m[1mdata.vsphere_network.network: Reading...[0m[0m
2026-12-24T18:18:49.9311759Z [0m[1mdata.vsphere_resource_pool.pool: Reading...[0m[0m
2026-12-24T18:18:49.9312832Z [0m[1mdata.vsphere_datastore.datastore: Reading...[0m[0m
2026-12-24T18:18:49.9339361Z [0m[1mdata.vsphere_network.network_bck: Reading...[0m[0m
2026-12-24T18:18:49.9340023Z [0m[1mdata.vsphere_virtual_machine.template: Reading...[0m[0m
2026-12-24T18:18:49.9454728Z [0m[1mdata.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714][0m
2026-12-24T18:18:49.9552518Z [0m[1mdata.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077][0m
2026-12-24T18:18:49.9553327Z [0m[1mdata.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733][0m
2026-12-24T18:18:49.9566842Z [0m[1mdata.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342][0m
2026-12-24T18:18:49.9777663Z [0m[1mdata.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514][0m
2026-12-24T18:18:49.9796267Z [0m[1mdata.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894][0m
2026-12-24T18:18:51.2596611Z [0m[1mdata.vsphere_virtual_machine.template: Read complete after 1s [id=4202f270-438c-5d44-fda3-2b645283b5a7][0m
2026-12-24T18:18:59.6250767Z [0m[1mdata.external.consulta_tag: Still reading... [10s elapsed][0m[0m
2026-12-24T18:19:09.6254439Z [0m[1mdata.external.consulta_tag: Still reading... [20s elapsed][0m[0m
2026-12-24T18:19:19.6257896Z [0m[1mdata.external.consulta_tag: Still reading... [30s elapsed][0m[0m
2026-12-24T18:19:24.9608118Z [0m[1mdata.external.consulta_tag: Read complete after 35s [id=-][0m
2026-12-24T18:19:24.9726529Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m
2026-12-24T18:19:55.6197670Z 
2026-12-24T18:19:55.6202165Z Terraform used the selected providers to generate the following execution
2026-12-24T18:19:55.6202415Z plan. Resource actions are indicated with the following symbols:
2026-12-24T18:19:55.6205052Z   [31m-[0m destroy
2026-12-24T18:19:55.6205249Z [0m
2026-12-24T18:19:55.6205397Z Terraform will perform the following actions:
2026-12-24T18:19:55.6205466Z 
2026-12-24T18:19:55.6336149Z [1m  # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"][0m will be [1m[31mdestroyed[0m[0m
2026-12-24T18:19:55.6336491Z [0m  [31m-[0m[0m resource "vsphere_virtual_machine" "vm" {
2026-12-24T18:19:55.6336939Z       [31m-[0m [0m[1m[0mannotation[0m[0m                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6337490Z       [31m-[0m [0m[1m[0mboot_delay[0m[0m                              = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6337792Z       [31m-[0m [0m[1m[0mboot_retry_delay[0m[0m                        = 10000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6338134Z       [31m-[0m [0m[1m[0mboot_retry_enabled[0m[0m                      = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6338581Z       [31m-[0m [0m[1m[0mchange_version[0m[0m                          = "2026-12-12T21:09:37.925363Z" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6338983Z       [31m-[0m [0m[1m[0mcpu_hot_add_enabled[0m[0m                     = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6339326Z       [31m-[0m [0m[1m[0mcpu_hot_remove_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6339681Z       [31m-[0m [0m[1m[0mcpu_limit[0m[0m                               = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6340097Z       [31m-[0m [0m[1m[0mcpu_performance_counters_enabled[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6340446Z       [31m-[0m [0m[1m[0mcpu_reservation[0m[0m                         = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6341335Z       [31m-[0m [0m[1m[0mcpu_share_count[0m[0m                         = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6341679Z       [31m-[0m [0m[1m[0mcpu_share_level[0m[0m                         = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6342453Z       [31m-[0m [0m[1m[0mcustom_attributes[0m[0m                       = {
2026-12-24T18:19:55.6343030Z           [31m-[0m [0m"203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T18:19:55.6343398Z         } [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6343660Z       [31m-[0m [0m[1m[0mdatastore_id[0m[0m                            = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6343960Z       [31m-[0m [0m[1m[0mdefault_ip_address[0m[0m                      = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6344264Z       [31m-[0m [0m[1m[0mefi_secure_boot_enabled[0m[0m                 = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6344541Z       [31m-[0m [0m[1m[0menable_disk_uuid[0m[0m                        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6344811Z       [31m-[0m [0m[1m[0menable_logging[0m[0m                          = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6345069Z       [31m-[0m [0m[1m[0mextra_config[0m[0m                            = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6345748Z       [31m-[0m [0m[1m[0mextra_config_reboot_required[0m[0m            = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6346369Z       [31m-[0m [0m[1m[0mfirmware[0m[0m                                = "bios" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6346626Z       [31m-[0m [0m[1m[0mforce_power_off[0m[0m                         = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6347023Z       [31m-[0m [0m[1m[0mguest_id[0m[0m                                = "rhel9_64Guest" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6347268Z       [31m-[0m [0m[1m[0mguest_ip_addresses[0m[0m                      = [
2026-12-24T18:19:55.6347469Z           [31m-[0m [0m"10.116.198.234",
2026-12-24T18:19:55.6347685Z           [31m-[0m [0m"fe80::250:56ff:fe82:2b41",
2026-12-24T18:19:55.6347898Z         ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6348150Z       [31m-[0m [0m[1m[0mhardware_version[0m[0m                        = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6348429Z       [31m-[0m [0m[1m[0mhost_system_id[0m[0m                          = "host-781570" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6353902Z       [31m-[0m [0m[1m[0mid[0m[0m                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6354288Z       [31m-[0m [0m[1m[0mide_controller_count[0m[0m                    = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6354581Z       [31m-[0m [0m[1m[0mlatency_sensitivity[0m[0m                     = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6354856Z       [31m-[0m [0m[1m[0mmemory[0m[0m                                  = 4096 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6355133Z       [31m-[0m [0m[1m[0mmemory_hot_add_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6355414Z       [31m-[0m [0m[1m[0mmemory_limit[0m[0m                            = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6355939Z       [31m-[0m [0m[1m[0mmemory_reservation[0m[0m                      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6356243Z       [31m-[0m [0m[1m[0mmemory_reservation_locked_to_max[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6356646Z       [31m-[0m [0m[1m[0mmemory_share_count[0m[0m                      = 40960 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6357015Z       [31m-[0m [0m[1m[0mmemory_share_level[0m[0m                      = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6357355Z       [31m-[0m [0m[1m[0mmigrate_wait_timeout[0m[0m                    = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6357771Z       [31m-[0m [0m[1m[0mmoid[0m[0m                                    = "vm-1064719" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6358130Z       [31m-[0m [0m[1m[0mname[0m[0m                                    = "CADDEAPLLX1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6358489Z       [31m-[0m [0m[1m[0mnested_hv_enabled[0m[0m                       = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6358873Z       [31m-[0m [0m[1m[0mnum_cores_per_socket[0m[0m                    = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6359150Z       [31m-[0m [0m[1m[0mnum_cpus[0m[0m                                = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6359414Z       [31m-[0m [0m[1m[0mnvme_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6359961Z       [31m-[0m [0m[1m[0mpci_device_id[0m[0m                           = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6360244Z       [31m-[0m [0m[1m[0mpower_state[0m[0m                             = "on" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6360525Z       [31m-[0m [0m[1m[0mpoweron_timeout[0m[0m                         = 300 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6361017Z       [31m-[0m [0m[1m[0mreboot_required[0m[0m                         = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6361658Z       [31m-[0m [0m[1m[0mresource_pool_id[0m[0m                        = "resgroup-1062077" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6362271Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_power_on[0m[0m        = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6362576Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_resume[0m[0m          = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6362876Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_reboot[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6363167Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_shutdown[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6363454Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_standby[0m[0m  = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6363727Z       [31m-[0m [0m[1m[0msata_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6363998Z       [31m-[0m [0m[1m[0mscsi_bus_sharing[0m[0m                        = "noSharing" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6364284Z       [31m-[0m [0m[1m[0mscsi_controller_count[0m[0m                   = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6364549Z       [31m-[0m [0m[1m[0mscsi_type[0m[0m                               = "pvscsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6365569Z       [31m-[0m [0m[1m[0mshutdown_wait_timeout[0m[0m                   = 3 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6365853Z       [31m-[0m [0m[1m[0mswap_placement_policy[0m[0m                   = "inherit" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6366228Z       [31m-[0m [0m[1m[0msync_time_with_host[0m[0m                     = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6367039Z       [31m-[0m [0m[1m[0msync_time_with_host_periodically[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6367388Z       [31m-[0m [0m[1m[0mtags[0m[0m                                    = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6367665Z       [31m-[0m [0m[1m[0mtools_upgrade_policy[0m[0m                    = "manual" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6367971Z       [31m-[0m [0m[1m[0muuid[0m[0m                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6368248Z       [31m-[0m [0m[1m[0mvapp_transport[0m[0m                          = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6368519Z       [31m-[0m [0m[1m[0mvbs_enabled[0m[0m                             = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6368810Z       [31m-[0m [0m[1m[0mvmware_tools_status[0m[0m                     = "guestToolsRunning" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6369115Z       [31m-[0m [0m[1m[0mvmx_path[0m[0m                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6369391Z       [31m-[0m [0m[1m[0mvvtd_enabled[0m[0m                            = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6369684Z       [31m-[0m [0m[1m[0mwait_for_guest_ip_timeout[0m[0m               = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6369951Z       [31m-[0m [0m[1m[0mwait_for_guest_net_routable[0m[0m             = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6370234Z       [31m-[0m [0m[1m[0mwait_for_guest_net_timeout[0m[0m              = 5 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6370313Z 
2026-12-24T18:19:55.6370470Z       [31m-[0m [0mclone {
2026-12-24T18:19:55.6370832Z           [31m-[0m [0m[1m[0mlinked_clone[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6371093Z           [31m-[0m [0m[1m[0movf_network_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6371341Z           [31m-[0m [0m[1m[0movf_storage_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6371720Z           [31m-[0m [0m[1m[0mtemplate_uuid[0m[0m   = "4223ae75-dbab-b31f-1d14-5759676bc695" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6372124Z           [31m-[0m [0m[1m[0mtimeout[0m[0m         = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6372242Z 
2026-12-24T18:19:55.6372414Z           [31m-[0m [0mcustomize {
2026-12-24T18:19:55.6372768Z               [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [
2026-12-24T18:19:55.6373005Z                   [31m-[0m [0m"10.116.193.77",
2026-12-24T18:19:55.6373199Z                   [31m-[0m [0m"10.116.193.78",
2026-12-24T18:19:55.6373387Z                 ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6373625Z               [31m-[0m [0m[1m[0mdns_suffix_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6373889Z               [31m-[0m [0m[1m[0mipv4_gateway[0m[0m    = "10.116.192.1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6374143Z               [31m-[0m [0m[1m[0mtimeout[0m[0m         = 10 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6374213Z 
2026-12-24T18:19:55.6374387Z               [31m-[0m [0mlinux_options {
2026-12-24T18:19:55.6374650Z                   [31m-[0m [0m[1m[0mdomain[0m[0m       = "agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6374927Z                   [31m-[0m [0m[1m[0mhost_name[0m[0m    = "caddeapllx1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6375184Z                   [31m-[0m [0m[1m[0mhw_clock_utc[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6375334Z                 }
2026-12-24T18:19:55.6375392Z 
2026-12-24T18:19:55.6375566Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:19:55.6375813Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6376081Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6376345Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6376607Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6376750Z                 }
2026-12-24T18:19:55.6377001Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:19:55.6377507Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6377889Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "192.168.240.148" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6378167Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6378415Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6378562Z                 }
2026-12-24T18:19:55.6378802Z             }
2026-12-24T18:19:55.6378923Z         }
2026-12-24T18:19:55.6378978Z 
2026-12-24T18:19:55.6379134Z       [31m-[0m [0mdisk {
2026-12-24T18:19:55.6379369Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6379630Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6379901Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6380193Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6380597Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6380871Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6381203Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6381455Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6381706Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6382082Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6382546Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6382909Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6383268Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6383627Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6384014Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6384387Z           [31m-[0m [0m[1m[0msize[0m[0m             = 37 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6384782Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6385167Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6385565Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C299-d888-0697-8d29-39d539daa240" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6386017Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6386250Z         }
2026-12-24T18:19:55.6386493Z       [31m-[0m [0mdisk {
2026-12-24T18:19:55.6386807Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6387159Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6387522Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6387914Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:2" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6388302Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6388701Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6389090Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6389439Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6389782Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6390139Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6390491Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6390853Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6391198Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2002 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6391536Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6392166Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6392535Z           [31m-[0m [0m[1m[0msize[0m[0m             = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6392892Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6393357Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6393746Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C292-182f-03ca-bc62-4fc5c72c3331" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6394111Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6394319Z         }
2026-12-24T18:19:55.6394400Z 
2026-12-24T18:19:55.6394636Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:19:55.6394984Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6395352Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6395716Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6396162Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6396545Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6396934Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:7" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6397310Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6397699Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:2b:41" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6398114Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-68733" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6398542Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6398752Z         }
2026-12-24T18:19:55.6398992Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:19:55.6399317Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6399661Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6400010Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6400354Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6400724Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6401102Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:8" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6401461Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4001 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6401862Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:60:14" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6402301Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-72342" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6402689Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.6402899Z         }
2026-12-24T18:19:55.6403057Z     }
2026-12-24T18:19:55.6403120Z 
2026-12-24T18:19:55.6403374Z [0m[1mPlan:[0m 0 to add, 0 to change, 1 to destroy.
2026-12-24T18:19:55.6403611Z [0m[0m
2026-12-24T18:19:55.6403841Z [1mChanges to Outputs:[0m[0m
2026-12-24T18:19:55.6404244Z   [31m-[0m [0m[1m[0mlog_consulta_tag[0m[0m = <<-EOT
2026-12-24T18:19:55.6404465Z         Response: <Response [201]>
2026-12-24T18:19:55.6405708Z         Autenticação realizada com sucesso v-center
2026-12-24T18:19:55.6405941Z         Response: <Response [200]>
2026-12-24T18:19:55.6406412Z          Headers:  {'vmware-api-session-id': 'fdb6b177b8f4bc52e4e373a7750a6b03'}
2026-12-24T18:19:55.6406658Z         Url Vcenter: 10.122.144.195
2026-12-24T18:19:55.6406886Z         Total de Categorias encontradas: 496
2026-12-24T18:19:55.6407130Z         Total de itens verificados: 496
2026-12-24T18:19:55.6407409Z         Sistema não encontrada na categoria ADDR
2026-12-24T18:19:55.6407676Z     EOT [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:19:55.8297674Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Destroying... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m[0m
2026-12-24T18:19:56.0695264Z [31m╷[0m[0m
2026-12-24T18:19:56.0695631Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:19:56.0695852Z [31m│[0m [0m
2026-12-24T18:19:56.0696091Z [31m│[0m [0m[0m  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:19:56.0696470Z [31m│[0m [0m 226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config[4m["default_satellite_user"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:19:56.0696766Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:19:56.0697018Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:19:56.0697217Z [31m│[0m [0m[0m
2026-12-24T18:19:56.0697443Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:19:56.0697627Z [31m╵[0m[0m
2026-12-24T18:19:56.0708865Z [31m╷[0m[0m
2026-12-24T18:19:56.0709310Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:19:56.0709509Z [31m│[0m [0m
2026-12-24T18:19:56.0709741Z [31m│[0m [0m[0m  on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:19:56.0710278Z [31m│[0m [0m 227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config[4m["default_satellite_password"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:19:56.0710588Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:19:56.0710837Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:19:56.0711022Z [31m│[0m [0m[0m
2026-12-24T18:19:56.0711255Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:19:56.0711441Z [31m╵[0m[0m
2026-12-24T18:19:56.2059997Z ##[error]Bash exited with code '1'.
2026-12-24T18:19:56.2063418Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 1 out of 3) after 1000 ms
2026-12-24T18:19:57.3063393Z Generating script.
2026-12-24T18:19:57.3076241Z ========================== Starting Command Output ===========================
2026-12-24T18:19:57.3084833Z [command]/bin/bash /opt/ads-agent/_work/_temp/eda8c46a-c243-44b2-b897-48c887f3898c.sh
2026-12-24T18:19:57.3196077Z /opt/ads-agent/_work/_temp/eda8c46a-c243-44b2-b897-48c887f3898c.sh: line 12: vm_***s_recreate: comando não encontrado
2026-12-24T18:19:59.0208137Z [0m[1mdata.vsphere_tag_category.addr: Reading...[0m[0m
2026-12-24T18:19:59.0208484Z [0m[1mdata.vsphere_datacenter.dc: Reading...[0m[0m
2026-12-24T18:19:59.0208719Z [0m[1mdata.vsphere_folder.folder: Reading...[0m[0m
2026-12-24T18:19:59.0281302Z [0m[1mdata.vsphere_folder.folder: Read complete after 0s [id=group-v22][0m
2026-12-24T18:19:59.4401865Z [0m[1mdata.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21][0m
2026-12-24T18:19:59.4824458Z [0m[1mdata.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL][0m
2026-12-24T18:19:59.4839814Z [0m[1mdata.external.consulta_tag: Reading...[0m[0m
2026-12-24T18:19:59.6678186Z [0m[1mdata.vsphere_network.network_bck_1: Reading...[0m[0m
2026-12-24T18:19:59.6678662Z [0m[1mdata.vsphere_network.network: Reading...[0m[0m
2026-12-24T18:19:59.6687498Z [0m[1mdata.vsphere_compute_cluster.cluster: Reading...[0m[0m
2026-12-24T18:19:59.6710284Z [0m[1mdata.vsphere_virtual_machine.template: Reading...[0m[0m
2026-12-24T18:19:59.6711121Z [0m[1mdata.vsphere_network.network_bck: Reading...[0m[0m
2026-12-24T18:19:59.6711559Z [0m[1mdata.vsphere_resource_pool.pool: Reading...[0m[0m
2026-12-24T18:19:59.6729516Z [0m[1mdata.vsphere_datastore.datastore: Reading...[0m[0m
2026-12-24T18:19:59.6913323Z [0m[1mdata.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714][0m
2026-12-24T18:19:59.6952532Z [0m[1mdata.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733][0m
2026-12-24T18:19:59.6952857Z [0m[1mdata.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342][0m
2026-12-24T18:19:59.6993355Z [0m[1mdata.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077][0m
2026-12-24T18:19:59.7113333Z [0m[1mdata.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514][0m
2026-12-24T18:19:59.7237690Z [0m[1mdata.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894][0m
2026-12-24T18:20:01.2507440Z [0m[1mdata.vsphere_virtual_machine.template: Read complete after 1s [id=4202f270-438c-5d44-fda3-2b645283b5a7][0m
2026-12-24T18:20:05.7137493Z [0m[1mdata.external.consulta_tag: Read complete after 7s [id=-][0m
2026-12-24T18:20:05.7295169Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m
2026-12-24T18:20:06.5490893Z 
2026-12-24T18:20:06.5492058Z Terraform used the selected providers to generate the following execution
2026-12-24T18:20:06.5492332Z plan. Resource actions are indicated with the following symbols:
2026-12-24T18:20:06.5492748Z   [31m-[0m destroy
2026-12-24T18:20:06.5492944Z [0m
2026-12-24T18:20:06.5493099Z Terraform will perform the following actions:
2026-12-24T18:20:06.5493189Z 
2026-12-24T18:20:06.5621191Z [1m  # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"][0m will be [1m[31mdestroyed[0m[0m
2026-12-24T18:20:06.5621597Z [0m  [31m-[0m[0m resource "vsphere_virtual_machine" "vm" {
2026-12-24T18:20:06.5622359Z       [31m-[0m [0m[1m[0mannotation[0m[0m                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5622851Z       [31m-[0m [0m[1m[0mboot_delay[0m[0m                              = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5623238Z       [31m-[0m [0m[1m[0mboot_retry_delay[0m[0m                        = 10000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5623629Z       [31m-[0m [0m[1m[0mboot_retry_enabled[0m[0m                      = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5624084Z       [31m-[0m [0m[1m[0mchange_version[0m[0m                          = "2026-12-12T21:09:37.925363Z" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5624495Z       [31m-[0m [0m[1m[0mcpu_hot_add_enabled[0m[0m                     = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5624943Z       [31m-[0m [0m[1m[0mcpu_hot_remove_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5625305Z       [31m-[0m [0m[1m[0mcpu_limit[0m[0m                               = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5625682Z       [31m-[0m [0m[1m[0mcpu_performance_counters_enabled[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5626045Z       [31m-[0m [0m[1m[0mcpu_reservation[0m[0m                         = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5626388Z       [31m-[0m [0m[1m[0mcpu_share_count[0m[0m                         = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5627323Z       [31m-[0m [0m[1m[0mcpu_share_level[0m[0m                         = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5627575Z       [31m-[0m [0m[1m[0mcustom_attributes[0m[0m                       = {
2026-12-24T18:20:06.5628189Z           [31m-[0m [0m"203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T18:20:06.5628517Z         } [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5628794Z       [31m-[0m [0m[1m[0mdatastore_id[0m[0m                            = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5629136Z       [31m-[0m [0m[1m[0mdefault_ip_address[0m[0m                      = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5629503Z       [31m-[0m [0m[1m[0mefi_secure_boot_enabled[0m[0m                 = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5629871Z       [31m-[0m [0m[1m[0menable_disk_uuid[0m[0m                        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5630140Z       [31m-[0m [0m[1m[0menable_logging[0m[0m                          = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5630407Z       [31m-[0m [0m[1m[0mextra_config[0m[0m                            = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5630677Z       [31m-[0m [0m[1m[0mextra_config_reboot_required[0m[0m            = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5630973Z       [31m-[0m [0m[1m[0mfirmware[0m[0m                                = "bios" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5631308Z       [31m-[0m [0m[1m[0mforce_power_off[0m[0m                         = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5631625Z       [31m-[0m [0m[1m[0mguest_id[0m[0m                                = "rhel9_64Guest" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5631867Z       [31m-[0m [0m[1m[0mguest_ip_addresses[0m[0m                      = [
2026-12-24T18:20:06.5632177Z           [31m-[0m [0m"10.116.198.234",
2026-12-24T18:20:06.5632419Z           [31m-[0m [0m"fe80::250:56ff:fe82:2b41",
2026-12-24T18:20:06.5632630Z         ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5632885Z       [31m-[0m [0m[1m[0mhardware_version[0m[0m                        = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5633167Z       [31m-[0m [0m[1m[0mhost_system_id[0m[0m                          = "host-781570" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5633568Z       [31m-[0m [0m[1m[0mid[0m[0m                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5633858Z       [31m-[0m [0m[1m[0mide_controller_count[0m[0m                    = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5634146Z       [31m-[0m [0m[1m[0mlatency_sensitivity[0m[0m                     = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5634416Z       [31m-[0m [0m[1m[0mmemory[0m[0m                                  = 4096 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5634923Z       [31m-[0m [0m[1m[0mmemory_hot_add_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5635195Z       [31m-[0m [0m[1m[0mmemory_limit[0m[0m                            = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5635459Z       [31m-[0m [0m[1m[0mmemory_reservation[0m[0m                      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5635757Z       [31m-[0m [0m[1m[0mmemory_reservation_locked_to_max[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5636038Z       [31m-[0m [0m[1m[0mmemory_share_count[0m[0m                      = 40960 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5636421Z       [31m-[0m [0m[1m[0mmemory_share_level[0m[0m                      = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5636697Z       [31m-[0m [0m[1m[0mmigrate_wait_timeout[0m[0m                    = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5637049Z       [31m-[0m [0m[1m[0mmoid[0m[0m                                    = "vm-1064719" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5637339Z       [31m-[0m [0m[1m[0mname[0m[0m                                    = "CADDEAPLLX1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5637613Z       [31m-[0m [0m[1m[0mnested_hv_enabled[0m[0m                       = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5637891Z       [31m-[0m [0m[1m[0mnum_cores_per_socket[0m[0m                    = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5638159Z       [31m-[0m [0m[1m[0mnum_cpus[0m[0m                                = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5638420Z       [31m-[0m [0m[1m[0mnvme_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5638686Z       [31m-[0m [0m[1m[0mpci_device_id[0m[0m                           = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5638966Z       [31m-[0m [0m[1m[0mpower_state[0m[0m                             = "on" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5639240Z       [31m-[0m [0m[1m[0mpoweron_timeout[0m[0m                         = 300 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5639511Z       [31m-[0m [0m[1m[0mreboot_required[0m[0m                         = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5639794Z       [31m-[0m [0m[1m[0mresource_pool_id[0m[0m                        = "resgroup-1062077" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5640082Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_power_on[0m[0m        = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5640380Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_resume[0m[0m          = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5640667Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_reboot[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5640961Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_shutdown[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5641248Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_standby[0m[0m  = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5641528Z       [31m-[0m [0m[1m[0msata_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5641829Z       [31m-[0m [0m[1m[0mscsi_bus_sharing[0m[0m                        = "noSharing" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5642284Z       [31m-[0m [0m[1m[0mscsi_controller_count[0m[0m                   = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5642716Z       [31m-[0m [0m[1m[0mscsi_type[0m[0m                               = "pvscsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5642992Z       [31m-[0m [0m[1m[0mshutdown_wait_timeout[0m[0m                   = 3 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5643268Z       [31m-[0m [0m[1m[0mswap_placement_policy[0m[0m                   = "inherit" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5643544Z       [31m-[0m [0m[1m[0msync_time_with_host[0m[0m                     = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5643820Z       [31m-[0m [0m[1m[0msync_time_with_host_periodically[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5644089Z       [31m-[0m [0m[1m[0mtags[0m[0m                                    = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5644467Z       [31m-[0m [0m[1m[0mtools_upgrade_policy[0m[0m                    = "manual" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5644779Z       [31m-[0m [0m[1m[0muuid[0m[0m                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5645262Z       [31m-[0m [0m[1m[0mvapp_transport[0m[0m                          = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5645532Z       [31m-[0m [0m[1m[0mvbs_enabled[0m[0m                             = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5645826Z       [31m-[0m [0m[1m[0mvmware_tools_status[0m[0m                     = "guestToolsRunning" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5646151Z       [31m-[0m [0m[1m[0mvmx_path[0m[0m                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5646430Z       [31m-[0m [0m[1m[0mvvtd_enabled[0m[0m                            = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5646709Z       [31m-[0m [0m[1m[0mwait_for_guest_ip_timeout[0m[0m               = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5646993Z       [31m-[0m [0m[1m[0mwait_for_guest_net_routable[0m[0m             = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5647273Z       [31m-[0m [0m[1m[0mwait_for_guest_net_timeout[0m[0m              = 5 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5647371Z 
2026-12-24T18:20:06.5647533Z       [31m-[0m [0mclone {
2026-12-24T18:20:06.5647770Z           [31m-[0m [0m[1m[0mlinked_clone[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5648025Z           [31m-[0m [0m[1m[0movf_network_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5648295Z           [31m-[0m [0m[1m[0movf_storage_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5648588Z           [31m-[0m [0m[1m[0mtemplate_uuid[0m[0m   = "4223ae75-dbab-b31f-1d14-5759676bc695" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5648853Z           [31m-[0m [0m[1m[0mtimeout[0m[0m         = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5648928Z 
2026-12-24T18:20:06.5649094Z           [31m-[0m [0mcustomize {
2026-12-24T18:20:06.5649413Z               [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [
2026-12-24T18:20:06.5649619Z                   [31m-[0m [0m"10.116.193.77",
2026-12-24T18:20:06.5649814Z                   [31m-[0m [0m"10.116.193.78",
2026-12-24T18:20:06.5650006Z                 ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5650245Z               [31m-[0m [0m[1m[0mdns_suffix_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5650512Z               [31m-[0m [0m[1m[0mipv4_gateway[0m[0m    = "10.116.192.1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5650784Z               [31m-[0m [0m[1m[0mtimeout[0m[0m         = 10 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5650857Z 
2026-12-24T18:20:06.5651029Z               [31m-[0m [0mlinux_options {
2026-12-24T18:20:06.5651285Z                   [31m-[0m [0m[1m[0mdomain[0m[0m       = "agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5651586Z                   [31m-[0m [0m[1m[0mhost_name[0m[0m    = "caddeapllx1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5651854Z                   [31m-[0m [0m[1m[0mhw_clock_utc[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5652087Z                 }
2026-12-24T18:20:06.5652135Z 
2026-12-24T18:20:06.5652317Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:20:06.5652592Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5652864Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5653277Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5653541Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5653706Z                 }
2026-12-24T18:20:06.5653964Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:20:06.5654226Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5654500Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "192.168.240.148" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5654764Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5655145Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5655293Z                 }
2026-12-24T18:20:06.5655412Z             }
2026-12-24T18:20:06.5655537Z         }
2026-12-24T18:20:06.5655583Z 
2026-12-24T18:20:06.5655807Z       [31m-[0m [0mdisk {
2026-12-24T18:20:06.5656065Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5656327Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5656608Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5656901Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5657183Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5657452Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5657787Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5658042Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5658289Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5658545Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5658808Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5659074Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5659319Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5660156Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5660463Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5660732Z           [31m-[0m [0m[1m[0msize[0m[0m             = 37 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5660979Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5661250Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5661534Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C299-d888-0697-8d29-39d539daa240" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5661805Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5662031Z         }
2026-12-24T18:20:06.5662199Z       [31m-[0m [0mdisk {
2026-12-24T18:20:06.5662436Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5662794Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5663189Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5663485Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:2" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5663835Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5664111Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5664369Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5664633Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5664928Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5665212Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5665472Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5665729Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5665994Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2002 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5666243Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5666529Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5666792Z           [31m-[0m [0m[1m[0msize[0m[0m             = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5667096Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5667445Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5667757Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C292-182f-03ca-bc62-4fc5c72c3331" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5668036Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5668183Z         }
2026-12-24T18:20:06.5668230Z 
2026-12-24T18:20:06.5668410Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:20:06.5668657Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5668919Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5669174Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5669431Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5669707Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5670001Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:7" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5670273Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5670560Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:2b:41" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5670863Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-68733" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5671141Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5671295Z         }
2026-12-24T18:20:06.5671491Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:20:06.5671844Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5672183Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5672440Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5672779Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5673038Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5673334Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:8" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5673598Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4001 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5673881Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:60:14" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5674168Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-72342" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5674429Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:06.5674588Z         }
2026-12-24T18:20:06.5674700Z     }
2026-12-24T18:20:06.5674746Z 
2026-12-24T18:20:06.5674941Z [0m[1mPlan:[0m 0 to add, 0 to change, 1 to destroy.
2026-12-24T18:20:06.5675206Z [0m[0m
2026-12-24T18:20:06.5675381Z [1mChanges to Outputs:[0m[0m
2026-12-24T18:20:06.5675600Z   [31m-[0m [0m[1m[0mlog_consulta_tag[0m[0m = <<-EOT
2026-12-24T18:20:06.5675760Z         Response: <Response [201]>
2026-12-24T18:20:06.5675984Z         Autenticação realizada com sucesso v-center
2026-12-24T18:20:06.5676150Z         Response: <Response [200]>
2026-12-24T18:20:06.5676385Z          Headers:  {'vmware-api-session-id': 'a0dde9eb42ca643019f22618312a7c6b'}
2026-12-24T18:20:06.5676570Z         Url Vcenter: 10.122.144.195
2026-12-24T18:20:06.5676723Z         Total de Categorias encontradas: 496
2026-12-24T18:20:06.5676877Z         Total de itens verificados: 496
2026-12-24T18:20:06.5677162Z         Sistema não encontrada na categoria ADDR
2026-12-24T18:20:06.5677363Z     EOT [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:20:36.7646276Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Destroying... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m[0m
2026-12-24T18:20:37.0192781Z [31m╷[0m[0m
2026-12-24T18:20:37.0194673Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:20:37.0195645Z [31m│[0m [0m
2026-12-24T18:20:37.0198322Z [31m│[0m [0m[0m  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:20:37.0199537Z [31m│[0m [0m 226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config[4m["default_satellite_user"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:20:37.0199906Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:20:37.0203362Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:20:37.0203563Z [31m│[0m [0m[0m
2026-12-24T18:20:37.0203812Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:20:37.0204021Z [31m╵[0m[0m
2026-12-24T18:20:37.0219392Z [31m╷[0m[0m
2026-12-24T18:20:37.0219707Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:20:37.0219888Z [31m│[0m [0m
2026-12-24T18:20:37.0220127Z [31m│[0m [0m[0m  on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:20:37.0220575Z [31m│[0m [0m 227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config[4m["default_satellite_password"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:20:37.0220861Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:20:37.0221502Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:20:37.0221705Z [31m│[0m [0m[0m
2026-12-24T18:20:37.0222010Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:20:37.0222210Z [31m╵[0m[0m
2026-12-24T18:20:37.1676497Z ##[error]Bash exited with code '1'.
2026-12-24T18:20:37.1696136Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 2 out of 3) after 4000 ms
2026-12-24T18:20:41.2777059Z Generating script.
2026-12-24T18:20:41.2793528Z ========================== Starting Command Output ===========================
2026-12-24T18:20:41.2804112Z [command]/bin/bash /opt/ads-agent/_work/_temp/9a4a97b0-704f-43eb-9cf3-3430c236d2d2.sh
2026-12-24T18:20:41.2932275Z /opt/ads-agent/_work/_temp/9a4a97b0-704f-43eb-9cf3-3430c236d2d2.sh: line 12: vm_***s_recreate: comando não encontrado
2026-12-24T18:22:43.0145324Z [0m[1mdata.vsphere_tag_category.addr: Reading...[0m[0m
2026-12-24T18:22:43.0150121Z [0m[1mdata.vsphere_datacenter.dc: Reading...[0m[0m
2026-12-24T18:22:43.0150450Z [0m[1mdata.vsphere_folder.folder: Reading...[0m[0m
2026-12-24T18:22:43.0210726Z [0m[1mdata.vsphere_folder.folder: Read complete after 0s [id=group-v22][0m
2026-12-24T18:22:43.3976066Z [0m[1mdata.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL][0m
2026-12-24T18:22:43.3994005Z [0m[1mdata.external.consulta_tag: Reading...[0m[0m
2026-12-24T18:22:43.4075164Z [0m[1mdata.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21][0m
2026-12-24T18:22:43.6657596Z [0m[1mdata.vsphere_compute_cluster.cluster: Reading...[0m[0m
2026-12-24T18:22:43.6658101Z [0m[1mdata.vsphere_datastore.datastore: Reading...[0m[0m
2026-12-24T18:22:43.6677208Z [0m[1mdata.vsphere_virtual_machine.template: Reading...[0m[0m
2026-12-24T18:22:43.6683947Z [0m[1mdata.vsphere_network.network_bck_1: Reading...[0m[0m
2026-12-24T18:22:43.6684222Z [0m[1mdata.vsphere_network.network: Reading...[0m[0m
2026-12-24T18:22:43.6685180Z [0m[1mdata.vsphere_resource_pool.pool: Reading...[0m[0m
2026-12-24T18:22:43.6697578Z [0m[1mdata.vsphere_network.network_bck: Reading...[0m[0m
2026-12-24T18:22:43.6901235Z [0m[1mdata.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342][0m
2026-12-24T18:22:43.6904563Z [0m[1mdata.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077][0m
2026-12-24T18:22:43.6922070Z [0m[1mdata.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714][0m
2026-12-24T18:22:43.6922405Z [0m[1mdata.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733][0m
2026-12-24T18:22:43.7099721Z [0m[1mdata.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514][0m
2026-12-24T18:22:43.7134946Z [0m[1mdata.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894][0m
2026-12-24T18:22:44.9984125Z [0m[1mdata.vsphere_virtual_machine.template: Read complete after 1s [id=4202f270-438c-5d44-fda3-2b645283b5a7][0m
2026-12-24T18:22:48.7386195Z [0m[1mdata.external.consulta_tag: Read complete after 6s [id=-][0m
2026-12-24T18:22:48.7506462Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m
2026-12-24T18:22:49.3316116Z 
2026-12-24T18:22:49.3316657Z Terraform used the selected providers to generate the following execution
2026-12-24T18:22:49.3316861Z plan. Resource actions are indicated with the following symbols:
2026-12-24T18:22:49.3317213Z   [31m-[0m destroy
2026-12-24T18:22:49.3319325Z [0m
2026-12-24T18:22:49.3320022Z Terraform will perform the following actions:
2026-12-24T18:22:49.3320143Z 
2026-12-24T18:22:49.3437053Z [1m  # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"][0m will be [1m[31mdestroyed[0m[0m
2026-12-24T18:22:49.3437349Z [0m  [31m-[0m[0m resource "vsphere_virtual_machine" "vm" {
2026-12-24T18:22:49.3437795Z       [31m-[0m [0m[1m[0mannotation[0m[0m                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3438653Z       [31m-[0m [0m[1m[0mboot_delay[0m[0m                              = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3439037Z       [31m-[0m [0m[1m[0mboot_retry_delay[0m[0m                        = 10000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3439304Z       [31m-[0m [0m[1m[0mboot_retry_enabled[0m[0m                      = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3439639Z       [31m-[0m [0m[1m[0mchange_version[0m[0m                          = "2026-12-12T21:09:37.925363Z" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3439959Z       [31m-[0m [0m[1m[0mcpu_hot_add_enabled[0m[0m                     = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3440241Z       [31m-[0m [0m[1m[0mcpu_hot_remove_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3440512Z       [31m-[0m [0m[1m[0mcpu_limit[0m[0m                               = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3440781Z       [31m-[0m [0m[1m[0mcpu_performance_counters_enabled[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3441054Z       [31m-[0m [0m[1m[0mcpu_reservation[0m[0m                         = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3441412Z       [31m-[0m [0m[1m[0mcpu_share_count[0m[0m                         = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3441692Z       [31m-[0m [0m[1m[0mcpu_share_level[0m[0m                         = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3444570Z       [31m-[0m [0m[1m[0mcustom_attributes[0m[0m                       = {
2026-12-24T18:22:49.3445122Z           [31m-[0m [0m"203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T18:22:49.3447110Z         } [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3447407Z       [31m-[0m [0m[1m[0mdatastore_id[0m[0m                            = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3447712Z       [31m-[0m [0m[1m[0mdefault_ip_address[0m[0m                      = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3447997Z       [31m-[0m [0m[1m[0mefi_secure_boot_enabled[0m[0m                 = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3448289Z       [31m-[0m [0m[1m[0menable_disk_uuid[0m[0m                        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3448570Z       [31m-[0m [0m[1m[0menable_logging[0m[0m                          = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3448844Z       [31m-[0m [0m[1m[0mextra_config[0m[0m                            = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3449117Z       [31m-[0m [0m[1m[0mextra_config_reboot_required[0m[0m            = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3449392Z       [31m-[0m [0m[1m[0mfirmware[0m[0m                                = "bios" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3449654Z       [31m-[0m [0m[1m[0mforce_power_off[0m[0m                         = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3449927Z       [31m-[0m [0m[1m[0mguest_id[0m[0m                                = "rhel9_64Guest" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3450184Z       [31m-[0m [0m[1m[0mguest_ip_addresses[0m[0m                      = [
2026-12-24T18:22:49.3450388Z           [31m-[0m [0m"10.116.198.234",
2026-12-24T18:22:49.3450600Z           [31m-[0m [0m"fe80::250:56ff:fe82:2b41",
2026-12-24T18:22:49.3451072Z         ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3451329Z       [31m-[0m [0m[1m[0mhardware_version[0m[0m                        = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3451615Z       [31m-[0m [0m[1m[0mhost_system_id[0m[0m                          = "host-781570" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3452163Z       [31m-[0m [0m[1m[0mid[0m[0m                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3452451Z       [31m-[0m [0m[1m[0mide_controller_count[0m[0m                    = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3452726Z       [31m-[0m [0m[1m[0mlatency_sensitivity[0m[0m                     = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3452999Z       [31m-[0m [0m[1m[0mmemory[0m[0m                                  = 4096 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3453267Z       [31m-[0m [0m[1m[0mmemory_hot_add_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3453545Z       [31m-[0m [0m[1m[0mmemory_limit[0m[0m                            = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3453800Z       [31m-[0m [0m[1m[0mmemory_reservation[0m[0m                      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3454077Z       [31m-[0m [0m[1m[0mmemory_reservation_locked_to_max[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3454351Z       [31m-[0m [0m[1m[0mmemory_share_count[0m[0m                      = 40960 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3454624Z       [31m-[0m [0m[1m[0mmemory_share_level[0m[0m                      = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3454900Z       [31m-[0m [0m[1m[0mmigrate_wait_timeout[0m[0m                    = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3455173Z       [31m-[0m [0m[1m[0mmoid[0m[0m                                    = "vm-1064719" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3455440Z       [31m-[0m [0m[1m[0mname[0m[0m                                    = "CADDEAPLLX1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3455769Z       [31m-[0m [0m[1m[0mnested_hv_enabled[0m[0m                       = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3456048Z       [31m-[0m [0m[1m[0mnum_cores_per_socket[0m[0m                    = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3456313Z       [31m-[0m [0m[1m[0mnum_cpus[0m[0m                                = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3456570Z       [31m-[0m [0m[1m[0mnvme_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3456826Z       [31m-[0m [0m[1m[0mpci_device_id[0m[0m                           = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3457083Z       [31m-[0m [0m[1m[0mpower_state[0m[0m                             = "on" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3457407Z       [31m-[0m [0m[1m[0mpoweron_timeout[0m[0m                         = 300 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3457677Z       [31m-[0m [0m[1m[0mreboot_required[0m[0m                         = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3457966Z       [31m-[0m [0m[1m[0mresource_pool_id[0m[0m                        = "resgroup-1062077" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3458246Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_power_on[0m[0m        = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3458531Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_resume[0m[0m          = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3458813Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_reboot[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3459200Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_shutdown[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3459488Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_standby[0m[0m  = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3459822Z       [31m-[0m [0m[1m[0msata_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3460096Z       [31m-[0m [0m[1m[0mscsi_bus_sharing[0m[0m                        = "noSharing" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3460363Z       [31m-[0m [0m[1m[0mscsi_controller_count[0m[0m                   = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3460633Z       [31m-[0m [0m[1m[0mscsi_type[0m[0m                               = "pvscsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3460910Z       [31m-[0m [0m[1m[0mshutdown_wait_timeout[0m[0m                   = 3 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3461186Z       [31m-[0m [0m[1m[0mswap_placement_policy[0m[0m                   = "inherit" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3461457Z       [31m-[0m [0m[1m[0msync_time_with_host[0m[0m                     = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3461734Z       [31m-[0m [0m[1m[0msync_time_with_host_periodically[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3462071Z       [31m-[0m [0m[1m[0mtags[0m[0m                                    = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3463191Z       [31m-[0m [0m[1m[0mtools_upgrade_policy[0m[0m                    = "manual" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3463917Z       [31m-[0m [0m[1m[0muuid[0m[0m                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3464350Z       [31m-[0m [0m[1m[0mvapp_transport[0m[0m                          = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3464758Z       [31m-[0m [0m[1m[0mvbs_enabled[0m[0m                             = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3465177Z       [31m-[0m [0m[1m[0mvmware_tools_status[0m[0m                     = "guestToolsRunning" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3465649Z       [31m-[0m [0m[1m[0mvmx_path[0m[0m                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3466046Z       [31m-[0m [0m[1m[0mvvtd_enabled[0m[0m                            = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3466434Z       [31m-[0m [0m[1m[0mwait_for_guest_ip_timeout[0m[0m               = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3466811Z       [31m-[0m [0m[1m[0mwait_for_guest_net_routable[0m[0m             = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3467208Z       [31m-[0m [0m[1m[0mwait_for_guest_net_timeout[0m[0m              = 5 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3467340Z 
2026-12-24T18:22:49.3467511Z       [31m-[0m [0mclone {
2026-12-24T18:22:49.3467746Z           [31m-[0m [0m[1m[0mlinked_clone[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3468008Z           [31m-[0m [0m[1m[0movf_network_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3468254Z           [31m-[0m [0m[1m[0movf_storage_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3468553Z           [31m-[0m [0m[1m[0mtemplate_uuid[0m[0m   = "4223ae75-dbab-b31f-1d14-5759676bc695" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3468819Z           [31m-[0m [0m[1m[0mtimeout[0m[0m         = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3468889Z 
2026-12-24T18:22:49.3469051Z           [31m-[0m [0mcustomize {
2026-12-24T18:22:49.3469416Z               [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [
2026-12-24T18:22:49.3469866Z                   [31m-[0m [0m"10.116.193.77",
2026-12-24T18:22:49.3470058Z                   [31m-[0m [0m"10.116.193.78",
2026-12-24T18:22:49.3470252Z                 ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3470493Z               [31m-[0m [0m[1m[0mdns_suffix_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3470840Z               [31m-[0m [0m[1m[0mipv4_gateway[0m[0m    = "10.116.192.1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3471101Z               [31m-[0m [0m[1m[0mtimeout[0m[0m         = 10 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3471172Z 
2026-12-24T18:22:49.3471347Z               [31m-[0m [0mlinux_options {
2026-12-24T18:22:49.3471605Z                   [31m-[0m [0m[1m[0mdomain[0m[0m       = "agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3472060Z                   [31m-[0m [0m[1m[0mhost_name[0m[0m    = "caddeapllx1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3472351Z                   [31m-[0m [0m[1m[0mhw_clock_utc[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3472509Z                 }
2026-12-24T18:22:49.3472576Z 
2026-12-24T18:22:49.3472881Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:22:49.3473253Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3473531Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3473796Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3474053Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3474201Z                 }
2026-12-24T18:22:49.3474386Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:22:49.3474645Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3474914Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "192.168.240.148" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3475166Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3475412Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3475641Z                 }
2026-12-24T18:22:49.3475771Z             }
2026-12-24T18:22:49.3475881Z         }
2026-12-24T18:22:49.3475928Z 
2026-12-24T18:22:49.3476084Z       [31m-[0m [0mdisk {
2026-12-24T18:22:49.3476315Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3476586Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3476860Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3477155Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3477426Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3477690Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3477956Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3478200Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3478439Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3478688Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3479033Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3479288Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3479543Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3479851Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3480131Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3480394Z           [31m-[0m [0m[1m[0msize[0m[0m             = 37 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3480643Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3480891Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3481187Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C299-d888-0697-8d29-39d539daa240" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3481458Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3481603Z         }
2026-12-24T18:22:49.3481763Z       [31m-[0m [0mdisk {
2026-12-24T18:22:49.3482064Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3482322Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3482601Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3482875Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:2" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3483147Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3483459Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3483718Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3483976Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3484219Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3484469Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3484723Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3484973Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3485219Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2002 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3485468Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3485742Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3486030Z           [31m-[0m [0m[1m[0msize[0m[0m             = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3486273Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3486514Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3486798Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C292-182f-03ca-bc62-4fc5c72c3331" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3487060Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3487286Z         }
2026-12-24T18:22:49.3487332Z 
2026-12-24T18:22:49.3487518Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:22:49.3487766Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3488092Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3488345Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3488608Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3488876Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3489166Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:7" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3489433Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3489719Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:2b:41" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3490057Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-68733" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3490383Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3490531Z         }
2026-12-24T18:22:49.3490714Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:22:49.3490958Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3491267Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3491534Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3491800Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3492136Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3492432Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:8" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3492700Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4001 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3493022Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:60:14" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3493318Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-72342" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3493576Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:22:49.3493787Z         }
2026-12-24T18:22:49.3493909Z     }
2026-12-24T18:22:49.3493955Z 
2026-12-24T18:22:49.3494150Z [0m[1mPlan:[0m 0 to add, 0 to change, 1 to destroy.
2026-12-24T18:22:49.3494312Z [0m[0m
2026-12-24T18:22:49.3494479Z [1mChanges to Outputs:[0m[0m
2026-12-24T18:22:49.3494693Z   [31m-[0m [0m[1m[0mlog_consulta_tag[0m[0m = <<-EOT
2026-12-24T18:22:49.3494852Z         Response: <Response [201]>
2026-12-24T18:22:49.3495063Z         Autenticação realizada com sucesso v-center
2026-12-24T18:22:49.3495217Z         Response: <Response [200]>
2026-12-24T18:22:49.3495450Z          Headers:  {'vmware-api-session-id': 'bafe57f1880f794b6bae6ad76577e9ee'}
2026-12-24T18:22:49.3495620Z         Url Vcenter: 10.122.144.195
2026-12-24T18:22:49.3495764Z         Total de Categorias encontradas: 496
2026-12-24T18:22:49.3495920Z         Total de itens verificados: 496
2026-12-24T18:22:49.3496120Z         Sistema não encontrada na categoria ADDR
2026-12-24T18:22:49.3496315Z     EOT [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:23:19.5306075Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Destroying... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m[0m
2026-12-24T18:23:19.7807548Z [31m╷[0m[0m
2026-12-24T18:23:19.7807934Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:23:19.7808759Z [31m│[0m [0m
2026-12-24T18:23:19.7809440Z [31m│[0m [0m[0m  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:23:19.7812108Z [31m│[0m [0m 226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config[4m["default_satellite_user"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:23:19.7812538Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:23:19.7812873Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:23:19.7813087Z [31m│[0m [0m[0m
2026-12-24T18:23:19.7814090Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:23:19.7815189Z [31m╵[0m[0m
2026-12-24T18:23:19.7828025Z [31m╷[0m[0m
2026-12-24T18:23:19.7828249Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:23:19.7828431Z [31m│[0m [0m
2026-12-24T18:23:19.7828671Z [31m│[0m [0m[0m  on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:23:19.7829201Z [31m│[0m [0m 227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config[4m["default_satellite_password"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:23:19.7829588Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:23:19.7829862Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:23:19.7830052Z [31m│[0m [0m[0m
2026-12-24T18:23:19.7830285Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:23:19.7830574Z [31m╵[0m[0m
2026-12-24T18:23:19.9245612Z ##[error]Bash exited with code '1'.
2026-12-24T18:23:19.9266399Z ##[warning]RetryHelper encountered task failure, will retry (attempt #: 3 out of 3) after 9000 ms
2026-12-24T18:23:29.0268923Z Generating script.
2026-12-24T18:23:29.0281749Z ========================== Starting Command Output ===========================
2026-12-24T18:23:29.0293797Z [command]/bin/bash /opt/ads-agent/_work/_temp/9441c75a-156c-4707-8073-899efc4da0b3.sh
2026-12-24T18:23:29.0400443Z /opt/ads-agent/_work/_temp/9441c75a-156c-4707-8073-899efc4da0b3.sh: line 12: vm_***s_recreate: comando não encontrado
2026-12-24T18:23:30.7004712Z [0m[1mdata.vsphere_datacenter.dc: Reading...[0m[0m
2026-12-24T18:23:30.7005037Z [0m[1mdata.vsphere_tag_category.addr: Reading...[0m[0m
2026-12-24T18:23:30.7005263Z [0m[1mdata.vsphere_folder.folder: Reading...[0m[0m
2026-12-24T18:23:30.7062366Z [0m[1mdata.vsphere_folder.folder: Read complete after 0s [id=group-v22][0m
2026-12-24T18:23:31.0854752Z [0m[1mdata.vsphere_tag_category.addr: Read complete after 0s [id=urn:vmomi:InventoryServiceCategory:40fbf91f-3227-40d6-9785-a481d122536e:GLOBAL][0m
2026-12-24T18:23:31.0870759Z [0m[1mdata.external.consulta_tag: Reading...[0m[0m
2026-12-24T18:23:31.0935614Z [0m[1mdata.vsphere_datacenter.dc: Read complete after 0s [id=datacenter-21][0m
2026-12-24T18:23:31.3314067Z [0m[1mdata.vsphere_network.network_bck_1: Reading...[0m[0m
2026-12-24T18:23:31.3315387Z [0m[1mdata.vsphere_virtual_machine.template: Reading...[0m[0m
2026-12-24T18:23:31.3323164Z [0m[1mdata.vsphere_datastore.datastore: Reading...[0m[0m
2026-12-24T18:23:31.3324132Z [0m[1mdata.vsphere_network.network_bck: Reading...[0m[0m
2026-12-24T18:23:31.3324950Z [0m[1mdata.vsphere_compute_cluster.cluster: Reading...[0m[0m
2026-12-24T18:23:31.3333189Z [0m[1mdata.vsphere_resource_pool.pool: Reading...[0m[0m
2026-12-24T18:23:31.3334920Z [0m[1mdata.vsphere_network.network: Reading...[0m[0m
2026-12-24T18:23:31.3531437Z [0m[1mdata.vsphere_network.network_bck: Read complete after 0s [id=dvportgroup-72342][0m
2026-12-24T18:23:31.3536223Z [0m[1mdata.vsphere_network.network: Read complete after 0s [id=dvportgroup-68733][0m
2026-12-24T18:23:31.3542249Z [0m[1mdata.vsphere_network.network_bck_1: Read complete after 0s [id=dvportgroup-1065714][0m
2026-12-24T18:23:31.3560064Z [0m[1mdata.vsphere_resource_pool.pool: Read complete after 0s [id=resgroup-1062077][0m
2026-12-24T18:23:31.3786857Z [0m[1mdata.vsphere_datastore.datastore: Read complete after 0s [id=datastore-829894][0m
2026-12-24T18:23:31.3793111Z [0m[1mdata.vsphere_compute_cluster.cluster: Read complete after 0s [id=domain-c710514][0m
2026-12-24T18:23:32.7768339Z [0m[1mdata.vsphere_virtual_machine.template: Read complete after 2s [id=4202f270-438c-5d44-fda3-2b645283b5a7][0m
2026-12-24T18:23:37.2875703Z [0m[1mdata.external.consulta_tag: Read complete after 6s [id=-][0m
2026-12-24T18:23:37.3016230Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Refreshing state... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m
2026-12-24T18:24:08.0231786Z 
2026-12-24T18:24:08.0232507Z Terraform used the selected providers to generate the following execution
2026-12-24T18:24:08.0232708Z plan. Resource actions are indicated with the following symbols:
2026-12-24T18:24:08.0236762Z   [31m-[0m destroy
2026-12-24T18:24:08.0237704Z [0m
2026-12-24T18:24:08.0237959Z Terraform will perform the following actions:
2026-12-24T18:24:08.0238094Z 
2026-12-24T18:24:08.0372000Z [1m  # vsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"][0m will be [1m[31mdestroyed[0m[0m
2026-12-24T18:24:08.0372416Z [0m  [31m-[0m[0m resource "vsphere_virtual_machine" "vm" {
2026-12-24T18:24:08.0373028Z       [31m-[0m [0m[1m[0mannotation[0m[0m                              = "Gerenciado pelo Packer/Terraform - Esteiras Ageis - SIMIL-BATCH-TQS - Template: controlm9p-openjdk17-rhel93-v006 - caddeapllx1972.agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0373639Z       [31m-[0m [0m[1m[0mboot_delay[0m[0m                              = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0374032Z       [31m-[0m [0m[1m[0mboot_retry_delay[0m[0m                        = 10000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0374420Z       [31m-[0m [0m[1m[0mboot_retry_enabled[0m[0m                      = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0374972Z       [31m-[0m [0m[1m[0mchange_version[0m[0m                          = "2026-12-12T21:09:37.925363Z" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0375397Z       [31m-[0m [0m[1m[0mcpu_hot_add_enabled[0m[0m                     = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0376040Z       [31m-[0m [0m[1m[0mcpu_hot_remove_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0376423Z       [31m-[0m [0m[1m[0mcpu_limit[0m[0m                               = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0376827Z       [31m-[0m [0m[1m[0mcpu_performance_counters_enabled[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0377226Z       [31m-[0m [0m[1m[0mcpu_reservation[0m[0m                         = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0377598Z       [31m-[0m [0m[1m[0mcpu_share_count[0m[0m                         = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0377990Z       [31m-[0m [0m[1m[0mcpu_share_level[0m[0m                         = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0378328Z       [31m-[0m [0m[1m[0mcustom_attributes[0m[0m                       = {
2026-12-24T18:24:08.0378966Z           [31m-[0m [0m"203" = "Backup Server=cadsvaprap003.intra.caixa.gov.br, Policy=721e04a9-f8b0-4a9d-a22f-f4886b2437e5, Stage=cdc0c151-07d2-e027-39ab-1387356c4ed6, StartTime=2026-12-21T23:44:57Z, EndTime=2026-12-21T23:45:26Z"
2026-12-24T18:24:08.0379513Z         } [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0379907Z       [31m-[0m [0m[1m[0mdatastore_id[0m[0m                            = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0380706Z       [31m-[0m [0m[1m[0mdefault_ip_address[0m[0m                      = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0381170Z       [31m-[0m [0m[1m[0mefi_secure_boot_enabled[0m[0m                 = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0381686Z       [31m-[0m [0m[1m[0menable_disk_uuid[0m[0m                        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0382170Z       [31m-[0m [0m[1m[0menable_logging[0m[0m                          = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0382541Z       [31m-[0m [0m[1m[0mextra_config[0m[0m                            = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0382913Z       [31m-[0m [0m[1m[0mextra_config_reboot_required[0m[0m            = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0383302Z       [31m-[0m [0m[1m[0mfirmware[0m[0m                                = "bios" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0383674Z       [31m-[0m [0m[1m[0mforce_power_off[0m[0m                         = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0384076Z       [31m-[0m [0m[1m[0mguest_id[0m[0m                                = "rhel9_64Guest" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0384417Z       [31m-[0m [0m[1m[0mguest_ip_addresses[0m[0m                      = [
2026-12-24T18:24:08.0384698Z           [31m-[0m [0m"10.116.198.234",
2026-12-24T18:24:08.0385005Z           [31m-[0m [0m"fe80::250:56ff:fe82:2b41",
2026-12-24T18:24:08.0385292Z         ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0385632Z       [31m-[0m [0m[1m[0mhardware_version[0m[0m                        = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0386033Z       [31m-[0m [0m[1m[0mhost_system_id[0m[0m                          = "host-781570" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0386467Z       [31m-[0m [0m[1m[0mid[0m[0m                                      = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0386844Z       [31m-[0m [0m[1m[0mide_controller_count[0m[0m                    = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0387224Z       [31m-[0m [0m[1m[0mlatency_sensitivity[0m[0m                     = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0387591Z       [31m-[0m [0m[1m[0mmemory[0m[0m                                  = 4096 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0387968Z       [31m-[0m [0m[1m[0mmemory_hot_add_enabled[0m[0m                  = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0388337Z       [31m-[0m [0m[1m[0mmemory_limit[0m[0m                            = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0388694Z       [31m-[0m [0m[1m[0mmemory_reservation[0m[0m                      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0389118Z       [31m-[0m [0m[1m[0mmemory_reservation_locked_to_max[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0389546Z       [31m-[0m [0m[1m[0mmemory_share_count[0m[0m                      = 40960 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0389949Z       [31m-[0m [0m[1m[0mmemory_share_level[0m[0m                      = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0390712Z       [31m-[0m [0m[1m[0mmigrate_wait_timeout[0m[0m                    = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0391207Z       [31m-[0m [0m[1m[0mmoid[0m[0m                                    = "vm-1064719" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0391605Z       [31m-[0m [0m[1m[0mname[0m[0m                                    = "CADDEAPLLX1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0392070Z       [31m-[0m [0m[1m[0mnested_hv_enabled[0m[0m                       = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0392549Z       [31m-[0m [0m[1m[0mnum_cores_per_socket[0m[0m                    = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0392911Z       [31m-[0m [0m[1m[0mnum_cpus[0m[0m                                = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0393391Z       [31m-[0m [0m[1m[0mnvme_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0393814Z       [31m-[0m [0m[1m[0mpci_device_id[0m[0m                           = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0394210Z       [31m-[0m [0m[1m[0mpower_state[0m[0m                             = "on" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0394587Z       [31m-[0m [0m[1m[0mpoweron_timeout[0m[0m                         = 300 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0394951Z       [31m-[0m [0m[1m[0mreboot_required[0m[0m                         = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0395334Z       [31m-[0m [0m[1m[0mresource_pool_id[0m[0m                        = "resgroup-1062077" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0395719Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_power_on[0m[0m        = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0396194Z       [31m-[0m [0m[1m[0mrun_tools_scripts_after_resume[0m[0m          = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0396592Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_reboot[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0396991Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_shutdown[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0397378Z       [31m-[0m [0m[1m[0mrun_tools_scripts_before_guest_standby[0m[0m  = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0397752Z       [31m-[0m [0m[1m[0msata_controller_count[0m[0m                   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0398145Z       [31m-[0m [0m[1m[0mscsi_bus_sharing[0m[0m                        = "noSharing" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0398510Z       [31m-[0m [0m[1m[0mscsi_controller_count[0m[0m                   = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0398878Z       [31m-[0m [0m[1m[0mscsi_type[0m[0m                               = "pvscsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0399242Z       [31m-[0m [0m[1m[0mshutdown_wait_timeout[0m[0m                   = 3 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0399616Z       [31m-[0m [0m[1m[0mswap_placement_policy[0m[0m                   = "inherit" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0399994Z       [31m-[0m [0m[1m[0msync_time_with_host[0m[0m                     = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0400373Z       [31m-[0m [0m[1m[0msync_time_with_host_periodically[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0400744Z       [31m-[0m [0m[1m[0mtags[0m[0m                                    = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0401109Z       [31m-[0m [0m[1m[0mtools_upgrade_policy[0m[0m                    = "manual" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0401526Z       [31m-[0m [0m[1m[0muuid[0m[0m                                    = "42022849-3c28-172d-8da3-9d8ab78428f3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0402039Z       [31m-[0m [0m[1m[0mvapp_transport[0m[0m                          = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0402470Z       [31m-[0m [0m[1m[0mvbs_enabled[0m[0m                             = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0402879Z       [31m-[0m [0m[1m[0mvmware_tools_status[0m[0m                     = "guestToolsRunning" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0403402Z       [31m-[0m [0m[1m[0mvmx_path[0m[0m                                = "CADDEAPLLX1972/CADDEAPLLX1972.vmx" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0403783Z       [31m-[0m [0m[1m[0mvvtd_enabled[0m[0m                            = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0404241Z       [31m-[0m [0m[1m[0mwait_for_guest_ip_timeout[0m[0m               = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0404619Z       [31m-[0m [0m[1m[0mwait_for_guest_net_routable[0m[0m             = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0404994Z       [31m-[0m [0m[1m[0mwait_for_guest_net_timeout[0m[0m              = 5 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0405104Z 
2026-12-24T18:24:08.0405320Z       [31m-[0m [0mclone {
2026-12-24T18:24:08.0405649Z           [31m-[0m [0m[1m[0mlinked_clone[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0405997Z           [31m-[0m [0m[1m[0movf_network_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0406806Z           [31m-[0m [0m[1m[0movf_storage_map[0m[0m = {} [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0407222Z           [31m-[0m [0m[1m[0mtemplate_uuid[0m[0m   = "4223ae75-dbab-b31f-1d14-5759676bc695" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0407598Z           [31m-[0m [0m[1m[0mtimeout[0m[0m         = 30 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0407723Z 
2026-12-24T18:24:08.0407949Z           [31m-[0m [0mcustomize {
2026-12-24T18:24:08.0408316Z               [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [
2026-12-24T18:24:08.0408598Z                   [31m-[0m [0m"10.116.193.77",
2026-12-24T18:24:08.0408867Z                   [31m-[0m [0m"10.116.193.78",
2026-12-24T18:24:08.0409138Z                 ] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0409501Z               [31m-[0m [0m[1m[0mdns_suffix_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0409893Z               [31m-[0m [0m[1m[0mipv4_gateway[0m[0m    = "10.116.192.1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0410348Z               [31m-[0m [0m[1m[0mtimeout[0m[0m         = 10 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0410534Z 
2026-12-24T18:24:08.0411183Z               [31m-[0m [0mlinux_options {
2026-12-24T18:24:08.0411582Z                   [31m-[0m [0m[1m[0mdomain[0m[0m       = "agil.nprd.caixa.gov.br" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0412046Z                   [31m-[0m [0m[1m[0mhost_name[0m[0m    = "caddeapllx1972" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0412425Z                   [31m-[0m [0m[1m[0mhw_clock_utc[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0412638Z                 }
2026-12-24T18:24:08.0412714Z 
2026-12-24T18:24:08.0412956Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:24:08.0413311Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0413686Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "10.116.198.234" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0414595Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0414950Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0415158Z                 }
2026-12-24T18:24:08.0415406Z               [31m-[0m [0mnetwork_interface {
2026-12-24T18:24:08.0415746Z                   [31m-[0m [0m[1m[0mdns_***_list[0m[0m = [] [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0416128Z                   [31m-[0m [0m[1m[0mipv4_address[0m[0m    = "192.168.240.148" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0416487Z                   [31m-[0m [0m[1m[0mipv4_netmask[0m[0m    = 19 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0416956Z                   [31m-[0m [0m[1m[0mipv6_netmask[0m[0m    = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0417162Z                 }
2026-12-24T18:24:08.0417329Z             }
2026-12-24T18:24:08.0417891Z         }
2026-12-24T18:24:08.0417975Z 
2026-12-24T18:24:08.0418307Z       [31m-[0m [0mdisk {
2026-12-24T18:24:08.0418676Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0419042Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0419420Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0419830Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0420212Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0420583Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0420939Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0421306Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0421662Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0422151Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0422527Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0422881Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0423222Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0423565Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk0" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0423960Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0424323Z           [31m-[0m [0m[1m[0msize[0m[0m             = 37 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0424670Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0425051Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0425453Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C299-d888-0697-8d29-39d539daa240" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0425823Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0426030Z         }
2026-12-24T18:24:08.0426252Z       [31m-[0m [0mdisk {
2026-12-24T18:24:08.0426631Z           [31m-[0m [0m[1m[0mattach[0m[0m           = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0426989Z           [31m-[0m [0m[1m[0mcontroller_type[0m[0m  = "scsi" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0427377Z           [31m-[0m [0m[1m[0mdatastore_id[0m[0m     = "datastore-734579" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0427760Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m   = "scsi:0:2" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0428135Z           [31m-[0m [0m[1m[0mdisk_mode[0m[0m        = "persistent" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0428497Z           [31m-[0m [0m[1m[0mdisk_sharing[0m[0m     = "sharingNone" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0428857Z           [31m-[0m [0m[1m[0meagerly_scrub[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0429294Z           [31m-[0m [0m[1m[0mio_limit[0m[0m         = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0429644Z           [31m-[0m [0m[1m[0mio_reservation[0m[0m   = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0430853Z           [31m-[0m [0m[1m[0mio_share_count[0m[0m   = 1000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0431380Z           [31m-[0m [0m[1m[0mio_share_level[0m[0m   = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0431741Z           [31m-[0m [0m[1m[0mkeep_on_remove[0m[0m   = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0432159Z           [31m-[0m [0m[1m[0mkey[0m[0m              = 2002 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0432504Z           [31m-[0m [0m[1m[0mlabel[0m[0m            = "disk1" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0432903Z           [31m-[0m [0m[1m[0mpath[0m[0m             = "CADDEAPLLX1972/CADDEAPLLX1972_1.vmdk" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0433256Z           [31m-[0m [0m[1m[0msize[0m[0m             = 1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0433598Z           [31m-[0m [0m[1m[0mthin_provisioned[0m[0m = true [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0433938Z           [31m-[0m [0m[1m[0munit_number[0m[0m      = 2 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0434330Z           [31m-[0m [0m[1m[0muuid[0m[0m             = "6000C292-182f-03ca-bc62-4fc5c72c3331" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0434723Z           [31m-[0m [0m[1m[0mwrite_through[0m[0m    = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0434924Z         }
2026-12-24T18:24:08.0434990Z 
2026-12-24T18:24:08.0435224Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:24:08.0435556Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0435929Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0436326Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0436705Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0437074Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0437522Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:7" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0437889Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4000 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0438299Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:2b:41" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0438703Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-68733" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0439076Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0439288Z         }
2026-12-24T18:24:08.0439529Z       [31m-[0m [0mnetwork_interface {
2026-12-24T18:24:08.0439861Z           [31m-[0m [0m[1m[0madapter_type[0m[0m          = "vmxnet3" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0440227Z           [31m-[0m [0m[1m[0mbandwidth_limit[0m[0m       = -1 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0440581Z           [31m-[0m [0m[1m[0mbandwidth_reservation[0m[0m = 0 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0440938Z           [31m-[0m [0m[1m[0mbandwidth_share_count[0m[0m = 50 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0441303Z           [31m-[0m [0m[1m[0mbandwidth_share_level[0m[0m = "normal" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0441685Z           [31m-[0m [0m[1m[0mdevice_address[0m[0m        = "pci:0:8" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0442212Z           [31m-[0m [0m[1m[0mkey[0m[0m                   = 4001 [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0442602Z           [31m-[0m [0m[1m[0mmac_address[0m[0m           = "00:50:56:82:60:14" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0443074Z           [31m-[0m [0m[1m[0mnetwork_id[0m[0m            = "dvportgroup-72342" [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0443431Z           [31m-[0m [0m[1m[0muse_static_mac[0m[0m        = false [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.0443640Z         }
2026-12-24T18:24:08.0443793Z     }
2026-12-24T18:24:08.0443872Z 
2026-12-24T18:24:08.0444136Z [0m[1mPlan:[0m 0 to add, 0 to change, 1 to destroy.
2026-12-24T18:24:08.0444369Z [0m[0m
2026-12-24T18:24:08.0444607Z [1mChanges to Outputs:[0m[0m
2026-12-24T18:24:08.0444895Z   [31m-[0m [0m[1m[0mlog_consulta_tag[0m[0m = <<-EOT
2026-12-24T18:24:08.0445115Z         Response: <Response [201]>
2026-12-24T18:24:08.0445429Z         Autenticação realizada com sucesso v-center
2026-12-24T18:24:08.0445647Z         Response: <Response [200]>
2026-12-24T18:24:08.0445968Z          Headers:  {'vmware-api-session-id': '7aa34ce8a710db558612eb247fbf6b05'}
2026-12-24T18:24:08.0446214Z         Url Vcenter: 10.122.144.195
2026-12-24T18:24:08.0446444Z         Total de Categorias encontradas: 496
2026-12-24T18:24:08.0446663Z         Total de itens verificados: 496
2026-12-24T18:24:08.0446946Z         Sistema não encontrada na categoria ADDR
2026-12-24T18:24:08.0447228Z     EOT [90m->[0m [0m[90mnull[0m[0m
2026-12-24T18:24:08.1837979Z [0m[1mvsphere_virtual_machine.vm["caddeapllx1972.agil.nprd.caixa.gov.br"]: Destroying... [id=42022849-3c28-172d-8da3-9d8ab78428f3][0m[0m
2026-12-24T18:24:08.4476863Z [31m╷[0m[0m
2026-12-24T18:24:08.4477150Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:24:08.4477334Z [31m│[0m [0m
2026-12-24T18:24:08.4477561Z [31m│[0m [0m[0m  on main.tf line 226, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:24:08.4477954Z [31m│[0m [0m 226:       "sudo sed -i \"s|.*:username:.*|  :username: '${self.extra_config[4m["default_satellite_user"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:24:08.4478250Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:24:08.4478493Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:24:08.4478682Z [31m│[0m [0m[0m
2026-12-24T18:24:08.4478908Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:24:08.4479088Z [31m╵[0m[0m
2026-12-24T18:24:08.4511380Z [31m╷[0m[0m
2026-12-24T18:24:08.4512250Z [31m│[0m [0m[1m[31mError: [0m[0m[1mInvalid index[0m
2026-12-24T18:24:08.4512523Z [31m│[0m [0m
2026-12-24T18:24:08.4512753Z [31m│[0m [0m[0m  on main.tf line 227, in resource "vsphere_virtual_machine" "vm":
2026-12-24T18:24:08.4513135Z [31m│[0m [0m 227:       "sudo sed -i \"s|.*:password:.*|  :password: '${self.extra_config[4m["default_satellite_password"][0m}'|\" /etc/hammer/cli.modules.d/foreman.yml",[0m
2026-12-24T18:24:08.4513457Z [31m│[0m [0m    [90m├────────────────[0m
2026-12-24T18:24:08.4513688Z [31m│[0m [0m[0m    [90m│[0m [1mself.extra_config[0m is empty map of string
2026-12-24T18:24:08.4513885Z [31m│[0m [0m[0m
2026-12-24T18:24:08.4514127Z [31m│[0m [0mThe given key does not identify an element in this collection value.
2026-12-24T18:24:08.4514312Z [31m╵[0m[0m
2026-12-24T18:24:08.6060324Z ##[error]Bash exited with code '1'.
2026-12-24T18:24:08.6092370Z ##[section]Finishing: Terraform destroy



<img width="1866" height="889" alt="image" src="https://github.com/user-attachments/assets/2b6006b5-3421-436f-af98-bd847c6ee599" />


COLOQUEI SO NA RELEASE E MESMO ASSIM DEU RUIM
