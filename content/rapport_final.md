# Rapport final
## 1. Contexte et objectifs
### Contexte
Les départements du Doubs et du Jura reposent sur des roches calcaires. Ce sont donc des départements propices à l’exploitation de carrière tout en respectant les zones protégées et les zones habitées.
### Question de recherche 
Quels secteurs du Doubs et du Jura présentent des caractéristiques géologiques et topographiques proches de celles des carrières existantes, pour être candidates comme zones de possibles nouvelles carrières ?
### Objectifs 
Construire un tableau d’analyse à partir de données ouvertes, ajuster un modèle de classification de la présence de carrière évalué sur des zones jamais vues, cartographier sa prédiction avec son incertitude, puis en déduire des zones candidates hors zones protégées et habitées.
### Plan d’étude et visualisations finales 
Fig. 1 : carrières, zones protégées et captages. Fig. 2 : probabilité relative de carrière. Fig. 3 : fiabilité de la prédiction. Fig. 4 : zones candidates. Fig. 5 : résidus du modèle.
### Hypothèses
1.	Le calcaire est la variable la plus déterminante.
2.	Le relief local est plus marqué autour des carrières.
3.	Il y a de nombreuses zones candidates malgré la prise en compte des zones à retirer (zone protéger, cours d’eau, plan d’eau, zones habitées)

