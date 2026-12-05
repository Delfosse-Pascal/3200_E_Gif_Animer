# 3200 GIF Animés — Galerie hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3200_E_Gif_Animer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3200_E_Gif_Animer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 32 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique **hors-ligne** (HTML/CSS/JS pur, sans framework), navigable depuis le système
de fichiers local (`file://`). Thème visuel **004 — Observatoire météo de haute altitude**
(froid clair, bleu acier, orange sécurité, motifs d'isobares / lignes de vent).

---

## 1. Ouverture locale

Double-cliquez sur **`index.html`** à la racine. Aucune connexion Internet n'est nécessaire :
tout le CSS et le JavaScript de l'interface est **inliné dans chaque page**. Les ressources
externes (favicon, feuilles de style et script du site de Pascal Delfosse) sont un simple
**enrichissement** : si elles sont injoignables, elles échouent silencieusement
(`onerror="this.remove()"`) sans casser la page.

Compatibilité : Chrome, Firefox, Edge récents.

---

## 2. Structure du site

```
/
├── index.html                  ← Accueil racine (tuiles vers les 33 collections)
├── README.md                   ← ce fichier
├── _menu_targets.json          ← mémoire de build (mapping du menu, EXCLU du livrable, cf. §6)
│
├── image/
│   ├── 01/
│   │   ├── index.html          ← galerie 01, GIF 1 à 50  (page 1/2)
│   │   └── page-2.html         ← galerie 01, GIF 51 à 100 (page 2/2)
│   ├── 02/  …  index.html + page-2.html
│   │   …
│   └── 32/  …  index.html + page-2.html
│
└── musique/
    └── index.html              ← lecteur audio (7 morceaux MP3)
```

- **32 galeries** de **100 GIF** chacune. Comme chaque dossier dépasse 50 médias, il est
  paginé en **2 pages de 50** (`index.html` + `page-2.html`), avec navigation
  « ‹ Précédent · 1 · 2 · Suivant › » ; la page courante est non-cliquable.
- **1 lecteur musique** (7 fichiers MP3).
- Chaque page possède une **mise en page distincte** : forme des tuiles (cercle, hexagone,
  losange, trapèze, rectangle, carré), gradient d'en-tête et motif d'arrière-plan varient.

---

## 3. Fonctionnalités

### Trois menus (centrés, ordre fixe)
1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site de Pascal Delfosse,
   ouvertes dans un nouvel onglet (`target="_blank" rel="noopener"`). Voir la table §5.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) :
   - **Musique** — ouvre le lecteur dans une fenêtre détachée
     (`480×380`, persistante pendant la navigation).
   - **Police** — cycle de **5 polices** (Special Elite, Courier, Georgia, Trebuchet,
     Verdana), mémorisé via `localStorage["font-idx"]`. Le bouton affiche la police courante.
   - **Accueil** — lien relatif vers la racine.
   - **Mode clair / sombre** — bascule `data-theme`, mémorisé via `localStorage["theme"]`.

> Le centrage horizontal des trois menus est verrouillé sur **trois couches** : règles CSS
> `!important`, attribut `style=""` en ligne, et application JavaScript one-shot
> (`element.style.setProperty(..., 'important')`) au `DOMContentLoaded`.

### Galeries
- Grille adaptative `repeat(auto-fill, minmax(180px, 1fr))`.
- Sous chaque GIF : **nom du fichier**, **taille** (Ko/Mo) et **dimensions** (px, lues dans
  l'en-tête GIF).
- **Lightbox** plein écran : clic sur une vignette pour ouvrir ; **flèches** ← → pour naviguer
  (avec bouclage), **Échap** pour fermer.

### Lecteur musique
- Lecteur HTML5 natif `preload="none"`, playlist cliquable, enchaînement automatique.
- Ouvert via le bouton **Musique**, il joue dans une fenêtre séparée nommée `lecteurMusique`
  qui **persiste** pendant que vous naviguez (l'audio ne s'interrompt pas).

### Comportement JavaScript
- **Délégation d'événements** unique sur `document` (un seul gestionnaire de clic, un seul de
  clavier) : robuste même si un script externe réécrit le DOM.
