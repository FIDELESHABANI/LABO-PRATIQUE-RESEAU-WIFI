# Projet 5 : Extension Wi-Fi, switch Cisco et VLAN

## Objectif
Étendre le réseau avec un point d'accès TP-Link EAP110 v2, créer trois VLAN sur un switch Cisco (10 DIRECTION, 20 RH, 30 FINANCE) et les diffuser en Wi-Fi (un SSID par VLAN).

## Matériel
| Équipement | Rôle | Remarque |
|---|---|---|
| D-Link DIR-825M (192.168.0.1) | Routeur, serveur DHCP | Ne gère pas les VLAN taggés |
| Cisco Catalyst 2960-24PC | Switch niveau 2 | Ne route pas entre VLAN. Équipement de formation partagé |
| TP-Link EAP110 v2 | Point d'accès 2,4 GHz | PoE passif 24 V via injecteur |

## Schéma
```
Internet (FAI) -> D-Link -> Fa0/1 [Switch] Fa0/3 -> PC
                                    Fa0/24 (trunk 1,10,20,30) -> injecteur -> AP (SSID DIRECTION / RH / FINANCE)
```

## Résultat en bref
| Objectif | État |
|---|---|
| VLAN 10, 20, 30 créés et sauvegardés | Réalisé |
| Trunk Fa0/24 actif, PoE du switch coupé sur ce port | Réalisé |
| AP joignable et Internet en Wi-Fi à travers le switch (VLAN 1) | Réalisé |
| 3 SSID, un par VLAN, trafic reçu dans le bon VLAN | Réalisé |
| DHCP et Internet **dans** les VLAN 10/20/30 | **Non réalisable avec ce matériel** |

## Limites et points non vérifiés (honnêteté)
- **Pas d'IP ni d'Internet dans les VLAN 10/20/30** : le D-Link ne gère pas les VLAN taggés et le 2960 ne route pas. Seul le tag et l'isolation ont été prouvés. Il faudrait un routeur compatible VLAN ou un switch L3.
- **VLAN 1 utilisé pour la gestion de l'AP** (trafic non étiqueté). Dans un vrai réseau, on prévoirait un VLAN de gestion dédié.
- Les MAC ont été comparées sur leurs **4 derniers caractères** seulement.
- Le test Wi-Fi du téléphone a été fait **sans avoir confirmé la coupure des données mobiles** : l'IP en 192.168.0.x prouve la connexion Wi-Fi, pas que 100 % du trafic vidéo l'a utilisée.
- **WPA2 vérifié uniquement sur DIRECTION** (fenêtre de détail). Pour RH et FINANCE, configuré mais non revérifié.
- Les mots de passe Wi-Fi ne sont pas publiés. Un mot de passe faible exposé pendant le travail a été remplacé.
- Pertes de paquets vers Internet (25 % mesurés sur 4 paquets) : **problème non résolu**, situé en amont (équipement du FAI, double NAT). Le réseau local reste à 0 %. Échantillon trop petit pour comparer avant/après.
- L'horloge du switch n'est pas synchronisée (pas de NTP).
- Les preuves côté switch et PC (commandes `show`, `ping`, `ipconfig`) sont fournies **en texte**, adresses MAC masquées, et non en captures d'écran.

---

## Étape 1 : État initial du switch

```
Switch#show vlan brief   (extrait)
1    default      Fa0/1 - Fa0/24, Gi0/1, Gi0/2
100  (VLAN d'un autre utilisateur)
110  (VLAN d'un autre utilisateur)
120  lab-1
130  lab-2
```
Modèle relevé : WS-C2960-24PC-S. Hostname d'origine : `Switch`.

- **Ce que l'on voit** : les VLAN 10, 20, 30 n'existent pas. Quatre VLAN d'un usage précédent sont présents et vides. Tous les ports sont dans le VLAN 1.
- **Explication** : le switch est partagé. On ne touche qu'à ce que l'on crée et on documente l'état de départ.
- **À retenir** : on observe avant de modifier.

## Étape 2 : Création des VLAN

```
configure terminal
hostname Main-Switch
vlan 10
 name DIRECTION
vlan 20
 name RH
vlan 30
 name FINANCE
end
```
- **Ce que l'on voit** : VLAN 10, 20, 30 en état `active`, sans port affecté.
- **Explication** : un VLAN existe dès qu'il est déclaré, mais il n'est utile que lorsqu'un port ou un trunk le transporte.
- **À retenir** : créer un VLAN ne suffit pas.

## Étape 3 : Trunk vers l'AP et protection PoE

