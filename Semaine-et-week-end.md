# Semaine et week-end

**La lampe ne connaît pas les jours de la semaine.** Chaque mode est un cycle de 24 h répété tous les jours, et l'application officielle ne propose rien de plus.

lumenize contourne cette limite : on garde un cycle de semaine et un cycle de week-end dans deux modes, et `lumenize calendar` active le bon selon le jour.

```sh
lumenize schedule 2 09:00=0 11:30=100 17:30=100 20:00=0     # semaine
lumenize schedule 4 10:30=0 13:00=100 19:00=100 21:30=0     # week-end
lumenize calendar --dry-run     # dit ce qu'il ferait
lumenize calendar               # applique
```

## Réglages

`~/.config/lumenize/calendar.json` :

```json
{
  "enabled": true,
  "weekday_mode": 2,
  "weekend_mode": 4,
  "weekend_days": [5, 6]
}
```

`weekend_days` suit la convention Python : lundi = 0, dimanche = 6. Les passages sont notés dans `~/.config/lumenize/calendar.log`.

## Automatiser

`calendar` est **correctif** : il compare le mode actif au mode attendu et ne change que s'il le faut. On peut donc le lancer souvent sans risque, et un passage manqué se rattrape au suivant.

Avec launchd, une exécution toutes les heures suffit. Créez `~/Library/LaunchAgents/lumenize.calendar.plist` :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>lumenize.calendar</string>
  <key>ProgramArguments</key>
  <array>
    <string>/Users/VOUS/.local/bin/lumenize</string>
    <string>calendar</string>
  </array>
  <key>StartInterval</key><integer>3600</integer>
  <key>RunAtLoad</key><true/>
</dict>
</plist>
```

```sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/lumenize.calendar.plist
```

Le Mac doit être allumé et à portée Bluetooth de la lampe au moment du changement.
