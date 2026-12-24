for u in root p585600; do
  echo "== $u"
  sudo -u "$u" sh -c 'f=/sipdm/.teste_$(id -un); touch "$f" && ls -ln "$f" && rm "$f" && echo OK'
done

getent passwd | grep -Ei 'sipdm|pdm|jboss|ctm'
ls -ln /sistemas/sipdm