## 2. Méthodologie
### 2.1 Géodonnées
1.	Carrières de Bourgogne-Franche-Comté : DREAL Bourgogne-Franche-Comté, vecteur (points), téléchargées le 07.12.2026, Licence Ouverte 2.0, [carrières](https://www.google.com/url?q=https%3A%2F%2Fwww.data.gouv.fr%2Fdatasets%2Fcarrieres-en-bourgogne-franche-comte-1) 
2.	Départements de France : OpenStreetMap, vecteur (polygones), téléchargés le 04.12.2026, licence ODbL, [département france ](https://www.google.com/url?q=https%3A%2F%2Fw%2Fww.data.gouv.fr%2Fdatasets%2Fcontours-des-departements-francais-issus-d-openstreetmap%3Fresource_id%3Dab21d892-aa39-466a-a3ed-dc25ff076b78).
3.	Altitude de la France (RGE ALTI) : IGN, vecteur (polygones, mailles avec zmin et zmax), téléchargée le 04.12.2026, Licence Ouverte (compatible ODC-BY et CC-BY 2.0), [Altitude en France](https://www.google.com/url?q=https%3A%2F%2Fdata.geopf.fr%2Ftelechargement%2Fdownload%2FRGEALTI%2FRGEALTI_2-0_TA-1M_SHP_WGS84G_FRA_2026-09-10%2FRGEALTI_2-0_TA-1M_SHP_WGS84G_FRA_2026-09-10.7z).
4. Géologie de Bourgogne-Franche-Comté : BRGM, vecteur (polygones), téléchargée le 08.12.2026, Licence Ouverte 2.0, [Géologie de Bourgogne Franche Comté](https://www.google.com/url?q=https%3A%2F%2Fckan2.data.arnia-bfc.fr%2Fdataset%2F3472049b-cff6-4c24-899e-f0cecc71ff96%2Fresource%2Fb4994574-52ab-428d-86a7-9e50e835bdc9%2Fdownload%2Fgeologie-simpli_22020030_b684e80_de1cff29_n_geol_simplifiee_s_r27.zip).
5.	Bâtiments du Doubs : Cadastre Etalab, vecteur (polygones), téléchargés le 03.12.2026, Licence Ouverte 2.0, [batiments du Doubs](https://www.google.com/url?q=https%3A%2F%2Fcadastre.data.gouv.fr%2Fdata%2Fetalab-cadastre%2F2026-09-01%2Fshp%2Fdepartements%2F25%2Fcadastre-25-batiments-shp.zip).
6.	Bâtiments du Jura : Cadastre Etalab, vecteur (polygones), téléchargés le 03.12.2026, Licence Ouverte 2.0, [Batiments du Jura](https://www.google.com/url?q=https%3A%2F%2Fcadastre.data.gouv.fr%2Fdata%2Fetalab-cadastre%2F2026-09-01%2Fshp%2Fdepartements%2F39%2Fcadastre-39-batiments-shp.zip).
7.	Cours d’eau : Système d’Information sur l’Eau, vecteur (lignes), téléchargés le 16.11.2026, Licence Ouverte 2.0, [Cours d'eau de France](https://www.google.com/url?q=https%3A%2F%2Fwww.data.gouv.fr%2Fapi%2F1%2Fdatasets%2Fr%2Fde9626de-39fa-426c-a8fd-2e40c80cfbca).
8.	Plans d’eau de France : Système d’Information sur l’Eau, vecteur (polygones), téléchargés le 16.11.2026, Licence Ouverte 2.0, [Plans d'eau en France](https://www.google.com/url?q=https%3A%2F%2Fwww.data.gouv.fr%2Fapi%2F1%2Fdatasets%2Fr%2Fde9626de-39fa-426c-a8fd-2e40c80cfbca).
9.   Zones protégées : DREAL Bourgogne-Franche-Comté, vecteur (polygones), téléchargées le 08.12.2026, Licence Ouverte 2.0, [Zones protégées](https://www.google.com/url?q=https%3A%2F%2Fckan2.data.arnia-bfc.fr%2Fdataset%2Fnatura-2000-zones-speciales-de-conservation-zsc-directive-habitats-en-bourgogne-franche-comte%23).

#### Incertitude de mesure.
Position (carrières, bâti, cours d’eau) : ± 10 m. Géologie au 1/50 000 : environ 10 m de précision graphique (0,2 mm), limites ± 10 m ; l’attribut « calcaire » est qualitatif.
### 2.2 Chaîne de pré-traitements
La chaîne est automatisée dans QGIS avec le Modeleur graphique (chaine_carrieres.model3, schéma en annexe A). Elle produit input_points (carrières et pseudo-absences) et input_grille (grille de 250 m, mêmes variables). Toutes les couches sont reprojetées en EPSG:2154 (mètres). Les traitements : (1) découpe des couches nationales sur la zone plus 5 km de marge ; (2) fusion du bâti ; (3) relief des mailles : altitude moyenne, amplitude, pente approchée ; (4) reclassification de la géologie en calcaire (0/1) ; (5) domaine de tirage : zone moins un tampon de 1 km autour des carrières, moins les plans d’eau ; (6) tirage d’autant de pseudo-absences que de carrières (graine 42) ; (7) fusion carrières (label = 1) et pseudo-absences (label = 0) ; (8) distances au bâti et au cours d’eau les plus proches ; (9) jointure du relief et du calcaire aux points ; (10) création de la grille et application de (8) et (9). Les zones protégées et la distance au bâti sont appliquées après la prédiction : ce sont des interdictions réglementaires, pas des caractéristiques du terrain.
### 2.3 Modélisation
Classification binaire (label = 1 carrière, 0 pseudo-absence) à partir de dist_bati, dist_eau, alt_moy, amplitude, pente_approx et calcaire. On compare une régression logistique (variables standardisées) et une forêt aléatoire (300 arbres). Le territoire est découpé en blocs de 10 km (70 % pour l’entraînement, 30 % pour le test) : des points voisins se ressemblent, un tirage au hasard serait trop optimiste. Le notebook maître est reproductible (graine 42, chemins relatifs, environment.yml).
## 3. Résultats
### 3.1 Performance des modèles
| Modèle | Exactitude	| Précision	| Sensibilité	| F1	| AUC |
|---|---|---|---|---|---|
| Régression logistique (provisoire)	| 0,66	| 0,00	| 0,00	| 0,00	| 0,50 |
|Forêt aléatoire (provisoire)	| 0,62	| 0,45	| 0,56	| 0,50	| 0,69 |

Le jeu de test compte 74 points, dont 34 % de carrières. La régression logistique classe tout en « absence » (AUC de 0,50). La forêt aléatoire détecte un signal modeste (AUC de 0,69) ; son exactitude est inférieure à celle du modèle naïf parce que le jeu de test est déséquilibré, donc l’AUC est la métrique la plus informative. Modèle retenu : forêt aléatoire
### 3.2 Carte des prédictions et fiabilité (figures 2 et 3)
<img width="741" height="891" alt="image" src="https://github.com/user-attachments/assets/6db67bc0-d20c-4991-9eab-1d651240760e" />
<img width="670" height="791" alt="image" src="https://github.com/user-attachments/assets/6e5281db-76d3-4f41-a80b-c56854e5c6b9" />

Le modèle donne en chaque point de la grille une probabilité relative de carrière : elle classe les terrains entre eux, sans donner la probabilité réelle d’ouverture (autant de pseudo-absences que de carrières). L’incertitude est quantifiée par prédiction conforme, choisie plutôt qu’un intervalle de confiance parce que la carte est faite de prédictions individuelles. Avec une couverture de 95 % (ALPHA = 0,005), on obtient q̂ = 0.825 : 15 % de la zone est classée « carrière », 33 % « absence » et 52 % « incertain ».

### 3.3 Zones candidates (figure 4)
<img width="744" height="891" alt="image" src="https://github.com/user-attachments/assets/f6497936-1983-4653-88f7-763e7a96c60a" />

On retire des points « carrière » ceux situés dans une zone protégée ou à moins de 80 m des bâtiments, puis on regroupe les points voisins en polygones de plus de 1019 ha ce qui signifie qu'il reste alors 1019 zones candidates, soit 163.04 km² (6 % de la zone d’étude).

### 3.4 Résidus (figure 5)
<img width="917" height="899" alt="image" src="https://github.com/user-attachments/assets/c2b1c389-61bc-497d-b479-ce67c9104d15" />
La carte montre une répartition hétérogène des erreurs du modèle de forêt aléatoire sur l'ensemble de la zone d'étude. Les erreurs positives (rouge) indiquent une sous-estimation des probabilités de présence des carrières, tandis que les erreurs négatives (bleu) traduisent une surestimation. Aucun gradient spatial marqué ne semble se dégager, les erreurs étant dispersées dans les différents secteurs. Le modèle présente donc un comportement relativement homogène à l'échelle du territoire, malgré certaines difficultés locales de prédiction. Ces résultats soulignent les limites du modèle et la nécessité d'interpréter les probabilités prédites avec prudence
### 3.5 Limites et écarts avec les attentes
[En 1 à 2 phrases : le pouvoir prédictif est modeste (AUC de 0,69) ; les variables disponibles (relief approché, calcaire, distances) décrivent mal ce qui détermine une carrière (qualité de la ressource, foncier, desserte, demande locale) ; presque tout le sous-sol est calcaire ; pas de routes dans les données ; jeu de test de [valeur] points, donc seuils instables.] Cette carte ne remplace ni une étude d’impact ni l’avis des acteurs locaux.
## 4. Données et métadonnées
Projet empaqueté : [lien OneDrive], nom_prenom_projet.zip ([valeur] Mo, moins de 2 Go) : GeoPackage (source_, temp_, input_, results_), notebook maître, README, environment.yml, projet QGIS et modèle .model3.
Principes FAIR. Findable : couches nommées clairement, README et métadonnées. Accessible : lien de partage, sources ouvertes avec leur URL. Interoperable : GeoPackage, EPSG:2154. Reusable : licences indiquées, versions figées, graine fixée, chemins relatifs.
Métadonnées des couches. Chaque couche porte un titre, une description, la source et la date de téléchargement, le SCR, l’emprise et la licence (dans QGIS : Propriétés de la couche > Métadonnées).
#### Annexes
Annexe A. Schéma de la chaîne de pré-traitements (ovales bleus : données sources ; rectangles jaunes : opérations ; ovales verts : données transformées). [Insérer le PDF du schéma.]

