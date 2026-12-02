# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: A5, A5b, A6 y A6b.
- Qué miré para encontrarla (orden y lo que vi): He mirado nftables.conf
- Qué estaba mal y por qué rompía esas pruebas: iifname "dmz" oifname "lan" accept,  lo rompia ya que acceptaba todas las conexiones que fueran de DMZ a LAN, sin mirar las reglas posteriores.
- Cómo lo arreglé: Borre la regla entera.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):# Paso 2 Examen
        iifname $VPN oifname $DMZ ip saddr $ENOLOGA ip daddr $TIENDA tcp dport 80 accept comment "Paso 2 Examen -> La enologa entra por el VPN hacia DMZ, saliendo con su IP hacia la TIENDA"
- En qué tabla y cadena, y por qué ahí: En forward ya que pasa a través del firewall
- Lo que sale en la comprobación: root@enologa:/# curl -s --max-time 3 http://172.16.20.10:80
Tienda online de Bodegas Atlantico · producto 
- Pruebas del comprobador que cambian, y por qué: En el comprobador no cambia nada. Sale todo correcto.
