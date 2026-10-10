# Commandes

| Commande | Effet |
|---|---|
| `lumenize scan [--timeout N]` | cherche les lampes à portée et les enregistre |
| `lumenize devices` | liste les lampes connues |
| `lumenize rename <nom>` | donne un nom local à la lampe |
| `lumenize status` | luminosité, mode, programme ou manuel |
| `lumenize brightness 40` | passe en manuel à 40 % |
| `lumenize on [N]` | passe en manuel à N % (100 par défaut) |
| `lumenize off` | passe en manuel à 0 % (la lampe reste alimentée) |
| `lumenize auto on` / `auto off` | rend la main au programme interne / le suspend |
| `lumenize mode 3` | active le mode 3 (0 à 6) |
| `lumenize schedule` | affiche les programmes de tous les modes |
| `lumenize schedule 2` | affiche le programme du mode 2 |
| `lumenize schedule 2 06:00=0 11:00=100 …` | écrit le programme du mode 2 |
| `lumenize test` | impulsion pleine puissance (pour identifier une lampe) |
| `lumenize clock` | recale l'horloge interne sur celle du Mac |
| `lumenize calendar [--dry-run]` | applique le mode du jour, voir [[Semaine et week-end]] |
| `lumenize watch` | affiche les notifications de la lampe en direct |

## Options globales

| Option | Rôle |
|---|---|
| `--device <nom\|MAC>` | choisit une lampe déjà scannée (si vous en avez plusieurs) |
| `--address <uuid>` | se connecte directement par UUID CoreBluetooth |
| `--password 1234` | mot de passe de la lampe (défaut d'usine : `1234`) |
| `-v` | affiche les trames brutes envoyées et reçues |

Les options globales se placent avant la commande : `lumenize --device salon status`.
