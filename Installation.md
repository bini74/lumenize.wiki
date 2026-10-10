# Installation

## Prérequis

- un Mac avec Bluetooth
- Python 3.10 ou plus récent

## Installer

```sh
git clone https://github.com/bini74/lumenize.git
cd lumenize
./install.sh
```

Le script crée un environnement virtuel (`.venv`), y installe [bleak](https://github.com/hbldh/bleak) et ajoute la commande `~/.local/bin/lumenize`. Vérifiez que `~/.local/bin` est dans votre `PATH`.

## Premier lancement

1. **Fermez l'application LumenIZE sur votre téléphone.** Tant qu'elle est connectée, la lampe n'est visible par aucun autre appareil.
2. Lancez :
   ```sh
   lumenize scan
   ```
   macOS demande l'autorisation Bluetooth pour votre terminal : acceptez.
3. Les lampes trouvées sont enregistrées dans `~/.config/lumenize/devices.json`. Donnez-leur un nom :
   ```sh
   lumenize rename terrarium
   ```
4. Testez :
   ```sh
   lumenize status
   lumenize test      # la lampe descend à 0 % puis remonte : c'est bien elle
   ```
