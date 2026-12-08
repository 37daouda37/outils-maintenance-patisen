# outils-maintenance-patisen

Outils simples de maintenance industrielle, utilisables sur smartphone.

## Calculateur MTBF · MTTR · Disponibilité (`index.html`)

Saisir :
- le temps d'ouverture (h),
- le nombre de pannes,
- le temps total d'arrêt pour panne (h ou min).

Le calculateur affiche :
- **Disponibilité** = temps de fonctionnement / temps d'ouverture = MTBF / (MTBF + MTTR)
- **MTBF** = temps de fonctionnement / nombre de pannes
- **MTTR** = temps d'arrêt / nombre de pannes
- **Taux de panne λ** (pannes pour 1000 h de marche)

Code couleur réglable (par défaut : vert ≥ 95 %, orange ≥ 90 %, rouge en dessous).
Historique des calculs enregistré sur l'appareil, et bouton pour copier un résumé (WhatsApp, e-mail).

### Utilisation sur smartphone
Activer GitHub Pages (Settings → Pages → Branch : `main` → Save), puis ouvrir
`https://37daouda37.github.io/outils-maintenance-patisen/` et l'ajouter à l'écran d'accueil.

## Suivi du TRS (`trs.html`)

Saisir, pour un poste ou une période :
- le temps d'ouverture (h),
- les arrêts planifiés (pauses, préventif, NEP…) et non planifiés (pannes, changements de format, réglages…) en minutes,
- la cadence nominale (unités/h ou unités/min),
- la quantité produite et les rebuts.

L'outil affiche :
- **TRS** = Disponibilité × Performance × Qualité = temps utile / temps requis
- **TRG** = temps utile / temps d'ouverture
- la **cascade des temps** (temps requis → arrêts → écarts de cadence → non-qualité → temps utile) et la plus grosse perte, avec des pistes d'action.

Objectif et code couleur réglables (par défaut : vert ≥ 85 %, orange ≥ 65 %).
Historique par machine avec graphique d'évolution face à l'objectif, et résumé à copier.
Les deux outils sont reliés par les onglets en haut de page.