- Persistance `localStorage` encapsulée dans `try/catch` (compatible `file://`).
- Aucun `MutationObserver`, aucun `cssText +=`, aucune cascade de `setTimeout`, aucun
  `setInterval`, aucun `document.write`.

---

## 4. Notes sur les ressources externes

Injectées dans le `<head>` de chaque page, toutes en échec silencieux :

| Ressource | Décision | Raison |
|---|---|---|
| `…/Site_Web/favicondepascal.png` / `.ico` | **gardée** | Inoffensif. |
| `…/Site_Web/style.css`, `basedusite.css` | **gardée** | Cosmétique ; `onerror="this.remove()"`. |
| `…/Site_Web/script.js` | **gardée + délégation** | Ajoute des icônes au menu social et réécrit `document.title`. Possède un `MutationObserver` (sur `childList`) — sans effet destructeur sur `<header>/<nav>/<main>`. Le menu social est protégé par CSS `!important` pour rester lisible. |
| `…/Site_Web/menu.js` | **EXCLUE** | Exécute `header.innerHTML = menu + header.innerHTML` : injecterait un menu étranger dans la barre d'outils. Remplacé par le menu inline. |

Hors-ligne, ces ressources ne se chargent pas ; le site reste **intégralement fonctionnel**
(centrage, thème, police, lightbox, lecteur) grâce au code inliné. Vérifié en retirant les
6 balises `filedn.eu` : le centrage et la lisibilité tiennent.

---

## 5. Menu principal — table de cibles vérifiée

Source de vérité : `index_links.js` (catalogue du site Pascal Delfosse). Chaque cible a été
résolue en pré-flight (WebFetch → page HTML valide, pas de 404). Vérifié le **2026-06-03**.

| Label menu | URL retenue | Statut | Source du mapping |
|---|---|---|---|
| Accueil | `…/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 (HTML valide) | racine |
| Menu Rapide | `…/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 (HTML valide) | **fallback racine documenté** (aucun équivalent réel) |
| Aleatoire | `…/sitealeatoire/index.html` | 200 | `index_links.js` |
| Mes Bannieres | `…/Les_Bannieres_De_Pascal/index.html` | 200 | `index_links.js` |
| Musique Pascal | `…/La_Musique_Libre/index.html` | 200 | `index_links.js` |
| Menu Sociaux | `…/menusociaux/index.html` | 200 | `index_links.js` |
| Mon Arts | `…/Les_Toiles_De_Pascal/index.html` | 200 | `index_links.js` |
| Video en ligne | `…/Video_En_Ligne/index.html` | 200 | `index_links.js` |
| Clips Video | `…/clipenligne/index.html` | 200 | `index_links.js` |
| Folie De Pascal | `…/Index_De_Folie_De_Pascal/index.html` | 200 | `index_links.js` |
| Illution Optique | `…/300_illusions_Optiques/index.html` | 200 | `index_links.js` |

*(base = `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`)*

Le fichier **`_menu_targets.json`** conserve ce mapping entre deux builds. Il est
**préfixé `_`** pour signaler son exclusion du livrable (ce n'est pas une page du site).

---

## 6. Curseurs

**Non applicable** : ce dossier ne contient ni `.cur` ni `.ani`. (Si de tels fichiers étaient
ajoutés, une page dédiée listerait les téléchargements avec les instructions d'installation
Windows : Paramètres → Périphériques → Souris → Options supplémentaires → Pointeurs → Parcourir.)

---

## 7. Récapitulatif chiffré

| | Quantité |
|---|---|
| **Médias indexés** | **3 207** (3 200 GIF + 7 MP3) |
| **Pages HTML** | **66** (1 racine + 64 galeries + 1 musique) |
| **Collections** | **33** (32 galeries GIF + 1 lecteur musique) |

Build **déterministe / idempotent** : une régénération produit un résultat strictement
identique (vérifié par hachage). Encodage **UTF-8 sans BOM**, `<html lang="fr">`,
liens internes en chemins relatifs (espaces encodés via `quote`).
