# Riad Zaâfrane — Landing page d'un riad marocain

Correction du projet **« Landing page d'un riad marocain »** (niveau débutant).
Page vitrine responsive d'un riad fictif à Marrakech, en **HTML et CSS uniquement** : aucun framework, aucun JavaScript.

**Voir le site en ligne : https://anas-mounchit.github.io/Landing-page-d-un-riad-marocain/**

![Capture de la page d'accueil sur ordinateur](docs/capture-accueil.jpg)

![Capture de la page sur téléphone](docs/capture-mobile.jpg)

<details>
<summary>Voir la page complète sur ordinateur</summary>

![Capture de la page complète sur ordinateur](docs/capture-ordinateur.jpg)

</details>

---

## Ce que contient la page

| Section | Balises | Mise en page |
| --- | --- | --- |
| Header + menu | `header`, `nav`, `ul` | Flexbox, header collant (`position: sticky`) |
| Accueil | `section#accueil`, `h1` | image de fond + dégradé, Flexbox en colonne |
| Galerie | `figure`, `figcaption` | CSS Grid avec `grid-template-areas` |
| Chambres | `article` | Grid pour la rangée, Flexbox dans chaque carte |
| Avis clients | `figure`, `blockquote` | Grid à 3 colonnes |
| Contact | `form`, `label`, `iframe`, `address` | Grid (formulaire + carte Google Maps) |
| Footer | `footer` | Grid à 4 colonnes |

Responsive : deux media queries, **960px** (tablette) et **600px** (téléphone).

## Structure du projet

```
├── index.html          → toute la structure de la page
├── style.css           → tous les styles, découpés en 15 parties commentées
├── images/             → 8 photos libres de droits (Unsplash)
└── docs/
    ├── maquette.svg    → la maquette dessinée avant de coder
    └── capture-*.jpg   → captures d'écran pour ce README
```

## La maquette de départ

Avant d'écrire une ligne de code, on dessine la page : quelles sections, dans quel ordre, et comment elles s'empilent sur téléphone.

![Maquette ordinateur et téléphone](docs/maquette.svg)

## Les étapes, commit par commit

Chaque étape du projet correspond à un commit. Ouvre l'[historique des commits](https://github.com/anas-mounchit/Landing-page-d-un-riad-marocain/commits/main) pour voir le code évoluer étape par étape.

1. Créer `index.html`, `style.css` et le dossier `images`
2. Dessiner la maquette
3. Écrire la structure HTML sémantique **sans style**
4. Relier le CSS : couleurs, polices, marges (variables CSS dans `:root`)
5. Header et navigation en **Flexbox**
6. Section d'accueil : image de fond, titre, bouton « Réserver »
7. Galerie en **CSS Grid**
8. Chambres en cartes (photo, nom, prix par nuit)
9. Avis clients et formulaire de contact
10. Carte **Google Maps** intégrée
11. Footer : coordonnées et réseaux sociaux
12. **Media queries** tablette et téléphone
13. Vérification des textes alternatifs et de l'accessibilité
14. README + publication sur GitHub Pages

## Points à retenir

- **Les variables CSS** (`--terre`, `--safran`…) : on change une couleur à un seul endroit, et elle change partout sur la page.
- **`grid-template-areas`** : on « dessine » la grille avec des noms, puis on la redessine dans chaque media query. C'est le moyen le plus lisible de faire une galerie qui change de forme.
- **`margin-top: auto` dans une colonne Flexbox** : il pousse le prix en bas de chaque carte de chambre, quelle que soit la longueur du texte.
- **`object-fit: cover`** : la photo remplit son cadre sans être déformée.
- **`border-radius: 999px 999px 0 0`** : la forme d'arche marocaine utilisée sur les photos.
- **`clamp()`** : des titres qui grandissent avec l'écran, entre une taille minimale et une taille maximale, sans media query.

## Accessibilité

- Chaque image a un texte alternatif (`alt`) qui décrit vraiment la photo.
- Chaque champ du formulaire a un `label` relié par `for` / `id`.
- La carte (`iframe`) a un `title`.
- Un lien « Aller au contenu » apparaît quand on navigue au clavier (touche Tab).
- Le focus clavier est visible, et les animations sont coupées si le système le demande (`prefers-reduced-motion`).

## Intégrer une carte Google Maps

Sur [Google Maps](https://www.google.com/maps), cherche l'adresse, puis clique sur **Partager → Intégrer une carte → Copier le code HTML**.
Colle l'`<iframe>` dans ta page, puis ajoute-lui un attribut `title` pour l'accessibilité.

## Publier sur GitHub Pages

1. Pousse ton code sur la branche `main`.
2. Sur GitHub, ouvre ton dépôt, puis **Settings → Pages**.
3. Dans *Build and deployment*, choisis **Source : Deploy from a branch**, la branche **`main`** et le dossier **`/ (root)`**, puis **Save**.
4. Attends une à deux minutes : le lien `https://<ton-pseudo>.github.io/<nom-du-depot>/` apparaît en haut de la page.

Le fichier doit s'appeler exactement `index.html` et se trouver à la racine du dépôt.

## Tester en local

Ouvre simplement `index.html` dans ton navigateur. Pour tester le responsive, appuie sur `F12` puis `Ctrl + Maj + M` (mode appareil) dans Chrome ou Edge, et teste aussi sur ton vrai téléphone une fois le site en ligne.

## Crédits

- Photos : [Unsplash](https://unsplash.com) (licence Unsplash, utilisation libre).
- Polices : [Gloock](https://fonts.google.com/specimen/Gloock), [Karla](https://fonts.google.com/specimen/Karla) et [Reem Kufi](https://fonts.google.com/specimen/Reem+Kufi) (Google Fonts).
- Le Riad Zaâfrane, son adresse, ses avis et ses contacts sont **fictifs**.
