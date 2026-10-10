# lumenize

**lumenize** pilote en Bluetooth les lampes de terrarium **Arcadia Reptile LumenIZE** (JungleDawn LED Bar, ProT5) depuis un Mac, en ligne de commande, sans l'application officielle.

```console
$ lumenize status
luminosité 0%  (brut 0)
pilotage   programme interne
mode       4 — Custom Mode 3
$ lumenize schedule 2 06:00=0 11:00=100 15:00=100 19:00=0
```

Le protocole a été retrouvé à partir de l'application Android, puis vérifié sur une JungleDawn LED Bar 18W.

## Pages

- [[Installation]] : prérequis, installation, premier scan
- [[Commandes]] : toutes les commandes avec des exemples
- [[Programmes horaires]] : modes, créneaux, aube et crépuscule
- [[Semaine et week-end]] : changer de cycle selon le jour
- [[Protocole BLE]] : format des trames, pour ceux qui veulent écrire leur propre client
- [[Dépannage]]
