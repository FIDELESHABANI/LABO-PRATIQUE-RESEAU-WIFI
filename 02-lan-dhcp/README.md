# Projet 2 : LAN et DHCP sur D-Link DIR-825M

**Statut :** ✅ Terminé

## Objectif
Lire la configuration LAN, sauvegarder le routeur, puis réserver une adresse IP à un PC par DHCP et le vérifier.

## Matériel
Routeur D-Link DIR-825M (A1, firmware 1.1.7) et PC Windows relié en Ethernet.

## 1. Réglages observés

![Page WAN](images/01-page-wan.png)
![Page LAN](images/02-page-lan.png)

| Réglage | Valeur |
|---|---|
| WAN | IP dynamique (DHCP), MTU 1500 |
| Adresse LAN | `192.168.0.1` / `255.255.255.0` |
| Serveur DHCP | actif |
| Plage DHCP | `192.168.0.100` à `192.168.0.200` |
| Durée du bail | 1440 minutes (24 h) |
| Nom de domaine | `dlinkrouter.local` |

## 2. Sauvegarde avant modification
Menu **Management > System Settings > System > Save Settings to File**. Le fichier est conservé hors du dépôt, car il peut contenir des informations sensibles.

![Sauvegarde](images/03-sauvegarde.png)

## 3. Réservation DHCP
Menu **Settings > LAN > Set Static DHCP**.

![Liste vide](images/04-reservation-vide.png)

### Problème rencontré
J'ai d'abord tenté de réserver `192.168.0.50`. Le routeur l'a refusée.

![Tentative avec .50](images/05-tentative-50.png)
![Erreur](images/06-erreur-plage.png)

**Cause :** sur ce modèle et ce firmware, l'adresse réservée doit se trouver dans la plage DHCP.
**Solution :** utiliser `192.168.0.150`.

![Message](images/07-confirmation.png)
![Réservation enregistrée](images/08-liste-reservation.png)

## 4. Test

```
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
ipconfig
```

Résultat (carte Ethernet) :

```
Connection-specific DNS Suffix  : dlinkrouter.local
IPv4 Address                    : 192.168.0.150
Subnet Mask                     : 255.255.255.0
Default Gateway                 : 192.168.0.1
```

✅ Le PC est passé de `192.168.0.100` à `192.168.0.150` : la réservation fonctionne.

## Ce que j'ai retenu
- Une réservation DHCP associe une adresse IP à une adresse MAC.
- Elle se règle sur le routeur ; le PC reste en configuration automatique.
- Il faut sauvegarder avant de modifier et tester après.

*Les adresses MAC sont masquées.*
