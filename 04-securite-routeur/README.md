# Projet 4 : sécurité du routeur D-Link DIR-825M

**Statut :** 🟡 Réalisé en grande partie. Fuseau horaire, firmware et sauvegarde finale à terminer.

## 1. Mot de passe administrateur
Mot de passe changé, puis reconnexion réussie.
![Administrateur](images/01-mot-de-passe-admin.png)

## 2. WPS désactivé sur les deux bandes
![WPS 2,4 GHz](images/02-wps-24ghz.png)
![WPS 5 GHz](images/03-wps-5ghz.png)

## 3. Filtrage MAC (2,4 GHz)
- **Deny Listed :** le téléphone n'a plus pu rejoindre le 2,4 GHz et a basculé en 5 GHz. Connexion rétablie après suppression de la règle.
- **Allow Listed :** seule la carte Wi-Fi du PC inscrite. Le téléphone n'a pas obtenu Internet ; test non concluant à confirmer.

![Blocage](images/04-acl-blocage.png)
![Autorisation](images/05-acl-autorisation.png)

Limite : une adresse MAC peut être imitée ; ce filtre ne remplace pas WPA2/WPA3.

## 4. Pare-feu
UPnP désactivé. DMZ et accès web depuis le WAN désactivés.
![UPnP](images/06-upnp-desactive.png)

## 5. Protection DoS
![DoS activé](images/07-dos-active.png)
![Protections](images/08-dos-protections.png)

| Protection | Explication au client |
|---|---|
| ICMP Smurf | Bloque une avalanche de réponses ping détournées |
| IP Land | Bloque un paquet dont la source imite la destination |
| IP TearDrop | Bloque des fragments de paquets malformés |
| PingOfDeath | Bloque un ping de taille anormale |

C'est une couche supplémentaire : elle n'arrête pas une saturation massive et ne remplace ni les mises à jour ni un antivirus. Aucune attaque n'a été simulée.

## 6. Journal système
Journal local activé.
![Journal](images/09-journal.png)

## Tests
| Destination (en câble) | Pertes |
|---|---|
| 192.168.0.1 | 0 % (20/20) |
| 192.168.18.1 | 0 % (20/20) |
| google.com | 50 % (2/4), problème probablement en amont, non résolu |

## À terminer
- Régler le fuseau sur GMT+03:00
- Vérifier le firmware
- Faire une nouvelle sauvegarde, hors du dépôt

*Adresses MAC et code PIN masqués.*
