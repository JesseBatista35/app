na máquina 10.192.228.85 eu tenho um nó do cluster de cada ambiente de cada aplicação, ou seja, tenho um telllus des, um tellus tqs, um argus des e argus tqs.

 Até poucos dias atrás todos funcionavam de pé certinho. 

Desde o começo do mês mais ou menos, essa maquina parece não estar conseguindo manter todos essas 4 aplicações de pé, acreditamos  possa ser alguma questão de memória dado o sintoma, apesar da memória da máquina não parecer alta.

Nos meus testes, subi algumas vezes essas 4 aplicações em ordens diferentes e sempre o último q vou tentar subir ele da um erro genérico e pelos logs a aplicação nem tenta subir.


<img width="1912" height="752" alt="evidencia+cmds+maquina+10 192 228 85" src="https://github.com/user-attachments/assets/eed88c52-3b47-4eed-b725-8293dc008052" />



Connection to 10.116.202.85 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.192.228.85
The authenticity of host '10.192.228.85 (10.192.228.85)' can't be established.
RSA key fingerprint is SHA256:or+d96lsAsW54vlM24+7L0FFPxso2AWJ6feSuFPtuDI.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:148: 10.192.228.217
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.192.228.85' (RSA) to the list of known hosts.
###############################################################################
#
#Ambiente administrado e monitorado de forma centralizada pela CEPTIBR21
#Hostname: cxextrlx040.desenvolvimento.extracaixa
#RedHat 6.10
#Memoria Total: 25.42 GiB
#CPU's: 4 Cores: 4 Modelo: VMware Virtual Platform
###############################################################################
p585600@10.192.228.85's password:
Creating directory '/home/p585600'.
-sh-4.1$
