# LanFlip

LanFlip est un outil pour Windows. Il lit et règle la configuration réseau, teste la latence et diagnostique les ports.

**Version 0.2.0 (bêta).** L'application n'a pas encore été vérifiée sur un vrai Windows. Signalez tout problème. La version 0.2.0 vérifie les mises à jour et s'installe après un clic. La version 0.1.0 n'a pas cette fonction : installez 0.2.0 une fois à la main.

## Ce que fait LanFlip

- **Configuration IP** : lit les interfaces, passe en DHCP ou en adresse fixe, avec sauvegarde et retour arrière.
- **Tests ping** : plusieurs cibles à la fois, annulation, historique des tests.
- **Diagnostic** : test de port, plusieurs ports d'un coup, résolution DNS, retour arrière vers la dernière configuration sauvegardée.
- **Apparence et réglages** : thème clair ou sombre, taille de police, opacité, export et import des réglages.

## Aperçu

![Page Tests ping, thème clair](assets/tests-ping.png)

![Page Configuration IP, thème sombre](assets/configuration-ip-sombre.png)

![Page Diagnostic, thème clair](assets/diagnostic.png)

Captures réalisées sous Linux avec des données d'exemple. Le rendu sous Windows peut différer.

## Installation

1. Téléchargez `lanflip.exe` dans la dernière Release.
2. Vérifiez l'empreinte SHA-256 avant de lancer le fichier. Elle figure dans `SHA256SUMS.txt` de la Release.

```powershell
Get-FileHash .\lanflip.exe -Algorithm SHA256
```

3. Lancez `lanflip.exe`. Certaines actions demandent des droits d'administrateur (changement d'adresse IP).

Modifier la configuration réseau comporte des risques. Gardez un accès de secours.

## Données locales

Les fichiers sont dans `%APPDATA%\NetConfig` (ancien nom du projet) :

| Fichier | Contenu |
|---|---|
| `settings.json` | Réglages |
| `profiles.json` | Profils IP |
| `targets.json` | Cibles des tests ping |
| `historique.csv` | Historique des tests |

## Licence

LanFlip est gratuit. Le contrat de licence complet est dans le fichier `LICENSE`.
Vous pouvez l'utiliser sans frais. Vous ne pouvez pas le redistribuer, le vendre ni le modifier par rétro-ingénierie.
Le code source n'est pas publié.

## Composants tiers

LanFlip utilise des composants libres, chacun sous sa propre licence. Voir `THIRD-PARTY-NOTICES.txt`.

L'interface utilise **Slint** (https://slint.dev) sous la licence Slint Royalty-free 2.0.
