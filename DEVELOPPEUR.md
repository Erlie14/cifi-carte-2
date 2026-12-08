# CIFI – note pour la personne qui reprend le code

## En une phrase
Widget personnalisé pour Grist : une carte Leaflet des lignes d'une table, avec popup, fiche, filtres, recherche, liste, progression, itinéraire et messages. Tout est dans **un seul fichier**, `index.html` (styles, HTML et script), version **168**.

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.html` | le widget (publié sur GitHub Pages ou un serveur interne) |
| `lib/` | Leaflet et markercluster, téléchargés par `telecharger-libs.ps1` ou `.sh` (versions fixées) ; `lib/fonts` : police Marianne, facultative |
| `tests/` | vérifications automatiques (voir plus bas) |
| `REVUE_CODE.md` | revue de sécurité et de qualité (ce qui a été vérifié, corrigé, laissé de côté) |
| `indexer-icones.*`, `LICENCES-ICONES.md` | **inutilisés** (fonction d'icônes retirée) ; peuvent être supprimés |

## Carte de `index.html` (dans l'ordre du script)
1. **Constantes et petits outils** : `HOTES_OK` (serveurs autorisés), `urlSure()`, `esc()` (échappement HTML), `hex()` (couleurs validées), `fmtG()` (valeur affichée d'une cellule), `opt()` (option simple).
2. **Normalisation de la configuration** : `norm()` et les fonctions `nRegle`, `nFiltre`, `nSec`, `nLie`, `nInd`, `nProg`, `nEnt`, `nMsg`… Chaque réglage a sa valeur par défaut **ici**. Rien d'autre ne lit la configuration brute.
3. **Lecture des données** : `chargerLibelles` (libellés et types des colonnes, styles Grist), `chargerTable` (table complète), `chargerTabLiee` / `chargerLiees` (autres tables). `maj()` sérialise les chargements : si Grist envoie des données pendant un chargement, on recommence ensuite.
4. **Carte** : `construire()` crée les points ; `styleDe()` applique les règles ; `appliquerFiltres()` filtre, recherche et met à jour liste et progression ; `montrer()` zoome sur un point (y compris dans un groupe).
5. **Popup et fiche** : `champsDe`, `lignes`, `sectionDonnees` (liste de colonnes ou tableau lié), `corpsFiche`, `ouvrirFiche`, `ouvrirLiee`.
6. **Outils** : recherche (`choisirSug`, `allerA`), progression (`progBloc`, `progDessiner`), itinéraire (`iti`, `itiDessiner`, `itiPlanifier`, `itiExporter`, `purgerIti`), messages (`afficherMsg`, `planifierMessages`), commune.
7. **Écran de configuration** : `dessiner()` → `contenuOnglet()` → fonctions `bloc*` qui produisent du HTML ; gestionnaires `modal.addEventListener('click' | 'change' | 'drag…', …)`.
8. **Enregistrement** : `enregistrer()` → `ecrireEtConfirmer()` écrit les réglages puis attend que Grist les renvoie (écho). **Limite connue** : Grist renvoie cet écho même à une personne dont les droits sont limités ; la vraie protection reste les droits Grist du document.
9. **Démarrage** : `grist.ready(...)`, `grist.onOptions`, `grist.onRecords`.

## Conventions à connaître
- Les réglages sont stockés dans les options du widget : un objet `cfg` (JSON, passé par `norm()`) et des options simples (`opts`, lues par `opt(nom, défaut)`, préfixes `lib_`, `ico_`, `iti_`…). Ils sont les mêmes pour tous les utilisateurs du widget.
- Dans le HTML de la configuration, `data-a="action"` désigne le gestionnaire (`case 'action'`), `data-g/i/j/r/k/e/f` donnent l'indice ou le champ concernés, `data-o` désigne une option simple.
- **Toute valeur venant d'une table ou d'un réglage libre passe par `esc()`** avant d'entrer dans du HTML ; toute couleur par `hex()` ; toute forme ou liste fermée par une liste blanche. `selectHtml()` échappe valeurs, textes et choix « vide » ; ne pas échapper avant de l'appeler.
- **Listes de la configuration** : `LISTES` décrit chaque liste modifiable (où elle est, quel numéro, quelles actions la déplacent ou en retirent un, et si le retrait demande confirmation). `actionListe()` exécute monter / descendre / retirer pour toutes ; `deposerListe()` fait le glisser-déposer ; le bouton ▲ d'une ligne dit de quelle liste elle fait partie (`poigneeDe`). **Pour ajouter une liste, ajouter une entrée à `LISTES` et un bouton ▲ ▼ ✕ à ses lignes.**
- **Boutons** : un bouton se règle dans son conteneur. Bloc : titre et icône (`cfg.encarts`), et pour un bloc à plusieurs éléments la section « Boutons dans ce panneau » (`boutonPanneau`) ; barre de boutons : symbole et nom (affiché au survol). Les onglets des éléments ne règlent que leur contenu.

## Blocs
Les éléments de l'interface (recherches, filtres, compteur, liste, suivi, boutons, légende, version) sont créés une fois dans une réserve cachée (`#reserve`), puis `dessinerEncarts()` les range dans les encarts décrits par `cfg.encarts` (titre, icône, cadre, style du titre, liste ordonnée d'éléments). `ELEM_ID` fait le lien entre le nom d'un élément et son identifiant HTML. Un élément absent de tous les encarts reste dans la réserve, donc caché. Les encarts sont reconstruits seulement quand `cfg.encarts` change (sinon le champ de recherche perdrait le focus). Les éléments d'un panneau sont toujours les uns sous les autres.

