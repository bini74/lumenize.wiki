# Dépannage

**`scan` ne trouve rien.**
- Fermez complètement l'application LumenIZE du téléphone, voire coupez son Bluetooth : une lampe connectée est invisible.
- Rapprochez le Mac (portée utile de quelques mètres).
- Vérifiez que le terminal a l'autorisation Bluetooth : Réglages Système → Confidentialité et sécurité → Bluetooth.

**La lampe repasse sur le mauvais mode.**
Un autre client (application, Home Assistant) a peut-être envoyé une trame `02 F1` sans le mode. Voir [[Protocole BLE]].

**Les horaires sont décalés de quelques minutes.**
L'horloge interne dérive : `lumenize clock`.

**Les horaires sont complètement faux après une coupure.**
La pile CR1220 interne est sans doute vide.

**Mot de passe refusé.**
Utilisez `--password` avec les 4 chiffres configurés. Pour une réinitialisation d'usine : lampe allumée, coupez 3 s puis rallumez 1 s, trois fois de suite. Attention, cela réinitialise aussi toutes les lampes chaînées.

**Voir ce qui passe réellement.**
`lumenize -v status` affiche les trames brutes ; `lumenize watch` écoute les notifications.
