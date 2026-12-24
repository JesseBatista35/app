for i in 2.4.6/https-siaud.tqs.inter.corerj.caixa8630 2.4.46/https-sitkn.tqs.inter.corerj.caixa8621; do
  v=${i%%/*}; d=/opt/open/apache/$i
  echo "== $i"
  sudo /opt/open/apache/$v/bin/httpd -t -f $d/httpd/httpd.conf -d $d -c "SSLProtocol +TLSv1.2"
done

A=/opt/open/apache
sudo ls -la $A/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/
sudo diff $A/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf $A/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf
