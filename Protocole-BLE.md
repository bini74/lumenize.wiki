# Protocole BLE

Retrouvé à partir de l'application Android `com.qh.app.arcadia` 1.1.4, puis vérifié sur une JungleDawn LED Bar 18W (`RARLJ1`). Utile si vous voulez écrire votre propre client (ESP32, Home Assistant…).

## Découverte

- La lampe **n'annonce aucun service UUID**. Son advertising ne contient que des *manufacturer data* : company ID `0x5148`, suivi de son adresse MAC en clair.
- Nom annoncé : `Arcadia1`, identique pour toutes les lampes du même modèle. Pour les distinguer, utilisez la MAC lue dans les manufacturer data.
- **Ne filtrez pas le scan sur `FFF0`** : ce service n'apparaît qu'une fois connecté.
- Dès qu'un appareil est connecté, la lampe arrête d'émettre son advertising.

## GATT

| UUID | Propriété | Rôle |
|---|---|---|
| `0000fff0-0000-1000-8000-00805f9b34fb` | service | |
| `0000fff2-…` | write without response | commandes |
| `0000fff1-…` | notify | réponses et état |

Négociez un MTU de 200 octets : l'écriture d'un programme fait 152 octets.

## Format des trames

Trames de 16 octets (152 pour un programme) :

```
octet[0]   famille
octet[1]   opération : 0x0F requête de l'hôte, 0xF0/0xF1/0xF2 ordres, 0xF0 en réponse
octet[-1]  famille << 4
```

| Trame | Sens | Rôle |
|---|---|---|
| `01 0F` année(2) jour_sem mois jour h m s | → | règle l'horloge |
| `01 F0` | ← | la lampe demande l'heure |
| `02 0F` | → | demande l'état |
| `02 F0 <auto> <lum> <mode>` | ← | état |
| `02 F1 <auto> <lum> <mode>` | → | luminosité / bascule auto-manuel |
| `03 0F <mode>` | → | demande le programme d'un mode |
| `03 F0 <mode> <n>` + n×(h\|0x80, m, %) | ← | programme |
| `03 F1 <mode> <n>` + 48×(h\|0x80, m, %) + `0F <idx> 00 30` | → | écrit un programme (152 o) |
| `04 F0` / `04 0F` | → | pleine puissance : appui / relâché |
| `05 F0 00 p p p p` | → | connexion avec le mot de passe (`1234` par défaut) |
| `05 F0 <ok> p p p p <protégé>` | ← | réponse de connexion |
| `06 F1 00 p p p p 01` | → | change le mot de passe |
| `06 F2 00 …… <on>` | → | active/désactive la protection |

Le mot de passe est envoyé chiffre par chiffre : `1234` → `01 02 03 04`.

## Pièges

- **Renvoyez toujours le mode** dans `02 F1` : avec 0, la lampe bascule sur le mode 0. L'intégration Home Assistant existante a ce défaut.
- **Écrire un programme active ce mode** : il faut restaurer le mode voulu ensuite.
- **Gamma** : la luminosité affichée 1-100 est convertie en 45-100 à l'envoi (0 reste 0), ce qui ne donne que 57 niveaux réels. L'invariant à tester est `toWire(fromWire(w)) == w`, pas l'inverse.
- Les **modes 0 et 1** ne répondent pas aux lectures de programme.
- Il n'existe **pas d'extinction** : « éteindre » revient à mettre la luminosité à 0.
- **Le nom de la lampe n'est pas modifiable** : le « renommage » de l'application officielle est purement local au téléphone.
- Les octets 5 à 14 de `02 F0` ne sont pas identifiés. Juste après un réglage d'horloge, ils recopient la dernière trame envoyée.
- La lampe ne distingue pas les jours de la semaine : aucun champ de jour dans les programmes (voir [[Semaine et week-end]]).
