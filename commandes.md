# Commandes clés (identiques sur les deux machines)

```bat
:: Pare-feu actif (sinon les règles IPsec sont ignorées)
netsh advfirewall set allprofiles state on

:: R1 : ping protégé par AH
netsh advfirewall consec add rule name=R1 endpoint1=192.168.56.105 endpoint2=192.168.56.106 protocol=icmpv4 action=requireinrequireout auth1=computerpsk auth1psk=<PSK> qmsecmethods=ah:sha256

:: R2 : HTTP protégé par ESP
netsh advfirewall consec add rule name=R2 endpoint1=192.168.56.105 endpoint2=192.168.56.106 protocol=tcp port1=80 action=requireinrequireout auth1=computerpsk auth1psk=<PSK> qmsecmethods=esp:sha256-aes256

:: Vérifications
netsh advfirewall consec show rule name=all
netsh advfirewall monitor show mmsa
netsh advfirewall monitor show qmsa
```

Filtres Wireshark : `icmp`, `http`, `isakmp`, `ah`, `esp`.
