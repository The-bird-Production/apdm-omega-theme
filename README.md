# apdm-omega-theme

Thème [Omega CMS](https://github.com/The-bird-Production/Project-Omega-CMS) pour le meublé de tourisme **Au Pied du Morclan** ([aupieddumorclan.fr](https://aupieddumorclan.fr)).

## Installation

Depuis l'admin Omega CMS (`/admin/theme`), installez ce thème en donnant
son dépôt : `The-bird-Production/apdm-omega-theme`. L'installation
récupère la dernière release GitHub du dépôt.

### Après installation

Les 6 pages du site (`about-us`, `lodge`, `book`, `faq`, `contact`,
`webcam`) sont importées automatiquement à l'installation, avec un
contenu de démarrage qui reproduit la structure du vrai site — texte,
boutons, galerie, accordéon FAQ/équipement, widget de réservation,
webcam — entièrement composé de blocs standards de l'éditeur Omega (voir
[docs/plugin-and-theme-development.md](https://github.com/The-bird-Production/Project-Omega-CMS/blob/main/docs/plugin-and-theme-development.md)
pour le détail de ces blocs). Chaque page reste ensuite éditable
normalement depuis `/admin/page/edit/<slug>`, comme n'importe quelle
page Omega — il n'y a plus de "Modèle de page" à choisir, ni de mise en
page câblée en dur dans le thème : tout est du contenu.

**Une seule chose reste à faire à la main** : le menu principal
(`/admin/menu`, menu `main`) — les liens de navigation ne sont pas créés
automatiquement. Créez-les avec ces URLs :

- Accueil → `/`
- Qui sommes nous → `/about-us`
- Le logement → `/lodge`
- Réserver → `/book`
- FAQ → `/faq`
- Contact → `/contact`
- Webcam → `/webcam`

Réinstaller ou mettre à jour le thème ne touche jamais une page déjà
existante — seules les pages manquantes (jamais créées, ou supprimées
depuis) sont réimportées.

### Contenu de démarrage à personnaliser

Les photos de la galerie du logement, les textes des accordéons
d'équipement ("Cuisine", "Salon"...) et la photo "Qui sommes nous"
utilisent des images génériques fournies avec le thème — remplacez-les
par vos propres photos et textes directement dans l'éditeur, comme le
reste du contenu.

## Version 3.0 — refonte 2026

- **Design clair** (neige, ciel, sarcelle du logo, bois de mélèze), polices
  Big Shoulders Display / Figtree (Google Fonts).
- **Bouton ❄ Hiver / ☀ Été** dans le header : il bascule tout le site
  (couleurs, bannière vidéo ou photo, contenus saisonniers). Le choix du
  visiteur est mémorisé ; par défaut hiver d'octobre à avril, été de mai à
  septembre.
- **Header sticky** avec bouton « Réserver » (page `/book`) et menu mobile
  (offcanvas Bootstrap).
- **Footer** clair ; lien WhatsApp corrigé (`33767677333`, l'ancien numéro
  n'avait pas l'indicatif) ; l'adresse e-mail personnelle du lien
  « Signaler un bug » a été retirée.
- **Nouvelle page d'accueil** (`content/pages/home.json`) : bannière vidéo,
  chiffres clés, logement, emplacement, activités selon la saison,
  réservation, avis Airbnb + Google, FAQ courte, hôtes, derniers articles.
- **Blocs du thème** (`components/blocks.js`), disponibles dans l'éditeur :

| Bloc | Rôle | Réglages (formulaire sous le bloc dans l'éditeur) |
| --- | --- | --- |
| `apdmHero` | Bannière plein cadre : vidéo l'hiver, photo l'été, voile clair, titre, atouts, formulaire de dates, badge de note | titres hiver/été (`*mot*` = couleur), sous-titres, atouts, URLs vidéo/images, lien de réservation, note |
| `apdmFacts` | Bande de chiffres clés | une ligne par chiffre : `valeur\|libellé` |
| `apdmBand` | Conteneur : peint ses blocs enfants sur un fond pleine largeur | `tone` = `sky`, `sun` ou `paper`, `anchor` (ex. `avis`) |
| `apdmSeason` | Conteneur : ses blocs enfants ne s'affichent qu'en hiver **ou** qu'en été | `only` = `hiver` ou `ete` |
| `apdmSteps` | Étapes de réservation | une ligne par étape : `étiquette\|titre\|texte` |
| `apdmReviews` | Notes + cartes d'avis | `scores` : `Source\|note\|nb avis\|URL\|badge\|détails` ; `reviews` : `Source\|date\|nom\|texte` (`*` devant = mis en avant) |

Dans les listes, préfixez une ligne par `h:` (hiver) ou `e:` (été) pour ne
l'afficher que dans cette saison.

### Mettre à jour un site existant vers la 3.0

L'installeur n'écrase **jamais** une page existante. Sur
aupieddumorclan.fr, la page `home` existe déjà : après la mise à jour du
thème, le header, le footer, les couleurs et les polices changent tout de
suite sur toutes les pages, mais **l'accueil garde son ancien contenu**.
Pour obtenir la nouvelle page d'accueil :

1. dans `/admin/page`, renommez l'ancienne page `home` (ex. `home-2025`)
   pour la garder en sauvegarde, ou supprimez-la ;
2. réinstallez / mettez à jour le thème : `home.json` est alors importé.

Les blocs du thème et le nouveau `style.css` demandent un redémarrage de
`apps/web` (fait automatiquement par le superviseur après l'installation,
quelques minutes). Comme toute page contenant des blocs non standard,
l'accueil est rendu côté client (voir la doc Omega).

Menu conseillé (`/admin/menu`, menu `main`) : Le logement `/lodge`,
Réserver `/book`, Qui sommes-nous `/about-us`, FAQ `/faq`, Blog `/article`,
Webcam `/webcam`, Contact `/contact`.

## Version 3.2 — pages françaises et anglaises

Le thème contient désormais **toutes les pages du site, en français et en
anglais**, reprises du contenu en ligne (relevé le 9 décembre 2026),
nettoyées et mises à jour (réservation Tot-Ora, plus aucune mention
d'Amenitiz, de Chapka ni de PayPal) :

| Page | Français | Anglais |
| --- | --- | --- |
| Accueil | `content/pages/home.json` | `content/pages/en/home.json` |
| Le logement | `lodge.json` | `en/lodge.json` |
| Réserver (widget Tot-Ora) | `book.json` | `en/book.json` |
| FAQ | `faq.json` | `en/faq.json` |
| Qui sommes-nous | `about-us.json` | `en/about-us.json` |
| Contact | `contact.json` | `en/contact.json` |
| Webcam | `webcam.json` | `en/webcam.json` |

Les pages françaises sont à la racine de `content/pages/`, les pages
anglaises dans `content/pages/en/` (même nom de fichier = même adresse).

### Tout réimporter

1. Dans `/admin/page`, supprimez les anciennes pages (FR et EN). La page
   `home-2025` (ancienne sauvegarde) n'est pas reprise.
2. **Pages françaises** : Pages → Importer → « Pages du thème », langue
   **Français**, tout cocher, Importer (ou réinstallez le thème).
3. **Pages anglaises** :
   - avec un Omega CMS qui gère les dossiers de langue du thème (voir
     ci-dessous) : même écran, langue **English** ; elles sont aussi
     importées automatiquement à l'installation du thème ;
   - sinon : Pages → Importer → « Importer des fichiers », langue
     **English**, et choisissez les 7 fichiers de `content/pages/en/`.
     ⚠ Ne pas utiliser « Pages du thème » en English sans cette prise en
     charge : ce sont alors les pages françaises qui seraient importées
     en anglais.

La prise en charge de `content/pages/<langue>/` est une petite
modification d'Omega CMS (`PageImport.ts`, `InstallTheme.ts`,
`ImportPagesController.ts`) livrée à part (`omega-theme-pages-locale.patch`).

Le bloc `apdmSeason` accepte aussi `winter` / `summer` (en plus de
`hiver` / `ete`).

## Version 3.1 — réservation Tot-Ora

La réservation passe désormais par le **widget Tot-Ora** au lieu d'Amenitiz.

- Nouveau bloc **`apdmTotora`** (slash-menu de l'éditeur) : il affiche le
  calendrier de réservation Tot-Ora. Réglages : identifiant du widget
  (`wdg_jTbIstseH4E_hs_J` par défaut), domaine (`https://book.tot-ora.fr`),
  texte du lien de secours qui ouvre la réservation dans un nouvel onglet si
  le calendrier ne se charge pas (vide = masqué). Dans l'éditeur, un cadre
  remplace le calendrier ; il s'affiche sur le site publié.
- **Bannière (`apdmHero`)** : si « Réservation » est une ancre (`#reserver`,
  la valeur par défaut), la bannière affiche un bouton qui descend jusqu'au
  widget ; une URL complète (`https://…`) réaffiche l'ancien formulaire de
  dates.
- **Header** : le bouton « Réserver » mène à `/book`.
- **Contenu de démarrage** : `home.json` (section « Réserver » en deux
  colonnes : étapes + widget) et `book.json` (page Réserver avec le widget)
  ne mentionnent plus Amenitiz.

### Mettre à jour le site existant

Les pages déjà en base ne sont jamais écrasées par l'installeur. Après la
mise à jour du thème :

1. **`/book`** : dans `/admin/page/edit/book`, supprimez le bloc « Intégrer »
   qui pointe vers Amenitiz et insérez à la place un bloc `apdmTotora`
   (ou renommez/supprimez la page puis réinstallez le thème pour importer
   la nouvelle).
2. **Accueil** : dans le bloc bannière, remplacez le lien Amenitiz du champ
   « Réservation » par `#reserver` ; dans la bande « reserver », remplacez le
   bouton « Voir le calendrier et les tarifs » par un bloc `apdmTotora`
   (ou renommez la page `home` et réinstallez).

## Composants non éditables

Le logo, les photos de bannière, les icônes de paiement et les liens
CGU/CGV (`style/img/`, `style/doc/`) sont fournis en dur avec le
thème — ce sont des éléments de mise en page, pas du contenu éditorial.
Pour les changer, modifiez les fichiers du thème directement (nouvelle
release).
