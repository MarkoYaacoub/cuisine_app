# Hashi

*Asian home cooking, made simple.*

Application web pour iPad (et téléphone) qui sert à :

- choisir chaque semaine des recettes asiatiques saines (Viêt-Nam, Chine, Thaïlande, Japon, Corée) ;
- obtenir la liste de courses rangée par rayon, à cocher, ajuster et compléter ;
- cuisiner en mode recette, avec les quantités adaptées au nombre de portions.

En ligne : https://markoyaacoub.github.io/cuisine_app/

## Installer sur l'iPad

1. Ouvrir l'adresse ci-dessus dans Safari.
2. Toucher Partager, puis « Sur l'écran d'accueil ».

L'app s'ouvre alors en plein écran et fonctionne hors connexion.

## Données

La sélection, la liste de courses, les réglages et les recettes modifiées sont enregistrés sur l'appareil (stockage du navigateur). Rien n'est envoyé sur Internet. Chaque appareil garde sa propre liste : pour l'envoyer à quelqu'un, utiliser « Copier la liste » dans l'onglet Courses.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | L'application complète : recettes, illustrations au trait, interface |
| `manifest.webmanifest` | Nom, couleurs et icônes pour l'écran d'accueil |
| `sw.js` | Cache pour le fonctionnement hors connexion |
| `icon-*.png` | Icônes de l'app |

Les illustrations sont des dessins originaux générés par le code de `index.html`.
