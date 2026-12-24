Microsoft Windows [versão 10.0.26200.9911]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Users\p585600>for %i in (sifec sifec2 sifec3 sifec4 sifec5) do @curl -sk -m 15 -o NUL -w "%i https=%{http_code} erro=%{errormsg}\n" https://%i.tqs.caixa/fec-web/
sifec https=000 erro=schannel: next InitializeSecurityContext failed: SEC_E_ILLEGAL_MESSAGE (0x80090326) - This error usually occurs when a fatal SSL/TLS alert is received (e.g. handshake failed). More detail may be available in the Windows System event log.
sifec2 https=302 erro=
sifec3 https=302 erro=
sifec4 https=302 erro=
sifec5 https=000 erro=Recv failure: Connection was reset

C:\Users\p585600>for %i in (sifec sifec5) do @curl -s -m 15 http://%i.tqs.caixa/fec-web/ | findstr /i "Erro title Location"
