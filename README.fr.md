# Energy Flow Card by Lutarym

Version 1.7.0

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

![Capture d'écran de la carte](https://raw.githubusercontent.com/Lutarym/Energy-Flow-Card-by-Lutarym/main/docs/screenshot-fr.png)

Carte Lovelace animée pour Home Assistant. Elle montre le flux d'énergie entre le solaire, la batterie, le réseau et la maison, ainsi que la pompe à chaleur, la borne de recharge et jusqu'à sept autres consommateurs.

La carte est optimisée pour les tarifs d'électricité dynamiques : les couleurs des lignes montrent à tout moment d'où vient le courant et où il va, par exemple quand le courant bon marché du réseau charge la batterie.

## Fonctions

- La maison est au milieu de sept emplacements pour la pompe à chaleur, la borne et les autres consommateurs. Le solaire, le réseau et la batterie sont à gauche, sans consommateur entre eux et la maison
- Chaque cercle a sa propre ligne vers la maison
- Chaque appareil a sa propre couleur. Les lignes montrent d'où vient le courant : solaire jaune, réseau bleu, batterie vert, par exemple bleu du réseau jusqu'à la batterie quand un tarif dynamique charge la batterie. Le courant de plusieurs sources montre leurs couleurs en proportion, par exemple un trait sur six jaune pour 1/6 de solaire et 5/6 de réseau
- La vitesse des traits suit la puissance
- Design minimaliste : nœuds ronds avec petits symboles, anneau lumineux en fonctionnement
- Les rayons du soleil et le ventilateur de la pompe à chaleur tournent avec la puissance, le symbole de la borne pulse pendant la charge
- L'anneau de la batterie montre l'état de charge, l'anneau de la maison l'origine du courant
- Barre de batterie à droite avec 13 animations, reprise de lutarym-battery-card
- Ligne supplémentaire optionnelle pour chaque appareil, par exemple production du jour, température de départ ou état de charge de la voiture
- Un clic sur la pompe à chaleur, la borne ou un consommateur montre son historique des dernières 24 heures ou 7 jours avec moyenne, maximum et énergie, aussi pour une pièce. Les données viennent des statistiques de Home Assistant, le capteur a besoin de `state_class: measurement`
- Un clic sur le solaire, le réseau, la batterie ou la maison ouvre son entité dans Home Assistant
- Éditeur visuel, mode démo, anglais, allemand, français et japonais

## Prérequis

- Home Assistant 2024.1.0 ou plus récent
- Capteurs de puissance en W ou kW

## Installation

### HACS

1. Ouvrir HACS, menu avec les trois points, Dépôts personnalisés
2. Dépôt : `https://github.com/Lutarym/Energy-Flow-Card-by-Lutarym`, catégorie : **Dashboard**
3. Chercher la carte et la télécharger
4. Recharger le navigateur sans cache

### Manuelle

1. Télécharger `energy-flow-card-by-lutarym.js` depuis la dernière version
2. Le copier dans `<config>/www/community/energy-flow-card-by-lutarym/`
3. Paramètres, Tableaux de bord, menu avec les trois points, Ressources, Ajouter une ressource
4. URL `/local/community/energy-flow-card-by-lutarym/energy-flow-card-by-lutarym.js`, type **Module JavaScript**

## Configuration

Le plus simple est l'éditeur visuel. Une nouvelle carte démarre en mode démo. Le désactiver et attribuer ses propres entités.

### Exemple en YAML

```yaml
type: custom:energy-flow-card-by-lutarym
entities:
  pv: sensor.puissance_solaire
  grid: sensor.puissance_reseau
  battery: sensor.puissance_batterie
  battery_soc: sensor.etat_charge_batterie
  heatpump: sensor.puissance_pompe_a_chaleur
  wallbox: sensor.puissance_borne
consumers:
  - entity: sensor.puissance_lave_linge
    name: Lave-linge
    icon: waschmaschine
```

### Entités

| Clé | Signification |
|---|---|
| `pv` | Puissance solaire |
| `grid` | Puissance réseau, positive signifie soutirage |
| `grid_import`, `grid_export` | À la place de `grid` : deux capteurs séparés |
| `battery` | Puissance batterie, positive signifie décharge |
| `battery_charge`, `battery_discharge` | À la place de `battery` : deux capteurs séparés |
| `battery_soc` | État de charge de la batterie en % |
| `battery_capacity` | Capacité maximale de la batterie en Wh ou kWh, par exemple Fronius `capacity_maximum`. La batterie affiche alors l'énergie stockée en kWh |
| `home` | Consommation de la maison. Vide : calculée à partir du solaire, du réseau et de la batterie |
| `heatpump` | Puissance de la pompe à chaleur |
| `wallbox` | Puissance de charge de la borne |
| `grid_import_energy` | Compteur de soutirage en kWh (énergie, cumulé). Montre le soutirage depuis la date de facturation |
| `grid_cost` | Capteur de coût optionnel du soutirage, par exemple du tableau de bord énergie avec un tarif dynamique. Remplace kWh fois prix |
| `pv_secondary`, `grid_secondary`, `battery_secondary`, `home_secondary`, `heatpump_secondary`, `wallbox_secondary` | Ligne supplémentaire optionnelle, n'importe quelle entité |

### Autres consommateurs

Jusqu'à sept entrées sous `consumers`, chacune avec `entity`, `name`, `icon` et en option `color` (`#RRGGBB` ou `[r, g, b]`) et `position`. Un consommateur reste visible quand son entité est indisponible et affiche alors `n/d`.

Au lieu de `entity`, un consommateur peut utiliser une pièce (`area`). La carte additionne alors tous les capteurs de puissance (W ou kW) de la pièce : capteurs placés dans la pièce et capteurs dont l'appareil est dans la pièce. Les capteurs listés sous `exclude` sont ignorés, par exemple un capteur total qui compterait deux fois. Les capteurs indisponibles sont sautés. Nom du cercle : le nom de la pièce. Si les deux sont définis, `entity` l'emporte. Juste sous le champ pièce, l'éditeur liste chaque capteur de puissance de la pièce avec sa valeur, les exclus barrés, ce qui permet de repérer facilement un double comptage.

```yaml
consumers:
  - entity: sensor.waschmaschine_leistung
  - area: kueche
    exclude:
      - sensor.kueche_steckdose_gesamt
```
Symboles : `steckdose` (prise), `waschmaschine` (lave-linge), `spuelmaschine` (lave-vaisselle), `herd` (cuisinière), `kuehlschrank` (réfrigérateur), `computer` (ordinateur), `licht` (lumière), `auto` (voiture).

### Options

| Option | Défaut | Signification |
|---|---|---|
| `language` | `auto` | `auto`, `en`, `de`, `fr` ou `ja` |
| `theme` | `dunkel` | Jeu de couleurs : `auto`, `dunkel`, `hell`, `ha`, `oled`, `mitternacht`, `graphit`. `auto` suit le mode clair ou sombre de Home Assistant, `ha` reprend les couleurs du thème Home Assistant actif, `oled` noir pur pour tablettes murales OLED, `mitternacht` bleu nuit, `graphit` gris neutre. Les couleurs du solaire, du réseau, de la batterie et des appareils restent identiques dans chaque jeu |
| `demo` | `false` | Valeurs d'exemple pour essayer |
| `show_names` | `true` | Afficher les noms au dessus et au dessous des cercles |
| `animate` | `true` | Afficher l'animation |
| `animation_speed` | `1` | Facteur de vitesse de l'animation, 0,25 à 3 |
| `font_scale` | `1` | Facteur de taille pour tous les textes, 0,7 à 1,15 |
| `animation_style` | `striche` | Animation des lignes : `striche` (traits), `punkte` (points), `perlen` (perles), `lang` (traits longs), `komet` (comète), `morse`, `lauflicht` (chenillard), `neon`, `puls` (pulsation), `blitz` (éclair) |
| `render_mode` | `auto` | Rendu : `auto` (économe sur Android), `full` (tous les effets), `safe` (sans flou ni traînée lumineuse, 30 images/s max. ; évite les points clignotants sur certains appareils Android) |
| `energy_saving` | `false` | Économie d'énergie : même aspect avec tous les effets, mais 15 images par seconde au maximum. Économise processeur et batterie sur tablettes et panneaux muraux |
| `battery_bar` | `true` | Barre de batterie à droite, sur toute la hauteur de la carte. Le flux reste aligné à gauche, la barre à droite |
| `battery_bar_animation` | `1` | Animation de la barre de batterie, 0 à 12 : statique, vagues, pulsation, bulles, paillettes, remplissage doux, miroitement, éclair, pluie, feu, matrix, ligne de balayage, battement de cœur |
| `battery_bar_percent` | `true` | Afficher le pourcentage dans la barre de batterie |
| `battery_bar_width` | `22` | Largeur de la barre de batterie en % de sa hauteur, 8 à 80 |
| `battery_capacity_kwh` | `0` | Capacité fixe de la batterie en kWh, utilisée si aucune entité `battery_capacity` n'est définie |
| `max_power` | `10000` | Puissance en W à laquelle les traits vont le plus vite |
| `kw_threshold` | `1000` | À partir de cette puissance en W, la valeur est affichée en kW |
| `min_flow` | `10` | Une puissance plus faible en W compte comme arrêt |
| `grid_invert` | `false` | Inverser le signe de `grid` |
| `battery_invert` | `false` | Inverser le signe de `battery` |
| `billing_date` | | Date de facturation `AAAA-MM-JJ`. Seuls le jour et le mois comptent : chaque année à cette date commence une nouvelle période. La carte montre le soutirage et le coût depuis le début de la période en cours |
| `price_per_kwh` | `0` | Prix du kWh en ct/kWh |
| `base_fee_month` | `0` | Abonnement par mois, compté au prorata des jours |
| `heatpump_position`, `wallbox_position`, `position` d'un consommateur | automatique | Emplacement autour de la maison : `links_oben`, `oben`, `rechts_oben`, `rechts`, `rechts_unten`, `unten`, `links_unten` (en haut à gauche, en haut, en haut à droite, à droite, en bas à droite, en bas, en bas à gauche). Sans choix, la pompe à chaleur va en haut, la borne en bas et les consommateurs remplissent les emplacements libres |
| `name_pv`, `name_grid`, `name_battery`, `name_home`, `name_heatpump`, `name_wallbox` | | Noms personnalisés. L'éditeur montre le nom affiché dans le dessin. Vider le champ (`""`) pour aucune étiquette |

## Licence

GNU General Public License v3.0, voir [LICENSE](LICENSE).
