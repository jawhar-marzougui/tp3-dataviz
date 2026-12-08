# TP3 DataViz : Données spatiales avec D3.js

**Université Lyon 1, Master 2 Data Science, 2025-2026**
**Auteur :** Jawhar Marzougui

## 👉 [Voir la visualisation en ligne](https://jawhar-marzougui.github.io/tp3-dataviz/)

Carte choroplèthe interactive de l'évolution des **DEEE** (Déchets d'Équipements Électriques et Électroniques) collectés en déchèterie, par département de France métropolitaine, de **2009 à 2021**.

![Aperçu de la carte](capture.png)

---

## Fonctionnalités

- **Carte des 96 départements métropolitains** (projection conique conforme de Lambert, `d3.geoConicConformal`)
- **Couleur selon le tonnage de DEEE collecté** (échelle `d3.scaleQuantize`, 5 classes de vert)
- **Slider temporel** pour naviguer entre les 7 années disponibles : 2009, 2011, 2013, 2015, 2017, 2019, 2021
- **Tooltip** au survol : nom et code du département, année affichée et tonnage
- **Légende** indiquant l'intervalle de tonnage de chaque couleur

## Données

| Fichier | Contenu | Source |
|---|---|---|
| `dechets.csv` | Tonnages collectés en déchèterie par type de déchet, département et année | [ADEME / SINOE, data.gouv.fr](https://www.data.gouv.fr/fr/datasets/sinoe-r-tonnage-decheteries-par-type-de-dechet-et-departement/) |
| `departements-version-simplifiee.geojson.json` | Contours simplifiés des départements métropolitains | [gregoiredavid/france-geojson](https://github.com/gregoiredavid/france-geojson) |

Seules les lignes où `L_TYP_REG_DECHET == "DEEE"` sont conservées. La jointure entre le CSV et le GeoJSON se fait sur le code département (`C_DEPT` ↔ `properties.code`, par exemple `"01"`, `"2A"`). Les départements d'outre-mer présents dans le CSV n'ont pas de contour dans le GeoJSON et ne sont donc pas affichés.

## Étapes du TP réalisées

1. **Fond de carte** : chargement du GeoJSON avec `d3.json` et projection centrée sur la France.
2. **Chargement des données** : `d3.csv`, filtre sur les DEEE et fusion avec le GeoJSON.
3. **Données d'une année** : sélection via la colonne `ANNEE`.
4. **Échelle des couleurs** : domaine calculé avec `d3.min` / `d3.max` au lieu d'un domaine fixe `[0, 10000]`.
5. **Tooltip** : gestion des événements avec la syntaxe D3 v6+ `function(event, d)` (`d3.event` n'existe plus).
6. **Traitement des données** : `find` remplacé par `filter`, et chaque département reçoit un tableau `values` de 7 valeurs (une par année).
7. **Fonction `drawMap(annee)`** : le dessin est isolé dans une fonction réappelée à chaque changement d'année.
8. **Slider** : `<input type="range">` de 0 à 6, avec l'année affichée dans un `<span>`.
9. **Mise à jour** : un listener `input` appelle `drawMap(String(2009 + 2 * position))`.

## Choix et points d'attention

- **Virgule décimale** : les tonnages du CSV utilisent la virgule française (`"3366,15"`). `parseFloat` seul s'arrête à la virgule et renvoie `3366`, donc la virgule est remplacée par un point avant la conversion : `parseFloat(t.replace(",", "."))`.
- **Domaine de couleur commun à toutes les années** : le min et le max sont calculés sur les 7 années à la fois (41 t → 15 699 t). Une même couleur correspond ainsi au même tonnage quelle que soit l'année, ce qui rend la comparaison avec le slider cohérente. Avec un domaine recalculé pour chaque année, la couleur changerait de signification d'une année à l'autre.

## Limites et pistes d'amélioration

- **Valeurs brutes, non rapportées à la population** : les départements les plus peuplés (Nord, Rhône, Gironde…) ressortent mécaniquement. Un ratio en kg par habitant serait plus pertinent pour comparer les territoires.
- **Échelle à intervalles égaux** : avec `scaleQuantize`, la plupart des départements tombent dans les deux classes les plus claires. Une échelle `d3.scaleQuantile` répartirait les départements plus équitablement entre les couleurs.
- **Interprétation de la hausse** : l'augmentation entre 2009 et 2021 peut refléter une amélioration de la collecte (plus de déchèteries acceptant les DEEE) et pas seulement une hausse des déchets produits.

## Lancer le projet en local

Les fichiers de données sont chargés avec `fetch`, ce qui ne fonctionne pas en ouvrant `index.html` directement (`file://`). Il faut passer par un serveur local :

```bash
python -m http.server 8000
```

Puis ouvrir http://localhost:8000. L'extension « Live Server » de VS Code fonctionne aussi.

## Technologies

- [D3.js v7](https://d3js.org/)
- HTML / CSS / JavaScript, sans framework
- Hébergement : GitHub Pages