```
interface FastEthernet0/24
 description VERS-AP-TPLINK-EAP110
 switchport trunk allowed vlan 1,10,20,30
 switchport mode trunk
 power inline never
```
- **Ce que l'on voit** : `show power inline fa0/24` indique `off` / 0.0 W. La configuration contient `power inline never`.
- **Explication** : l'EAP110 est alimenté par son injecteur 24 V passif. Le PoE 802.3af du switch est coupé pour ne jamais lui envoyer de courant.
- **À retenir** : on vérifie une protection avant de brancher.

Remarque de diagnostic : la première version du trunk (VLAN 10,20,30 seulement) aurait rendu l'AP injoignable, car sa gestion et son DHCP passent en trafic non étiqueté (VLAN 1). Le VLAN 1 a donc été ajouté à la liste. Une erreur de syntaxe (mot-clé `vlan` oublié) a été lue grâce au marqueur `^`.

## Étape 4 : Uplink et PC derrière le switch

- **Ce que l'on voit** : Fa0/1 (vers le D-Link) et Fa0/3 (PC) en `connected`, VLAN 1, 100 Mb/s full duplex, 0 erreur. Le PC garde sa réservation 192.168.0.150 obtenue du D-Link à travers le switch.
- **Explication** : la table MAC du switch montre l'adresse du PC sur Fa0/3 et celles du D-Link et de l'AP sur Fa0/1. Le chemin PC, switch, D-Link est prouvé.
- **À retenir** : on prouve un chemin en croisant la table MAC du switch et la MAC lue sur le PC.

Une hypothèse initiale fausse (« la MAC vue sur Fa0/1 est celle du D-Link ») a été corrigée par comparaison avec `arp -a` : le switch voyait à la fois le D-Link et l'AP.

## Étape 5 : Test Internet à travers le switch

- **Ce que l'on voit** : 192.168.18.1 à 0 % de perte. 8.8.8.8 et google.com à 25 % de perte (3 réponses sur 4). Le DNS fonctionne.
- **Explication** : les pertes commencent au-delà de 192.168.18.1, comme avant l'ajout du switch.
- **À retenir** : on lit un test par paliers (passerelle locale, amont, Internet). 4 paquets = échantillon très petit.

## Étape 6 : Branchement de l'AP sur Fa0/24

```
Fa0/24   VERS-AP-TPLINK-EAP connected  trunk  a-full a-100
Fa0/24   on   802.1q   trunking   Native vlan 1
Vlans allowed and active: 1,10,20,30 (tous en forwarding)
```
- **Ce que l'on voit** : le trunk est `trunking` et les 4 VLAN sont en forwarding Spanning Tree.
- **Explication** : le trunk n'apparaît dans `show interfaces trunk` qu'une fois le port actif.
- **À retenir** : trois niveaux de preuve distincts : lien physique, trunk actif, service fonctionnel.

Un `ping 192.168.0.254` a donné « Destination host unreachable » venant du PC lui-même (ARP sans réponse), donc pas de l'AP. L'AP avait reçu 192.168.0.100 du D-Link, et le ping vers cette adresse a réussi (4/4, 0 %).

- **Ce que l'on voit** : 4 réponses de 192.168.0.100, TTL=64.
- **Explication** : l'AP est joignable à travers le switch, sur le même réseau que le PC (aucun routeur traversé).
- **À retenir** : une entrée ARP est une trace, un ping réussi maintenant est une preuve.

## Étape 7 : Sécurité du SSID

![SSID DIRECTION au départ](images/01-ssid-initial.png)

- **Ce que l'on voit** : un seul SSID, DIRECTION, avec Wireless VLAN ID = 0 et portail captif activé.
- **Explication** : VLAN 0 signifie aucun tag : les clients sortent en VLAN 1. Le portail captif imposerait une page d'authentification.
- **À retenir** : on relève l'état de départ avant de corriger.

![Détail du SSID DIRECTION](images/02-ssid-direction-wpa2.png)

- **Ce que l'on voit** : version WPA2-PSK, chiffrement AES, portail captif désactivé.
- **Explication** : le portail était activé par défaut et aurait faussé les tests. WPA-PSK (WPA1) a été remplacé par WPA2.
- **À retenir** : un réglage activé par défaut peut perturber un test. Le mot de passe doit être masqué par un aplat noir (un flou ne suffit pas).

![Liste des SSID, portail désactivé](images/03-ssid-portail-desactive.png)

