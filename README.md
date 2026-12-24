1. No CMD do Windows:

for %i in (sifec sifec2 sifec3 sifec4 sifec5) do @curl -sk -m 15 -o NUL -w "%i https=%{http_code} erro=%{errormsg}\n" https://%i.tqs.caixa/fec-web/
for %i in (sifec sifec5) do @curl -s -m 15 http://%i.tqs.caixa/fec-web/ | findstr /i "Erro title Location"
nslookup sifec5.tqs.caixa
nslookup teste-nao-existe-123.tqs.caixa
