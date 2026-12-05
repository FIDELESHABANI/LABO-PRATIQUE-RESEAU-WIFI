# Projet 3 : Wi-Fi 2,4 GHz et 5 GHz sur D-Link DIR-825M

**Statut :** ✅ Configuration réalisée. Comparaison de performances 5 GHz à compléter.

## Objectif
Personnaliser et sécuriser les deux réseaux sans fil, tester la connexion et savoir conseiller la bonne bande.

## 2,4 GHz ou 5 GHz ?

| Critère | 2,4 GHz | 5 GHz |
|---|---|---|
| Portée | Plus grande | Plus courte |
| Murs et obstacles | Traverse mieux | Traverse moins bien |
| Débit | Plus faible | Plus élevé |
| Interférences | Souvent nombreuses (voisins, Bluetooth, micro-ondes) | Généralement moins |
| Canaux sans chevauchement | Peu (1, 6, 11) | Beaucoup plus |

### Conseil au client
Activer les deux bandes et privilégier le 5 GHz quand le signal est bon.

| Besoin | Bande conseillée |
|---|---|
| Visioconférence, streaming, gros fichiers, près du routeur | 5 GHz |
| Appareil éloigné ou derrière plusieurs murs | 2,4 GHz |
| Anciens appareils et objets connectés | 2,4 GHz |
| Grande surface avec zones faibles | Points d'accès supplémentaires |

## Configuration 2,4 GHz
Réglages observés : B+G+N, mode AP, largeur 20 MHz, canal automatique.

![Réglages 2,4 GHz](images/01-24ghz-reglages.png)

Sécurité : WPA2/WPA3 mixte, clé pré-partagée, AES. Le SSID est devenu `WIFI-FIDELE` et la clé d'usine a été remplacée.

![Sécurité 2,4 GHz](images/02-24ghz-securite.png)
![Enregistrement](images/03-enregistrement.png)
![Connexion 2,4 GHz](images/04-24ghz-connexion.png)

### Test en 2,4 GHz
`ipconfig` : carte Wi-Fi en `192.168.0.100`, passerelle `192.168.0.1`.

`ping -n 20 192.168.0.1` : 20/20 reçus, **0 % de pertes**, latence de 4 à 88 ms, **moyenne 21 ms**.

## Configuration 5 GHz
Réglages observés avant modification : A+N+AC, largeur 80 MHz, canal Auto (DFS).

![Réglages 5 GHz](images/05-5ghz-reglages.png)
![Sécurité 5 GHz](images/06-5ghz-securite.png)

Le SSID est devenu `WIFI-FIDELE-5G`, avec une clé personnalisée.

![Connecté en 5 GHz](images/07-5ghz-connecte.png)

✅ PC connecté au réseau 5 GHz, avec lecture d'une page vidéo en ligne.

## Ce que j'ai retenu
- Chaque bande a son propre SSID et ses propres réglages de sécurité.
- Une clé d'usine doit être remplacée.
- La carte Wi-Fi et la carte Ethernet ont des adresses MAC différentes : la réservation DHCP de l'une ne s'applique pas à l'autre.
- Le Wi-Fi a une latence plus élevée et plus variable que le câble.

## À améliorer
- Régler le pays du routeur selon le lieu réel d'installation.
- Mesurer le ping en 5 GHz et comparer au même emplacement.

*Les clés Wi-Fi, les noms d'usine liés à l'adresse MAC et les réseaux voisins sont masqués ou recadrés.*