- **Ce que l'on voit** : Portal = Disable sur DIRECTION. VLAN ID toujours à 0.
- **Explication** : la colonne Security Mode affiche seulement « WPA-PSK » (la famille). La version WPA2 se prouve dans la fenêtre de détail ci-dessus.
- **À retenir** : un tableau récapitulatif ne prouve pas tous les réglages.

## Étape 8 : Test de référence Wi-Fi (SSID sans VLAN)

![Téléphone connecté à DIRECTION](images/04-wifi-telephone-direction.png)

- **Ce que l'on voit** : DIRECTION connecté, signal excellent, 2,4 GHz, sécurité affichée « WPA/WPA2-Personal ».
- **Explication** : l'EAP110 v2 ne diffuse qu'en 2,4 GHz. Le libellé du téléphone ne prouve pas la version WPA2 (voir étape 7).
- **À retenir** : un affichage client est un indice, pas une preuve de configuration.

![Adressage du téléphone](images/05-wifi-telephone-ip.png)

- **Ce que l'on voit** : le téléphone obtient 192.168.0.101, passerelle 192.168.0.1, DNS 192.168.0.1. Une vidéo se lit.
- **Explication** : l'adresse est dans la plage DHCP du D-Link. La table MAC du switch montre l'AP et le téléphone sur Fa0/24, en VLAN 1.
- **À retenir** : IP du client + table MAC du switch = preuve croisée. Limite : données mobiles non confirmées coupées.

```
  1    (MAC AP)         DYNAMIC   Fa0/24
  1    (MAC téléphone)  DYNAMIC   Fa0/24
```

## Étape 9 : SSID DIRECTION en VLAN 10

```
  1    (MAC AP)         DYNAMIC   Fa0/24
 10    (MAC téléphone)  DYNAMIC   Fa0/24
```
![DIRECTION en VLAN 10](images/06-ssid-direction-vlan10.png)

- **Ce que l'on voit** : Wireless VLAN ID = 10. La MAC du téléphone passe du VLAN 1 au **VLAN 10**. Le téléphone reste déconnecté.
- **Explication** : l'AP étiquette le trafic en VLAN 10 et le switch le reçoit dans le bon VLAN. Le D-Link ne comprend pas ce tag : pas de DHCP, donc pas d'IP.
- **À retenir** : l'isolation est prouvée, la connectivité Internet dans le VLAN ne l'est pas (limite matérielle).

![Téléphone déconnecté en VLAN 10](images/07-telephone-deconnecte-vlan10.png)

- **Ce que l'on voit** : DIRECTION en état « Disconnected » après le passage en VLAN 10.
- **Explication** : le téléphone n'obtient pas d'adresse, car le D-Link ne comprend pas le VLAN 10. C'est le comportement attendu avec ce matériel.
- **À retenir** : « déconnecté » ici n'est pas une panne, c'est la limite documentée.

## Étape 10 : SSID RH (VLAN 20) et FINANCE (VLAN 30)

```
  1    (MAC AP)         DYNAMIC   Fa0/24
 20    (MAC client)     DYNAMIC   Fa0/24
 30    (MAC client)     DYNAMIC   Fa0/24
```
![Trois SSID](images/08-trois-ssid.png)

- **Ce que l'on voit** : DIRECTION (10), RH (20), FINANCE (30), portail et isolation désactivés. Le switch apprend une MAC en VLAN 20 et une en VLAN 30.
- **Explication** : les deux MAC diffèrent, car Android génère une MAC aléatoire par SSID. Leur appartenance au téléphone n'a pas été vérifiée.
- **À retenir** : les trois VLAN sont diffusés en Wi-Fi et reçus séparément par le switch.

## Étape 11 : Sauvegarde et état final

`write memory` : `[OK]`. Relecture : `show startup-config | include allowed vlan` renvoie `switchport trunk allowed vlan 1,10,20,30`.

- **Ce que l'on voit** : VLAN 10, 20, 30 actifs. Fa0/24 n'est plus listé dans le VLAN 1.
- **Explication** : un port trunk n'apparaît pas dans `show vlan brief`.
- **À retenir** : une sauvegarde se vérifie dans la startup-config.

## Compétences démontrées
VLAN, trunk 802.1Q, VLAN natif, PoE passif vs 802.3af, SSID multiples taggés, lecture de la table MAC, diagnostic par tests successifs, documentation honnête des limites.

## À masquer avant publication
Adresses MAC (PC, D-Link, AP, téléphone, switch), IPv6 du téléphone, mots de passe Wi-Fi, noms de VLAN d'un autre utilisateur, nom du PC (`ipconfig /all`), cartes VMware. Ne mettre aucune sauvegarde de configuration dans le dépôt.
