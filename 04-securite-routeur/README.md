# Projet 4 : sécurité du routeur D-Link DIR-825M

**Statut :** ✅ Terminé, avec les limites indiquées en fin de page.

## Objectif
Protéger l'administration du routeur et le réseau Wi-Fi, vérifier le pare-feu, activer les traces et sauvegarder la configuration.

## Matériel
D-Link DIR-825M (matériel A1, firmware 1.1.7), un PC Windows et un téléphone.

## 1. Mot de passe administrateur
Menu **Management > System Settings > Administrator**. J'ai changé le mot de passe, puis je me suis déconnecté et reconnecté avec succès.

### Page de changement du mot de passe

![Page de changement du mot de passe](images/01-mot-de-passe-admin.png)

- **Ce que l'on voit :** Deux champs vides : nouveau mot de passe et confirmation.
- **Explication :** Ce mot de passe protège les réglages du routeur. Il doit être différent de la clé Wi-Fi.
- **À retenir :** La page avertit que des identifiants vides désactivent la protection.

## 2. Désactivation du WPS
Le WPS connecte un appareil sans saisir la clé, par bouton ou code PIN. Le PIN est vulnérable aux essais répétés. Je l'ai désactivé sur les deux bandes (menu **Settings > 2.4G WiFi / 5G WiFi > WPS**).

### WPS désactivé en 2,4 GHz

![WPS désactivé en 2,4 GHz](images/02-wps-24ghz.png)

- **Ce que l'on voit :** La case Disable WPS est cochée et les boutons de jumelage sont grisés. Le PIN est masqué.
- **Explication :** L'association par WPS n'est plus proposée sur cette bande.
- **À retenir :** La connexion avec la clé Wi-Fi reste la méthode normale.

### WPS désactivé en 5 GHz

![WPS désactivé en 5 GHz](images/03-wps-5ghz.png)

- **Ce que l'on voit :** Le même réglage sur la page 5 GHz.
- **Explication :** Chaque bande possède son propre réglage.
- **À retenir :** Il faut contrôler les deux.

## 3. Filtrage par adresse MAC (ACL)
Une adresse MAC identifie une carte réseau. Le routeur peut refuser les appareils listés (**Deny Listed**) ou n'admettre qu'eux (**Allow Listed**). J'ai testé en 2,4 GHz.

### Blocage d'un téléphone

