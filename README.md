uptime
ip -br a
df -hT /sigov
grep sigov /etc/fstab
sudo -u jboss sh -c 'touch /sigov/teste && rm /sigov/teste' && echo OK
