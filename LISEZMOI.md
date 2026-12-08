# CIFI – widget carte pour Grist

Widget personnalisé (Leaflet) qui affiche sur une carte les lignes d'une table Grist (établissements, sites, contrôles…). Les points se colorent selon des règles que vous choisissez, avec popup, fiche détaillée, filtres, recherche, liste, suivi d'objectifs et préparation d'un itinéraire de mission. La carte se met à jour quand la table change.

Le dossier ne contient **aucune donnée** : uniquement des fichiers statiques (HTML, JavaScript, CSS). Les données restent dans Grist.

Version décrite ici : **165**. Elle a été testée avec des données fictives et un simulateur (voir `DEVELOPPEUR.md`) ; un essai réel dans votre Grist reste nécessaire avant tout usage.

---

## Contenu du dossier

```
cifi-carte/
├── index.html               le widget (un seul fichier)
├── lib/                     bibliothèques Leaflet (à remplir, étape 1)
├── telecharger-libs.ps1     script Windows
├── telecharger-libs.sh      script Linux / Mac
├── tests/                   vérifications automatiques
├── LISEZMOI.md              ce fichier
├── DEVELOPPEUR.md           note pour la personne qui reprend le code
└── REVUE_CODE.md            notes de revue de sécurité et de qualité
```

`indexer-icones.*` et `LICENCES-ICONES.md` ne servent plus : ils peuvent être supprimés.

---

## Partie 1 – Pour la personne qui publie (service informatique)

### Étape 1 – Remplir le dossier `lib` (une seule fois)
Sur un poste avec accès Internet :
- **Windows** : clic droit sur `telecharger-libs.ps1` > « Exécuter avec PowerShell ».
- **Linux / Mac** : `./telecharger-libs.sh`

Les scripts téléchargent Leaflet 1.9.4 et Leaflet.markercluster 1.5.3 depuis unpkg.com et ne font rien d'autre. Si le poste n'a pas Internet, récupérez les mêmes fichiers ailleurs et copiez-les dans `lib/` avec les mêmes noms. Comparez leur empreinte à celle des versions officielles avant de publier.

### Étape 2 – Publier le dossier en HTTPS
Déposez le dossier sur un espace qui sert des pages statiques (GitHub Pages, serveur interne…). Notez l'adresse finale, par exemple `https://votre-espace.exemple.fr/cifi-carte/index.html`.

### Points de vigilance
- **HTTPS obligatoire**, et accès sans authentification depuis le navigateur des utilisateurs.
- **Affichage dans un cadre** : Grist affiche le widget dans un iframe. Le serveur ne doit pas envoyer `X-Frame-Options: DENY` ni une directive CSP `frame-ancestors` qui exclurait votre instance Grist.
- **Adresse de Grist** : `index.html` charge `https://grist.numerique.gouv.fr/grist-plugin-api.js`. Si vous utilisez une autre instance, modifiez cette ligne.
- **Services contactés par le navigateur** : `data.geopf.fr` (fonds de carte, adresses, itinéraires, Géoplateforme IGN) et `geo.api.gouv.fr` (communes). Rien d'autre. Les coordonnées envoyées ne concernent que les étapes d'un itinéraire que l'utilisateur prépare, et les adresses ou communes qu'il tape. La liste des serveurs autorisés se trouve dans la constante `HOTES_OK` au début du script ; une adresse de service saisie dans la configuration n'est utilisée que si elle est en https **et** sur l'un de ces serveurs.
- **Accès complet** : le widget demande l'accès complet au document (nécessaire pour lister les colonnes, leurs libellés et les autres tables). À réserver à un widget hébergé sur un serveur de confiance. Le code a fait l'objet d'une revue (voir `REVUE_CODE.md`).

### Mise à jour
Remplacez `index.html` sur le serveur. Les utilisateurs voient la nouvelle version en rechargeant la page Grist (Ctrl+F5 si besoin). Le numéro de version s'affiche dans la carte.

---

## Partie 2 – Pour la personne qui configure (dans Grist)

1. Ouvrez votre document, puis **Ajouter nouveau > Ajouter un widget à la page**.
2. Choisissez **Personnalisé** et la table qui contient vos points.
3. Dans **Options du widget**, collez l'adresse du widget dans « Entrer l'URL personnalisée », puis choisissez **« Accès complet »**.
4. Dans le panneau de droite, associez les trois colonnes obligatoires : **Nom du point**, **Latitude**, **Longitude** (colonnes numériques).
5. Cliquez sur **« Ouvrir la configuration »** (panneau de droite). Tout le reste se règle dans cette fenêtre.

Si la configuration ne s'ouvre pas, c'est qu'elle est réservée aux personnes autorisées à modifier la structure du document (le widget attend la confirmation de Grist). En secours, ajoutez `?config=1` à l'adresse du widget pour afficher un bouton « Configurer le widget ».