![Blocage d'un téléphone](images/04-acl-blocage.png)

- **Ce que l'on voit :** Mode Deny Listed et un appareil dans la liste (masqué).
- **Explication :** Le téléphone restait en tentative de connexion en 2,4 GHz et a basculé en 5 GHz. Après suppression de la règle, il s'est reconnecté.
- **À retenir :** Pour bloquer un appareil, il faut couvrir les deux bandes.

### Autorisation d'un seul appareil

![Autorisation d'un seul appareil](images/05-acl-autorisation.png)

- **Ce que l'on voit :** Mode Allow Listed avec la seule carte Wi-Fi du PC.
- **Explication :** Le téléphone affichait « Connected to device. Can't provide internet ». Ce résultat n'est pas un refus net, et le PC n'a pas été testé dans ce mode : test non concluant.
- **À retenir :** Il faut tester un appareil autorisé et un appareil refusé.

### Retour à l'état normal

![Retour à l'état normal](images/10-acl-desactive.png)

- **Ce que l'on voit :** Mode Disable et liste vide.
- **Explication :** Le filtrage 2,4 GHz a été retiré après les essais.
- **À retenir :** Un exercice se termine par la remise en état.

## 4. Pare-feu
Menu **Features > Firewall > Advanced**.

### UPnP désactivé

![UPnP désactivé](images/06-upnp-desactive.png)

- **Ce que l'on voit :** DMZ, UPnP, accès depuis le WAN et SNMP décochés ; les trois options VPN pass through restent cochées.
- **Explication :** L'UPnP permet à des appareils d'ouvrir des ports automatiquement. La DMZ exposerait un appareil vers le côté WAN.
- **À retenir :** Désactiver les fonctions inutiles après avoir vérifié les besoins.

## 5. Protection contre le déni de service (DoS)
Une attaque DoS cherche à rendre un service indisponible. J'ai activé quatre filtres sans seuil, et laissé les protections « Flood » désactivées pour ne pas bloquer du trafic normal avec des seuils mal choisis.

### Activation de la protection

![Activation de la protection](images/07-dos-active.png)

- **Ce que l'on voit :** Enable DoS Prevention est coché, les lignes Flood ne le sont pas.
- **Explication :** La fonction générale est active.
- **À retenir :** Les seuils demandent une étude du trafic.

### Protections choisies

![Protections choisies](images/08-dos-protections.png)

- **Ce que l'on voit :** ICMP Smurf, IP Land, IP TearDrop et PingOfDeath sont cochés.
- **Explication :** Ils visent des formes de trafic anormal, décrites ci-dessous.
- **À retenir :** Aucune attaque n'a été simulée.

| Protection | Explication au client |
|---|---|
| ICMP Smurf | Une avalanche de réponses ping est détournée vers une victime |
| IP Land | Un paquet imite la destination comme source |
| IP TearDrop | Des fragments de paquets sont impossibles à réassembler |
| PingOfDeath | Un ping dépasse la taille permise |

Cette couche n'arrête pas une saturation massive de la liaison et ne remplace ni les mises à jour ni un antivirus.

## 6. Journal système
Menu **Management > System Log**.

### Journal local activé

![Journal local activé](images/09-journal.png)

- **Ce que l'on voit :** Des lignes datées montrant l'analyse des canaux 5 GHz et la mention « Found clean channel ».
- **Explication :** Le routeur choisit un canal et enregistre cette activité. Les horodatages étaient décalés d'environ une heure.
- **À retenir :** Un journal sert à reconstituer un incident ; son heure doit être juste.

## 7. Correction de l'heure
Menu **Management > Time**.

### Avant : fuseau GMT+02:00

![Avant : fuseau GMT+02:00](images/11-heure-avant.png)

- **Ce que l'on voit :** Fuseau GMT+02:00 avec synchronisation NTP activée.
- **Explication :** Le fuseau ne correspondait pas à Kampala (UTC+3), cause probable du décalage du journal.
- **À retenir :** Le NTP règle l'heure automatiquement, mais dépend du bon fuseau.

### Essai intermédiaire : GMT+03:30

![Essai intermédiaire : GMT+03:30](images/12-heure-essai.png)

- **Ce que l'on voit :** Une entrée GMT+03:30 citant le Kenya, avec une heure de 15:22.
- **Explication :** Le libellé prête à confusion et l'heure restait fausse.
- **À retenir :** Vérifier la valeur du décalage, pas seulement le nom du pays.

### Après : GMT+03:00

![Après : GMT+03:00](images/13-heure-corrigee.png)

- **Ce que l'on voit :** Fuseau GMT+03:00 incluant l'Ouganda, heure 16:29.
- **Explication :** L'heure correspond à l'heure locale.
- **À retenir :** Les prochains événements seront correctement datés.

## 8. Sauvegarde finale
La configuration a été exportée par **System Settings > System > Save** et conservée sur le PC, hors du dépôt, car elle peut contenir des informations sensibles.

## Tests réseau après les changements (en câble)

| Destination | Reçus | Pertes | Signification |
|---|---|---|---|
| 192.168.0.1 | 20/20 | 0 % | Liaison avec le routeur correcte |
| 192.168.18.1 | 20/20 | 0 % | Liaison avec l'équipement amont correcte |
| google.com | 2/4 | 50 % | Pertes au-delà du réseau local, probablement en amont |

## Limites et suites
- Les pertes vers Internet ne sont pas résolues.
- Le mode Allow Listed reste à retester.
- Le firmware relevé est 1.1.7 ; aucune mise à jour n'a été effectuée.
- Le filtrage MAC est contournable et ne remplace pas WPA2/WPA3.

*Adresses MAC et code PIN masqués.*
