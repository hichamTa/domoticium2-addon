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

## Page d'installation

- Ouverte depuis Home Assistant (« Ouvrir l'interface web » sur la page de
  l'add-on, ou « Afficher dans la barre latérale »), et réservée à ses
  administrateurs : Home Assistant refuse les autres comptes.
- Montre où en est la machine, étape par étape, et, tant que le compte du
  client n'existe pas, le lien de création à lui transmettre (provisoire :
  plus tard, envoyé par e-mail).
- Installation automatique, à chaque démarrage de l'add-on et par le bouton
  « Relancer l'installation » : Mosquitto, Zigbee2MQTT, OTBR (s'il y a une
  puce Thread), serveur Matter, leurs intégrations, le Bluetooth pour Matter,
  l'altitude de la maison (demandée une seule fois au service public de
  l'IGN, à partir de la position de la maison ; hors de France, laissée à 0),
  la météo Met.no (dès que la position de la maison est choisie dans Home
  Assistant), le mode de la maison (À la maison / Absent / Vacances) et les
  mises à jour automatiques (seulement pour Domoticium 2). Ce qui
  marche déjà n'est jamais changé ; une extension installée avant
  Domoticium 2 n'est que vérifiée.
- Aucun Wi-Fi n'y est demandé ni enregistré.
- Option « Adresse de la maison » (onglet « Configuration ») : l'adresse à
  distance, sans `https://`, utilisée par le lien de création. Vide : le lien
  passe par l'accès local, qui ne marche que sur le Wi-Fi de la maison.
- La page n'est pas ouverte sur le Wi-Fi : seul Home Assistant y accède.
