cp -p /etc/nfsmount.conf /etc/nfsmount.conf.bkp_$(date +%Y%m%d_%H%M)
grep -q 'MountPoint "/sipdm"' /etc/nfsmount.conf || printf '\n[ MountPoint "/sipdm" ]\nNfsvers=3\n' >> /etc/nfsmount.conf
umount /sipdm && mount /sipdm

echo "--- fstab";  grep -i sipdm /etc/fstab
echo "--- mount";  mount | grep -i sipdm
echo "--- escrita"; sudo -u p585600 sh -c 'touch /sipdm/.teste && rm /sipdm/.teste && echo OK'