Un bloc « pliable » (par défaut) est un bouton (`enc-b-<id>`) dont les éléments s'ouvrent dans un panneau à part (`enc-p-<id>`) : sous le bouton, ou en volet sur le bord droit ou gauche. `ouvrirEnc(id)` n'ouvre qu'un panneau à la fois. Un encart qui ne contient qu'une action (itinéraire ou progression) est directement le bouton de cette action (`estAction`). Dans un panneau-bouton, la liste des points s'affiche directement (son propre bouton Afficher / Masquer n'existe que dans un bloc toujours visible).

## Ajouter un réglage (liste de contrôle)
1. Valeur par défaut dans la fonction `n…` correspondante (ou `opt(nom, défaut)`).
2. Champ dans la fonction `bloc…` de l'onglet.
3. `case` correspondant dans le gestionnaire `change` (ou `click` pour un bouton) ; pour une nouvelle liste, une entrée de `LISTES`.
4. Utilisation à l'affichage.
5. `CLES_ONGLET` : ajouter la clé si « Réinitialiser cet onglet » doit la remettre à zéro.
6. `node tests/verifier.js` doit passer. Si le nouveau champ change la référence, vérifier que c'est voulu puis `node tests/verifier.js --maj`.
7. Augmenter `VERSION`, publier, essayer dans Grist (`?v=N` à la fin de l'adresse pour contourner le cache).

## Style du code
Le code est volontairement compact (plusieurs instructions par ligne) : le coût d'une relecture dépend du nombre de lignes, pas de leur longueur. Environ 150 lignes dépassent 300 caractères ; les couper améliorerait la relecture mais ajouterait des centaines de lignes. Dans le script, `L` désigne toujours Leaflet.

## Tests (`tests/`)
`node tests/verifier.js` (Node 18+, aucune installation) vérifie, sans navigateur :
- syntaxe, absence de `eval`, services externes limités à ceux prévus, aucune fonction appelée sans être définie ;
- affichage de tous les onglets de configuration avec plusieurs configurations ;
- **un clic ou un changement sur chacun des ~2 000 contrôles de la configuration** : aucun ne doit planter, et le résultat doit rester **identique à `tests/reference.json`** ;
- chaque type de contrôle dessiné a un gestionnaire ;
- les listes de la configuration (monter, descendre, retirer avec ou sans confirmation, glisser-déposer) ;
- l'ouverture de la configuration (avec ou sans écho de Grist, `?config=force`), l'itinéraire (avertissements, départ par adresse ou position, purge d'un point supprimé), la progression (affichage guidé par le format Grist, légende, valeurs affichées) ;
- **des données piégées** (`<img onerror=…>` dans les cellules, noms de colonnes, libellés, titres de blocs) : aucun texte venant des données ne doit entrer tel quel dans la page.

Limites : c'est une simulation de Grist, de Leaflet et du navigateur (`tests/simulateur.js`). Elle ne remplace pas un essai réel dans Grist (affichage, droits d'accès, grandes tables), ni une relecture de sécurité. Le simulateur n'exerce que ce qu'on y a ajouté : un bug (`montrer`) est passé parce que le faux groupe de points n'avait pas la fonction `zoomToShowLayer`.

## Pièges connus
- Supprimer du « code inutilisé » en bloc a déjà fait disparaître des fonctions : lancer les tests après chaque nettoyage. Un repérage par nom ne voit pas les classes ou actions composées au moment de l'affichage (`f-${forme}`, `pos-${…}`).
- Les fonds de carte, le calcul d'itinéraire et la recherche d'adresse passent par l'IGN (`data.geopf.fr`) ; la recherche de commune par `geo.api.gouv.fr`. Pour un autre service, l'ajouter à `HOTES_OK` après relecture.
- L'accès complet est nécessaire pour lister les colonnes, leurs libellés et les autres tables.
- `?config=force` (ajouté à l'adresse du widget) ouvre la configuration sans attendre la confirmation de Grist : à réserver au propriétaire du document en cas de blocage ; ce n'est qu'un contrôle côté navigateur, la vraie protection reste les droits Grist. `?config=1` affiche seulement un bouton « Configurer le widget ».
- Le style repris de Grist ne lit que les réglages de **colonne**, pas ceux propres à une vue ; les règles conditionnelles sont lues au mieux.
- Progression : Grist calcule, le widget dessine ; il lit le format de la colonne (`widgetOptions`) pour décider pourcentage ou nombre.

## Pistes non faites
Content-Security-Policy, performances sur de très gros volumes (ajouts groupés dans le groupe de points, délai sur la recherche, itinéraire en une requête), choix des colonnes de la fiche liée, enregistrement d'une mission, regroupement des onglets de configuration, réglages par chemin (`data-p`) plutôt qu'un `case` par champ (gain estimé faible).

## Vocabulaire de l'interface
Les textes affichés suivent `GLOSSAIRE.md` (un mot par notion : bloc, volet, bandeau, réglages, symbole, badge, halo animé, info-bulle, itinéraire). Seuls les textes affichés ont changé : les noms internes (`cfg.encarts`, `pos_commune`, `iti_*`, `bulle`…) et les clés enregistrées restent inchangés, donc les anciennes configurations restent valables. Une valeur enregistrée qui était un texte affiché (« Dans un encart ») est toujours reconnue.
