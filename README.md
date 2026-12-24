
[root@sbrdeapllx0001 bin]# getent hosts sbrdeapllx067
[root@sbrdeapllx0001 bin]# $C --command="/host=azure_teste_dr_sbrdeapllx067/interface=*:read-resource(include-runtime=true)" </dev/null | grep -i address
            "address" => [
                "any-address" => undefined,
                "any-ipv4-address" => undefined,
                "any-ipv6-address" => undefined,
                "inet-address" => expression "${jboss.bind.address.management:127.0.0.1}",
                "link-local-address" => undefined,
                "loopback-address" => undefined,
                "public-address" => undefined,
                "site-local-address" => undefined,
            "address" => [
                "any-address" => undefined,
                "any-ipv4-address" => undefined,
                "any-ipv6-address" => undefined,
                "inet-address" => expression "${jboss.bind.address:127.0.0.1}",
                "link-local-address" => undefined,
                "loopback-address" => undefined,
                "public-address" => undefined,
                "site-local-address" => undefined,
            "address" => [
                "any-address" => undefined,
                "any-ipv4-address" => undefined,
                "any-ipv6-address" => undefined,
                "inet-address" => expression "${jboss.bind.address.unsecure:127.0.0.1}",
                "link-local-address" => undefined,
                "loopback-address" => undefined,
                "public-address" => undefined,
                "site-local-address" => undefined,
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# ^C
[root@sbrdeapllx0001 bin]# exit
exit
-sh-4.1$ exit
logout
Connection to 10.116.89.177 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.94.187
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
SHA256:26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW/Fq1MtBw.
Please contact your system administrator.
Add correct host key in /caixa/usr/p585600/.ssh/known_hosts to get rid of this message.
Offending RSA key in /caixa/usr/p585600/.ssh/known_hosts:212
Host key for 10.116.94.187 has changed and you have requested strict checking.
Host key verification failed.
[p585600@cadsvitrlx100 ~]$
