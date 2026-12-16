# Domoticium 2

Application Domoticium servie par la machine de la maison.

- Adresse de la maison : par le tunnel Cloudflare de la maison.
- Accès local par le Wi-Fi : port 8201.

Version de développement, installée et réglée par le technicien Domoticium.

## Application

- Pages dessinées une par une (sur ordinateur d'abord). Déjà là :
  - **Énergie** : consommation sur 24 heures, 7 jours, le mois ou l'année,
    par appareil et pour toute la maison avec un module Linky ; coût selon
    le tarif choisi (grille officielle EDF Tarif Bleu ou prix saisis),
    budget du mois facultatif, comparaison avec l'an dernier quand les deux
    périodes sont complètes, consommation permanente, carbone de
    l'électricité (RTE éCO2mix, données publiques). Le tarif et le budget
    restent sur la machine.
  - **Équipements** : une ligne par pièce qui coulisse sur « Toutes les
    pièces », tous les appareils d'une pièce sur son onglet ; état et
    interrupteur sur chaque carte ; détail fixe de l'appareil choisi
    (dernier changement, 5 dernières activités sur 3 jours, consommation
    d'une prise sur 7 jours, CO₂ d'un capteur d'air sur 24 h).
  - **Caméras** : toutes les caméras en direct dès l'ouverture (qualité
    réduite quand elles en ont une, arrêt quand l'onglet est caché) ; un
    clic met une caméra en avant avec toutes ses fonctions (écouter, parler,
    photo, qualité, plein écran, orientation, commandes de la marque, zones
    masquées). Direct uniquement, aucune image enregistrée.
  - **Règles** : scènes enregistrées dans Home Assistant (créer, modifier,
    tester puis revenir comme avant, reprendre l'état actuel, lancer,
    épingler pour l'accueil, supprimer). Chaque appareil se règle comme dans
    Home Assistant : luminosité, blanc et volume au curseur, toute couleur,
    effets, oscillation et sens d'un ventilateur, source et mode son,
    balayage d'un climatiseur. « Plus de réglages » donne les réglages
    internes d'un appareil (verrou enfant, voyant…) ; le mode de la maison,
    les autres aides et les automatisations (actives ou en pause) se règlent
    aussi. Un réglage fait dans Home Assistant que la page ne sait pas
    montrer est gardé tel quel.
    Automatisations enregistrées dans Home Assistant, en trois blocs :
    **Quand** (un appareil qui change ou passe un seuil, une heure et des
    jours, régulièrement (toutes les 1 à 30 min, ou toutes les 1 à 12 h),
    le lever ou le coucher du soleil, un appui sur une télécommande
    Zigbee ou un bouton Matter, le début ou la fin d'une période d'un
    calendrier, chaque jour férié à une heure), **Et si** (plage horaire, jours, jour ou nuit, état d'un
    appareil, mode de la maison, période en cours, jour férié ou non) et
    **Alors** (régler un
    appareil comme dans une scène, toute une pièce, lancer une scène,
    attendre). Le mode avancé ajoute plusieurs déclencheurs, la logique
    ET / OU / NON, les groupes, Si / Sinon, Répéter, attendre un événement
    et lancer une autre automatisation. « Tester maintenant » lance les
    actions sans rien enregistrer ; des idées toutes prêtes servent de
    départ. Une automatisation que la page ne sait pas relire entièrement
    se met en pause, mais n'est jamais modifiée. Un appui de télécommande
    Zigbee n'apparaît qu'après avoir été fait une fois.
    **Calendriers** : un calendrier de périodes (« Vacances »…) se crée à la
    demande dans Home Assistant (calendrier local), ses périodes se saisissent
    en journées entières (types proposés : Vacances, Invités, Télétravail,
    ou un autre nom) ; la prochaine période s'affiche dans l'automatisation ;
    les jours fériés du pays réglé dans Home Assistant
    s'ajoutent en un geste (région au choix, liste tenue à jour par Home
    Assistant). Un agenda ajouté dans Home Assistant (Google, CalDAV…) est lu
    seulement. Rien n'est créé tant que le client ne le demande pas.
- **Réglages** garde pour l'instant son écran provisoire.

## Coordinateur Zigbee / Thread

- **Clé USB SONOFF Dongle Plus MG24** : rien à régler, l'add-on la reconnaît
  seule (Zigbee seulement). Il écarte aussi la proposition de ZHA que Home
  Assistant fait pour cette clé : acceptée, ZHA prendrait la clé à
  Zigbee2MQTT. Une autre clé, ou deux clés, ne sont jamais devinées : les
  régler dans l'onglet « Configuration ».
- **Coordinateur réseau** (type SLZB) : onglet « Configuration », afficher les
  options facultatives, puis donner son adresse IP fixe, le port et le type de
  la puce Zigbee, et, s'il a une puce Thread, son port et sa vitesse.
- **Coordinateur changé** (adresse donnée chez le client, erreur corrigée) :
  le retaper au même endroit suffit. L'add-on le reporte seul dans
  Zigbee2MQTT et OTBR (ceux qu'il a installés), les redémarre et vérifie
  qu'ils repartent ; les appareils restent appairés. Une clé reconnue seule
  n'est jamais changée seule.
- Un réglage incomplet ou contradictoire est refusé en entier (le journal dit
  pourquoi) ; l'application continue de fonctionner.

## Ajouter un appareil Zigbee

- Depuis la page Équipements : « Ajouter un appareil », « Zigbee » et
  « Ouvrir l'appairage (60 s) », puis mettre l'appareil en mode appairage. L'application le suit en direct
  (arrivé, reconnaissance, reconnu ou non pris en charge), puis propose son
  nom et sa pièce (pièce existante ou nouvelle), écrits dans Home Assistant.
- Tout passe par Home Assistant (intégration MQTT) : l'add-on n'a ni compte
  ni mot de passe MQTT. Le sujet de base de Zigbee2MQTT est lu tout seul.
- « Retirer de la maison » (appareils Zigbee) : l'appareil est d'abord prié
  de quitter le réseau. S'il ne répond pas (à piles, endormi), l'appuyer
  pour le réveiller et réessayer, ou le retirer quand même : il faudra alors
  le remettre à zéro avant de le réutiliser.

## Ajouter un appareil Matter

- Depuis la page Équipements : « Ajouter un appareil », « Matter »,
  puis le code d'appairage (11 ou 21 chiffres sous le QR code). L'appareil,
  neuf ou remis à zéro, doit être branché près de la machine : elle le
  cherche par Bluetooth (jusqu'à 3 minutes).
- Appareil en Wi-Fi : l'application demande le Wi-Fi de la maison (2,4 GHz),
  donné seulement au serveur Matter de la machine. Sans « Enregistrer pour
  les prochains ajouts », il est retiré du serveur Matter juste après
  l'ajout, même si l'ajout rate. Le réseau Thread est donné tout seul.
- « Retirer de la maison » (appareils Matter) : l'appareil est prévenu s'il
  répond ; sinon il est quand même retiré, et il faudra le remettre à zéro
  avant de le réutiliser.

## Ajouter un appareil Wi-Fi

- Depuis la page Équipements : « Ajouter un appareil », « Wi-Fi local »,
  puis « Chercher les appareils Wi-Fi ».
  Home Assistant trouve seul, sur le réseau, les appareils des marques du
  catalogue (121 marques qui marchent sans cloud : Shelly, ESPHome, WLED,
  Nanoleaf, Hue, Sonos…, jamais Tuya). Un appareil absent de la liste
  s'ajoute en choisissant sa marque puis son adresse.
- Si sa notice le demande, mettez d'abord l'appareil sur le Wi-Fi avec
  l'appli de sa marque (une seule fois). Un Shelly ou un ESPHome neuf peut
  recevoir le Wi-Fi directement depuis l'application, par Bluetooth, près de
  la machine : le mot de passe du Wi-Fi est retapé à chaque fois et n'est
  gardé nulle part.
- Les étapes et leurs textes viennent de Home Assistant. Ensuite : nom et
  pièce de l'appareil.

## Caméras

- Depuis la page Caméras (écran provisoire) : « Ajouter une caméra », puis
  « Chercher les caméras du réseau » (ONVIF, listées par modèle ; caméras en
  Wi-Fi comprises, même si la machine est branchée par câble) ou son adresse, avec
  l'identifiant et le mot de passe de la caméra. La machine lit la caméra
  (marque, modèle, flux principal et réduit, mouvement, zoom, micro, voix) et
  essaie vraiment son flux avant de proposer son nom et sa pièce.
- Caméra sans ONVIF : la machine essaie les adresses de flux connues de 19
  marques (ou seulement celles de la marque choisie), une connexion à la
  fois, et s'arrête dès que le mot de passe est refusé (certaines caméras
  verrouillent le compte après plusieurs échecs). L'adresse du flux peut
  aussi être donnée à la main.
- Commandes de la marque : une Reolink est ajoutée aussi dans
  l'intégration Reolink de Home Assistant, une autre caméra ONVIF dans
  l'intégration ONVIF. La machine remplit le formulaire avec ce qu'elle sait
  déjà, puis nomme et range l'appareil comme la caméra ; ses commandes
  (sirène, projecteur, détections, positions enregistrées, messages
  préenregistrés, mode jour/nuit) apparaissent avec la caméra. Les autres
  réglages de la caméra (exposition, images par seconde…) restent dans
  l'appli de la marque. Si Home
  Assistant refuse (compte non administrateur, services réseau coupés…), la
  raison est affichée avec un bouton pour réessayer. La machine ne coupe
  jamais le mode privé d'une caméra. Retirer la caméra retire aussi
  l'intégration que la machine a ajoutée, pas une intégration déjà là.
- Le mot de passe de la caméra n'est gardé que sur la machine, jamais
  affiché ni écrit dans le journal ; retirer la caméra l'efface.
- Le direct est servi par la machine elle-même (relais go2rtc, version
  fixée et vérifiée dans l'image, lancé seulement s'il y a une caméra) : la
  vidéo va directement de la machine à l'écran, sans serveur extérieur (le
  STUN de Cloudflare sert seulement à trouver le chemin). Pas de relais
  TURN : si un réseau
  bloque le direct à distance, l'application de la marque reste l'accès de
  secours.
- Zones masquées : peintes en noir par la machine, l'image non masquée ne
  sort jamais.
- Parler dans la caméra : à l'ajout, la machine essaie le canal de la voix
  de la caméra (sans envoyer de son) ; le bouton « Parler » n'apparaît que
  si la caméra l'accepte. Seulement par l'adresse https de la maison (le
  navigateur refuse le micro sur l'accès local en http : bouton grisé). Le
  direct ordinaire n'ouvre jamais ce canal ; « Couper le micro » éteint le
  micro sans couper l'image, et le micro s'éteint toujours en quittant la
  caméra.
- Parler avec des zones masquées : comme sans masque, une seule connexion
  à la caméra ; l'image qui arrive sur le téléphone reste celle masquée par
  la machine.
- Photo du moment : téléchargée sur le téléphone, jamais gardée sur la
  machine.
- « Essai de fluidité (mire) » : image d'essai produite par la machine, sans
  caméra, au débit d'une caméra (1920 × 1080 à 3 Mbit/s, ou 640 × 360 à
  500 kbit/s en qualité réduite), pour mesurer le direct depuis un réseau.
- Les caméras de Frigate déjà installé ne sont pas touchées.

## Compteur Linky (module LiXee ZLinky_TIC)

- Une fois le module appairé, la machine regarde si ses mesures (index,
  puissance, tension…) arrivent seules. Certains logiciels du module ne les
  envoient pas : tant que c'est le cas, la machine les relit toutes les
  minutes ; dès qu'elles arrivent seules, elle s'arrête.
- Aucun réglage du module ni de Zigbee2MQTT n'est changé.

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
  puce Thread), la proposition de ZHA écartée, serveur Matter, leurs
  intégrations, le Bluetooth pour Matter,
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
