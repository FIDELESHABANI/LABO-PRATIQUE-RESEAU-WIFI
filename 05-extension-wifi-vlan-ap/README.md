# Projet 5 : extension Wi-Fi avec point d'accès TP-Link, switch Cisco et VLAN

**Statut :** 🟡 Partie A terminée (point d'accès TP-Link). Partie B (switch Cisco 2960 et VLAN) à venir.

## Objectif général
Étendre la connexion Internet au-delà du routeur grâce à un point d'accès (AP), puis séparer le réseau en trois services (**Direction, RH, Finance**) avec des VLAN créés sur un switch, et diffuser ces trois réseaux en Wi-Fi par l'AP.

## Matériel

| Équipement | Rôle |
|---|---|
| Routeur D-Link DIR-825M | Passerelle et serveur DHCP (`192.168.0.1`), déjà configuré aux projets 1 à 4 |
| Switch Cisco Catalyst 2960 PoE, 24 ports | Création des VLAN (partie B) |
| Point d'accès TP-Link EAP110 v2 | Diffusion du Wi-Fi 2,4 GHz |
| Injecteur PoE passif 24 V | Alimentation de l'AP par le câble réseau |
| PC Windows, câble console, PuTTY | Configuration |

## Schéma

![Schéma](images/00-schema.png)

La partie A relie le TP-Link au D-Link. La partie B insérera le switch et marquera trois VLAN vers l'AP.

## Plan

| Étape | Contenu | État |
|---|---|---|
| A | Identifier le matériel, alimenter et configurer l'AP, étendre le réseau | ✅ |
| B1 | Console du switch et audit de sa configuration | ⬜ |
| B2 | Création des VLAN 10 Direction, 20 RH, 30 Finance | ⬜ |
| B3 | Liaison switch vers D-Link, ports d'accès et trunk vers l'AP | ⬜ |
| B4 | Trois SSID liés aux VLAN, tests d'isolation | ⬜ |
| B5 | Accès Internet pour RH et Finance, selon le matériel | ⬜ |

---

# Partie A : le point d'accès TP-Link

## A1. Identification du matériel
### Switch Cisco Catalyst 2960

![Switch Cisco Catalyst 2960](images/01-switch-cisco-2960.jpg)

- **Ce que l'on voit :** La face avant d'un Catalyst 2960 série PoE, avec ses ports RJ45 et ses emplacements SFP.
- **Explication :** Ce switch crée les VLAN. Son PoE suit la norme 802.3af, différente du PoE passif 24 V.
- **À retenir :** Identifier le modèle avant de choisir le type d'alimentation.

### Injecteur PoE

![Injecteur PoE](images/02-injecteur-poe.jpg)

- **Ce que l'on voit :** Un boîtier noir alimenté par un adaptateur secteur, avec un câble réseau branché.
- **Explication :** L'injecteur envoie le courant 24 V et les données dans le même câble vers l'AP.
- **À retenir :** Il reste lié à cet AP : ne pas le remplacer par un autre type d'alimentation.

### Étiquette du TP-Link

![Étiquette du TP-Link](images/03-etiquette-tplink.jpg)

- **Ce que l'on voit :** L'étiquette sous l'AP : modèle EAP110 v2, alimentation 24 V 1 A, PoE passif. Les codes-barres, le numéro de série et l'adresse MAC sont masqués.
- **Explication :** Le PoE passif ne se négocie pas avec le switch : brancher cet AP directement sur un port PoE du Cisco n'est pas la méthode prévue.
- **À retenir :** Lire l'étiquette avant de brancher. Les identifiants d'usine y figurent : à changer.

### Le point d'accès EAP110

![Le point d'accès EAP110](images/04-tplink-eap110.jpg)

- **Ce que l'on voit :** Le dessus de l'AP, de type plafonnier, avec un voyant en façade.
- **Explication :** C'est un AP mono-bande 2,4 GHz, sans routage.
- **À retenir :** Il étend le réseau, il ne remplace pas le routeur.

### Le routeur D-Link

![Le routeur D-Link](images/05-routeur-dlink.jpg)

- **Ce que l'on voit :** Le DIR-825M sous tension, voyants allumés.
- **Explication :** C'est lui qui distribue les adresses IP et qui donne accès à Internet.
- **À retenir :** L'AP et le futur switch s'y raccordent.

## A2. Préparation de la console du switch
### Port COM de l'adaptateur console

![Port COM de l'adaptateur console](images/06-port-console-com3.png)

- **Ce que l'on voit :** Le Gestionnaire de périphériques : `USB-SERIAL CH340 (COM3)`, ainsi que deux ports Bluetooth.
- **Explication :** COM3 est le port à indiquer dans PuTTY (série, 9600 bauds) pour la partie B. Les ports Bluetooth sont à ignorer.
- **À retenir :** Vérifier le port COM avant d'ouvrir PuTTY.

## A3. Alimentation et câblage
### Injecteur et AP sous tension

![Injecteur et AP sous tension](images/07-injecteur-et-ap-allumes.jpg)

- **Ce que l'on voit :** Le voyant « Power Active » de l'injecteur est vert, et le voyant de l'AP est vert aussi.
- **Explication :** Le câble du réseau entre dans le port LAN de l'injecteur ; le port PoE alimente l'AP.
- **À retenir :** Deux voyants verts indiquent que l'AP est alimenté.

## A4. Retrouver l'AP sur le réseau
### L'AP détecté par le D-Link

![L'AP détecté par le D-Link](images/08-dlink-detecte-ap.png)

- **Ce que l'on voit :** Dans Home > Connected Clients, une ligne `EAP110…` en `192.168.0.100`, à côté du PC en `192.168.0.150`. Hostnames et adresses MAC masqués.
- **Explication :** Le DHCP du D-Link a donné une adresse à l'AP. Le PC et l'AP sont sur le même réseau.
- **À retenir :** Le D-Link est le meilleur endroit pour retrouver l'adresse d'un équipement.

### Problème rencontré : page inaccessible

L'interface de l'AP ne s'ouvrait pas. J'ai d'abord pensé à une panne, puis testé `192.168.0.254`.

```
ping -n 10 192.168.0.254
Reply from 192.168.0.150: Destination host unreachable.
```

« Destination host unreachable » venait de mon propre PC : personne n'a répondu à cette adresse. `.254` est l'**adresse de secours** de l'AP, utilisée seulement quand il ne reçoit pas d'adresse DHCP (pendant son redémarrage par exemple). Son adresse réelle était `.100` :

```
ping -n 5 192.168.0.100
Reply ... 5 reçus sur 5, 0 % de perte, 2 ms en moyenne

arp -a   (interface 192.168.0.150)
192.168.0.100    70-4f-57-xx-xx-xx    dynamic
```

`arp -a` a confirmé que l'adresse MAC de `192.168.0.100` commence comme celle de l'AP. **Cause :** erreur d'adresse, pas de panne. **Leçon :** ping, puis `arp -a`, avant de conclure à une défaillance matérielle.

## A5. Connexion à l'interface de l'AP
### Page de connexion

![Page de connexion](images/09-connexion-ap.png)

- **Ce que l'on voit :** La page `http://192.168.0.100` du TP-Link EAP110, avec le nom d'utilisateur et un mot de passe de 5 caractères masqués par des points.
- **Explication :** L'accès d'usine figure sur l'étiquette. Il doit être remplacé par un mot de passe fort dès la première connexion.
- **À retenir :** Ne jamais laisser les identifiants d'usine.

### Réglages IP de l'AP

![Réglages IP de l'AP](images/10-ap-reglages-ip.png)

- **Ce que l'on voit :** Mode Access Point, IP en Dynamic, adresse de secours `192.168.0.254` activée.
- **Explication :** L'AP reçoit son adresse du D-Link. La Fallback IP permet de le rejoindre s'il n'obtient pas d'adresse.
- **À retenir :** L'adresse de secours explique le `.254` observé plus haut.

## A6. Paramètres Wi-Fi
### Réglages radio

![Réglages radio](images/11-ap-reglages-radio.png)

- **Ce que l'on voit :** Radio 2,4 GHz activée, mode 802.11 b/g/n, largeur 20/40 MHz, canal Auto, puissance 19 dBm.
- **Explication :** Cet AP n'a qu'une radio 2,4 GHz. La largeur 20 MHz serait plus stable en milieu chargé.
- **À retenir :** Ces réglages sont ceux d'usine ; je les ajusterai plus tard.

### SSID avant modification

![SSID avant modification](images/12-ssid-avant.png)

- **Ce que l'on voit :** Un seul SSID d'usine (nom masqué), Wireless VLAN ID 0, Security Mode **None**, SSID Isolation désactivée.
- **Explication :** Le réseau était **ouvert** : toute personne à portée pouvait s'y connecter. La colonne « Wireless VLAN ID » montre que cet AP sait lier un VLAN à chaque SSID, ce qui sera utilisé en partie B.
- **À retenir :** Un réseau ouvert branché sur un LAN est un risque à corriger tout de suite.

## A7. Sécurisation du SSID
### SSID après modification

![SSID après modification](images/13-ssid-apres.png)

- **Ce que l'on voit :** Le SSID s'appelle `DIRECTION`, avec le mode **WPA-PSK**. Le VLAN ID reste à 0.
- **Explication :** Le réseau demande maintenant une clé (masquée). Le VLAN ID reste à 0 car le D-Link ne comprend pas les marquages VLAN ; ils seront activés avec le switch.
- **À retenir :** Sécuriser le réseau avant de l'ouvrir aux utilisateurs.

## A8. Test de l'extension
### Clients vus par le D-Link

![Clients vus par le D-Link](images/14-dlink-clients.png)

- **Ce que l'on voit :** Quatre clients : le PC (`.150`), l'AP (`.100`) et deux lignes en `.101` et `.102`. Hostnames et adresses MAC masqués.
- **Explication :** Le téléphone connecté à l'AP a reçu `192.168.0.102` du DHCP du D-Link. La ligne `.101` est probablement une ancienne connexion du même téléphone, avec une autre adresse MAC aléatoire (non vérifié).
- **À retenir :** Le routeur voit les appareils qui passent par l'AP.

### Téléphone connecté à DIRECTION

![Téléphone connecté à DIRECTION](images/15-telephone-connecte.jpg)

- **Ce que l'on voit :** Le téléphone affiche `DIRECTION` connecté, signal Excellent, 2,4 GHz, sécurité WPA/WPA2-Personal. L'adresse MAC aléatoire est masquée.
- **Explication :** L'AP étend bien le réseau du D-Link. Le « WPA/WPA2 » indique que l'AP accepte aussi l'ancien WPA : à passer en WPA2 seul plus tard.
- **À retenir :** Un téléphone moderne utilise une adresse MAC aléatoire : à prendre en compte si l'on filtre par MAC.

## Résultats de la partie A

| Test | Résultat |
|---|---|
| Ping `192.168.0.100` (AP) | 5/5, 0 % de pertes, 2 ms |
| AP vu par le D-Link | Oui, `192.168.0.100` |
| Téléphone connecté à `DIRECTION` | Oui, `192.168.0.102` |
| Réseau ouvert | Corrigé (WPA-PSK) |

## Limites et suite
- Le test d'accès Internet depuis le téléphone n'est pas documenté ici. Les pertes en amont du D-Link, déjà notées aux projets 1 et 4, restent possibles.
- L'AP n'a qu'une radio 2,4 GHz.
- Le Catalyst 2960 est un switch de niveau 2 : il crée les VLAN mais ne route pas entre eux. L'accès Internet pour RH et Finance dépendra d'un équipement qui route, à étudier en partie B.
- Prochaine étape : console du switch (PuTTY, COM3, 9600), puis création des VLAN 10, 20 et 30.

*Adresses MAC, numéro de série, noms d'appareils tiers et clés Wi-Fi sont masqués.*
