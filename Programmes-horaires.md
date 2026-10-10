# Programmes horaires

La lampe garde ses programmes **dans sa mémoire interne** et suit son horloge (sauvegardée par une pile CR1220). Le Mac n'a pas besoin de rester allumé.

## Les 7 modes

| Mode | Nom | Modifiable |
|---|---|---|
| 0 | Light Cycle 1 | non, câblé dans le firmware |
| 1 | Light Cycle 2 | non, câblé dans le firmware |
| 2 à 6 | Custom Mode 1 à 5 | oui |

## Écrire un programme

Un programme est une liste de créneaux `HH:MM=%`. Entre deux créneaux, la lampe fait une **transition linéaire** : c'est ce qui crée l'aube et le crépuscule.

```sh
lumenize schedule 2 06:00=0 11:00=100 15:00=100 19:00=0
```

Ici, la lampe monte de 0 à 100 % entre 6 h et 11 h, reste à 100 % jusqu'à 15 h, puis redescend jusqu'à 19 h.

Commencez et terminez toujours par un créneau à 0 %, sinon la lampe reste allumée la nuit.

Écrire un programme **active** ce mode. lumenize remet ensuite le mode qui était actif, comme le fait l'application officielle.

## Luminosité : seulement 57 niveaux réels

L'échelle 1-100 % est convertie en 45-100 % avant l'envoi (0 reste 0) : en dessous de 45, le driver LED ne démarre pas correctement. Plusieurs valeurs affichées tombent donc sur le même niveau réel, et la valeur relue peut différer de 1 % de celle que vous avez demandée.

## Horloge

L'horloge interne dérive d'environ 2 minutes par mois. Lancez `lumenize clock` de temps en temps (ou automatisez-le).
