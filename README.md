echo "=== dotnet no PATH ==="
dotnet --list-sdks 2>/dev/null
for d in /opt/ads-agent/cache-tools/.dotnet/sdk /usr/share/dotnet/sdk; do
  echo "=== $d ==="
  ls "$d" 2>/dev/null || echo "(não existe)"
done
exit 0
