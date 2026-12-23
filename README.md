$
-sh-4.2$ sudo su
[sudo] senha para p585600:
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]# ps -ef | grep -i [t]erraform
sadscp01   2240   2235 16 10:23 ?        00:00:01 terraform plan
sadscp01   2379   2240 13 10:23 ?        00:00:00 .terraform/providers/registry.terraform.io/hashicorp/vsphere/2.12.0/linux_amd64/terraform-provider-vsphere_v2.12.0_x5
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]# terraform workspace select tqs
bash: terraform: comando não encontrado
[root@cadsvaprlx068 p585600]# terraform state pull > ~/sigec-comercial-web-tqs_$(date +%Y%m%d_%H%M).tfstate
bash: terraform: comando não encontrado
[root@cadsvaprlx068 p585600]# terraform force-unlock 9eb40f24-c311-7456-551e-a51294886d1b
bash: terraform: comando não encontrado
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]#
[root@cadsvaprlx068 p585600]#