### Les onglets de la configuration
| Onglet | À quoi il sert |
|---|---|
| **Points** | style par défaut, règles de couleur / forme / contenu / pastille / signal, taille, regroupement, liste des points (noms, pastille, tri), point sélectionné |
| **Popup** | colonnes affichées au clic sur un point |
| **Fiche** | sections de la fiche détaillée : listes de colonnes ou tableaux liés (lignes d'une autre table) |
| **Filtres** | recherche par nom, recherche de commune, filtres (cases, boutons, curseurs, listes), compteur |
| **Légende** | titre, tailles, aspect de la légende |
| **Encarts** | où se placent les éléments sur la carte : chaque encart est un bouton (titre, icône) qui ouvre un panneau |
| **Messages** | bandeaux temporaires affichés sur la carte |
| **Progression** | suivi d'objectifs : barres alimentées par une table Grist (Grist calcule, le widget dessine) |
| **Itinéraire** | titre du volet, avertissements, départ par position |
| **Barre de boutons** | boutons sur la carte : symbole et nom (affiché au survol) |
| **Général** | aides au survol, police, style de Grist, export et import de la configuration |

Principes à retenir :
- **Un bouton se règle là où il se trouve** : dans l'encart (titre, icône) ou dans la barre de boutons (symbole, nom). Pour un panneau d'encart contenant plusieurs éléments, les textes de ses boutons se règlent dans l'encart (« Boutons dans ce panneau »).
- **Glisser-déposer** : dans la configuration, les lignes repliables (colonnes, règles, filtres, sections, indicateurs…) se réordonnent en les glissant ; les boutons ▲ ▼ restent disponibles. Retirer une règle, un filtre, une section ou un indicateur demande une confirmation en deux clics.
- **Réinitialiser** : chaque onglet a son bouton « Réinitialiser cet onglet ».
- **Exporter / importer** : l'onglet Général permet de copier la configuration (texte) et de la coller dans un autre widget, pour réutiliser un même paramétrage.
- **Style de Grist** : l'option « Reprendre le style de Grist » (onglet Général) reprend couleurs, dates et nombres définis dans les colonnes de Grist.

### Suivi d'objectifs (progression)
Créez dans Grist une table (souvent une table de synthèse) qui calcule les valeurs ; le widget les dessine. Pour chaque indicateur on choisit la table, la colonne du nom de la barre, la colonne de la valeur, les paliers de couleur ou une couleur unique, et la légende. Le format d'affichage suit celui de la colonne dans Grist (pourcentage ou nombre). Un bouton permet de ne garder sur la carte que les points d'une barre choisie.

### Itinéraire de mission
On ajoute des points à l'itinéraire depuis leur popup ou leur fiche, on choisit départ et arrivée (adresse ou position), on réordonne par glisser-déposer, on peut optimiser l'ordre. « Valider la mission » donne une vue de lecture ; l'export (synthèse ou programmation complète) passe par l'impression du navigateur : choisir « Enregistrer au format PDF ». Rien n'est enregistré dans Grist : la mission disparaît au rechargement de la page.

---

## Partie 3 – Pour les utilisateurs

- Un clic sur un point ouvre un popup ; « Voir la fiche » ouvre le volet de détail (fermeture par ✕ ou la touche Échap).
- Recherche par nom ou par commune, filtres, liste des points : un clic dans la liste centre la carte et ouvre le popup.
- Pour relier la carte à une autre vue : sur le widget carte, utilisez « Sélectionner par » avec l'autre widget ; un clic sur un point sélectionne la ligne correspondante.
- Les points sans latitude / longitude valides ne s'affichent pas ; leur nombre est indiqué sur la carte.

### En cas de problème
| Constat | Cause probable |
|---|---|
| Le widget reste blanc | adresse incorrecte, ou dossier `lib` vide ou mal publié |
| « Associez les colonnes » | nom, latitude et longitude pas encore choisis |
| Fond de carte gris | `data.geopf.fr` bloqué sur le réseau, ou tuiles en cours de chargement |
| Aucun point | latitude / longitude vides, inversées, ou texte avec virgule |
| La configuration ne s'ouvre pas | droits insuffisants dans le document (voir plus haut) |
| Itinéraire impossible | `data.geopf.fr` inaccessible, ou adresse de service non autorisée (voir `HOTES_OK`) |

### Limites connues
- Le widget n'a pas été éprouvé sur de très grandes tables (plusieurs milliers de points) : les filtres et la liste (limitée à 5 000 lignes, sans message) peuvent ralentir.
- Les infobulles d'aide au survol ne s'affichent pas sur écran tactile.
- Le style repris de Grist ne lit que les réglages de colonne, pas ceux propres à une vue.
- Une mission d'itinéraire n'est pas conservée au rechargement.
