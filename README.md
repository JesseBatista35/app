. No DC, descubra o IP da VM

bash
getent hosts sbrdeapllx067
$C --command="/host=azure_teste_dr_sbrdeapllx067/interface=*:read-resource(include-runtime=true)" </dev/null | grep -i address

2. Entre nela e rode como root (só leitura)

bash
hostname; uptime; free -m
timeout 15 df -hP; timeout 15 df -iP | grep -E "9[0-9]%|100%"
dmesg | grep -iE "out of memory|killed process|read-only|I/O error|nfs" | tail -20

ps -ef | grep -E "Host Controller|Process Controller|Server:" | grep -v grep | cut -c1-150

echo "== Arquivos que não são do jboss"
find /opt/jboss/jboss-eap/hc /logs -xdev ! -user jboss 2>/dev/null | head -20

echo "== Logs recentes"
find /logs /opt/jboss/jboss-eap/hc -xdev -type f -name "*.log" -mtime -3 2>/dev/null | xargs -r ls -lat | head -30

3. Veja o erro da subida

bash
for f in $(find /logs -xdev \( -name "host-controller.log" -o -name "process-controller.log" \)); do
  echo "=== $f"; tail -60 "$f"
done

for f in $(find /logs -xdev -path "*sifec-intranet3*" -name "server.log"); do
  echo "=== $f"; ls -la "$f"; grep -E "ERROR|FATAL|OutOfMemory|Caused by" "$f" | tail -30
done

Se o server.log do sifec-intranet3 não tiver nada de 23/12 às 20h45 em diante, a JVM morreu antes de iniciar, e a causa deve estar no host-controller.log ou no process-controller.log.

4. Só depois de corrigir a causa, volte ao DC e suba uma instância primeiro:

bash
$C --command="/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet3_node1_lx067:start"

Se o https://sifec3.des.caixa/fec-web/ abrir, suba as outras uma por vez, para não sobrecarregar a VM.

TQS não aparece neste domain e precisa ser visto à parte. Você tem a URL?

Me mande as saídas dos passos 1 a 3.
