sudo -i

echo "== MEMORIA"; free -m
grep -E 'MemTotal|MemFree|Swap|Commit|HugePages' /proc/meminfo
sysctl vm.overcommit_memory vm.overcommit_ratio kernel.pid_max kernel.threads-max

echo "== THREADS POR USUARIO"
ps -eL -o user= | sort | uniq -c | sort -rn | head

echo "== JVMs"
for p in $(pgrep java); do
  echo "--- PID $p"
  ps -o user=,nlwp=,rss=,vsz=,lstart= -p $p
  tr '\0' '\n' < /proc/$p/cmdline | grep -E '^-Xm|^-Xss|PermSize|sitec'
  grep -E 'processes|open files' /proc/$p/limits
done

echo "== LIMITES"
grep -vE '^\s*#|^\s*$' /etc/security/limits.conf /etc/security/limits.d/*
ls -l /etc/security/limits.conf /etc/security/limits.d/

echo "== DISCO"; df -h; df -i

echo "== OOM"
dmesg | grep -iE 'out of memory|killed process' | tail
grep -iE 'out of memory|killed process' /var/log/messages* | tail

echo "== SCRIPT DE START"
grep -nE 'su |runuser|ulimit|JAVA_OPTS|run\.sh|standalone|>|\.pid' /etc/init.d/jboss-argus-tqs







su - USUARIO_JBOSS -s /bin/bash -c 'ulimit -u; /CAMINHO/java -Xms2g -Xmx2g -version'


