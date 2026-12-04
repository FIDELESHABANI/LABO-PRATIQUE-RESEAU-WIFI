# Projet 1 : routeur D-Link, accès à l'interface et état de la connexion

**Statut :** ✅ Partie « accès et état » réalisée. ⚠️ Pertes de paquets vers Internet non résolues.

## Objectif
Accéder à l'interface d'administration, lire l'état du réseau et diagnostiquer la connexion Internet.

## Matériel
- Routeur D-Link DIR-825M (matériel A1, firmware 1.1.7)
- Switch Cisco Catalyst 2960 PoE (présent au départ)
- PC portable HP sous Windows
- Accès Internet : FAI SAVANA

## Topologie
![Topologie](images/00-topologie.png)

| Façade | Ports |
|---|---|
| ![Façade](images/01-routeur-facade.jpg) | ![Ports](images/02-routeur-ports.jpg) |

![Switch Cisco 2960](images/03-switch-cisco-2960.jpg)

## Problème 1 : interface inaccessible
![Page inaccessible](images/04-page-inaccessible.jpg)

- **Constat :** après une première tentative (switch sur la table), j'ai relié le PC directement au routeur. `ipconfig` affichait `169.254.205.52`, sans passerelle (APIPA : aucune réponse DHCP).
- **Action :** vérification du câblage direct, puis renouvellement de l'adresse (`ipconfig /renew "Ethernet"`).
- **Résultat :** adresse `192.168.0.100`, passerelle `192.168.0.1`. La cause exacte n'a pas été isolée.

## Accès à l'interface
![Connexion](images/05-page-connexion.png)
![Assistant](images/06-assistant.png)

## État de la connexion
Client DHCP, connecté, adresse WAN privée `192.168.18.39`, passerelle et DNS `192.168.18.1` (double NAT très probable).

![État Internet](images/07-etat-internet.png)

## Clients connectés
![Clients](images/08-clients-connectes.png)

## Problème 2 : pertes de paquets

| Test | Montage | Reçus / envoyés | Pertes | Latence moyenne |
|---|---|---|---|---|
| `192.168.0.1` | via D-Link | 20 / 20 | 0 % | < 1 ms |
| `192.168.18.1` | via D-Link | 20 / 20 | 0 % | < 1 ms |
| `8.8.8.8` | via D-Link | 13 / 20 | 35 % | 22 ms |
| `8.8.8.8` | PC branché directement à l'amont | 0 / 10 | 100 % | aucune réponse |

**Conclusion provisoire :** le problème se reproduit sans le D-Link ; il se situe probablement en amont. L'équipement SAVANA n'a pas été examiné, faute d'autorisation. À signaler à la personne autorisée.

## Ce que j'ai retenu
- Une adresse `169.254.x.x` indique que le PC n'a pas obtenu d'adresse par DHCP.
- La passerelle par défaut donne l'adresse de l'interface du routeur.
- Tester de proche en proche permet de localiser une panne.
- Respecter les limites de mon autorisation fait partie du métier.

*Les adresses MAC sont masquées.*
