# Domoticium 2

Application Domoticium servie par la machine de la maison.

- Adresse de la maison : par le tunnel Cloudflare de la maison.
- Accès local par le Wi-Fi : port 8201.

Version de développement, installée et réglée par le technicien Domoticium.

## Coordinateur Zigbee / Thread

- **Clé USB** : rien à régler, la machine la trouve seule.
- **Coordinateur réseau** (type SLZB) : onglet « Configuration », afficher les
  options facultatives, puis donner son adresse IP fixe, le port et le type de
  la puce Zigbee, et, s'il a une puce Thread, son port et sa vitesse.
- Un réglage incomplet ou contradictoire est refusé en entier (le journal dit
  pourquoi) ; l'application continue de fonctionner.

## Tunnel de la maison

- Onglet « Configuration », option « Jeton du tunnel Cloudflare » (masquée) :
  avec le jeton, l'add-on lance et surveille lui-même le tunnel
  (`cloudflared`, version fixée et vérifiée dans l'image). Vide : aucun tunnel
  lancé par cet add-on.
