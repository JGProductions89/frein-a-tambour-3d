# Frein à Tambour 3D — Vue Éclatée

![Vue éclatée du frein à tambour](screenshot.png)

Visualisation 3D interactive et ultra-détaillée d'un **frein à tambour** en vue éclatée, réalisée avec **Three.js**. Aucune dépendance à installer : tout tient dans un seul fichier `index.html`.

## ✨ Fonctionnalités

- **Vue éclatée animée** : curseur de 0 à 100 % pour séparer les composants sur l'axe vertical (courbe ease-out)
- **Rotation automatique** activable/désactivable, désactivée dès la première interaction
- **Étiquettes dynamiques** projetées en 2D, suivant chaque composant en temps réel
- **Modèle détaillé** : arbre d'essieu cannelé, roulement à billes, flasque, cylindre de roue avec vis de purge, mécanisme de réglage (molette crantée), mâchoires avec rivets et garnitures, ressorts de rappel hélicoïdaux, levier de frein de stationnement, tambour nervuré, moyeu et goujons, écrou à créneaux avec goupille fendue
- **Textures procédurales** (bump maps de bruit) générées à la volée : fonte, acier, rouille, caoutchouc, laiton
- **Éclairage travaillé** : lumière principale avec ombres douces (PCF), lumière d'appoint, contre-jour, tone mapping ACES filmic

## 🧩 Composants modélisés

| Composant | Détails |
|---|---|
| Arbre & roulement | Cannelures (24 splines), roulement à billes (12 billes) |
| Flasque (plaque d'ancrage) | Lèvre anti-poussière, boulons d'ancrage, nervures de renfort |
| Cylindre, purge & réglage | Pistons, soufflets en caoutchouc, vis de purge, molette crantée |
| Mâchoires, ressorts & levier | Garnitures rivetées, ressorts hélicoïdaux, levier de frein à main |
| Tambour | Nervures de refroidissement, masselotte d'équilibrage, trous de goujons |
| Moyeu & goujons | Goujons filetés, col central |
| Fixation centrale | Rondelle, écrou à créneaux, goupille fendue |

## 🚀 Utilisation

Ouvrez simplement `index.html` dans un navigateur (connexion internet requise pour les CDN Three.js et Tailwind).

Ou servez le dossier localement :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

### Contrôles

| Action | Effet |
|---|---|
| Clic gauche + glisser | Pivoter la vue |
| Molette | Zoomer |
| Curseur « Niveau d'éclatement » | Écarter les composants |
| Bouton « Rotation Automatique » | Activer/désactiver la rotation |

## 🛠️ Technologies

- [Three.js r128](https://threejs.org/) + OrbitControls
- [Tailwind CSS](https://tailwindcss.com/) (CDN) pour l'interface
- JavaScript vanilla — aucune build, aucune installation
