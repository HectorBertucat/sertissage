# CLAUDE.md — Sertissage à Domicile

## Description du projet

Site vitrine statique pour un service de **sertissage de conserves à domicile** dans les **Hautes-Pyrénées** (65). Le propriétaire se déplace chez les clients avec son équipement professionnel pour sertir leurs boîtes de conserve. L'entreprise est certifiée **CTCPA** (Centre Technique de la Conservation des Produits Alimentaires).

### Activité

- Vente de boîtes de conserve vides (différentes tailles/diamètres)
- Sertissage à domicile sur rendez-vous (30 centimes/boîte)
- Option couvercles à ouverture facile (+10 centimes)
- Présence sur les marchés de Tarbes (jeudi) et Bagnères de Bigorre (samedi)
- Contact : 06 24 78 24 24 / contact@sertissage-conserve.fr
- Domaine : sertissage-conserve.fr

### Cible utilisateurs

Chasseurs et particuliers des Hautes-Pyrénées, **peu expérimentés en informatique**. L'interface doit être très claire, avec des boutons larges, un bon contraste, et une navigation simple sur mobile comme sur desktop.

---

## Structure du site

### Pages publiques (indexées)

| Fichier | Rôle |
|---|---|
| `index.html` | Page d'accueil — présentation, étapes, services, tarifs, configurateur simplifié, actualités, vidéo, contact |
| `blog/template.html` | Template à dupliquer pour créer des articles de blog |
| `blog/*.html` | Articles de blog (à créer) |

### Pages non publiques (noindex)

| Fichier | Rôle |
|---|---|
| `configurateur.html` | Page admin — gestion du bandeau d'information + configurateur complet de commande |

### Ressources

| Dossier/Fichier | Rôle |
|---|---|
| `css/main.css` | Design system centralisé (variables CSS, composants, responsive) |
| `css/fonts.css` | Icon font legacy (non utilisé dans le nouveau design) |
| `css/bootstrap.css`, `css/style.css`, etc. | Anciens fichiers CSS (non chargés, conservés pour référence) |
| `js/*.js` | Anciens fichiers JS (jQuery, Bootstrap — non chargés) |
| `images/car.png` | Logo/mascotte (illustration camionnette) |
| `images/actu1.jpg`, `actu2.jpg` | Photos articles de presse |
| `php/contact.php` | Traitement formulaire de contact (envoi email) |
| `php/banner.php` | API GET/POST pour la configuration du bandeau |
| `data/banner.json` | Stockage de la config du bandeau |
| `robots.txt` | Règles d'indexation |
| `.htaccess` | Redirection HTTP → HTTPS |

---

## Stack technique

- **HTML5 sémantique** + **CSS moderne** (custom properties, flexbox, grid)
- **Vanilla JavaScript** (aucune dépendance, pas de framework)
- **Police** : Inter (Google Fonts)
- **PHP** : formulaire de contact + API bandeau (fichiers minimaux)
- **Hébergement** : OVH mutualisé classique — pas de build step, pas de SSR

### Design system (`css/main.css`)

- Couleur primaire : `#e74c3c` (rouge — **ne pas changer**, imposé par la charte)
- Couleur primaire foncée : `#c0392b`
- Texte : `#1f2937` (contraste élevé)
- Nommage BEM-like : `.section__title`, `.card__icon`, `.btn--primary`
- Breakpoints responsive : 1024px, 768px, 480px
- Touch-friendly : min-height 48px sur tous les éléments interactifs

---

## Déploiement sur OVH

1. **Connexion FTP** : se connecter au serveur OVH via FTP (FileZilla ou autre)
2. **Upload** : copier tous les fichiers du projet dans le répertoire `www/` (ou la racine du domaine)
3. **Vérification** :
   - `https://sertissage-conserve.fr/` → page d'accueil
   - `https://sertissage-conserve.fr/configurateur.html` → page admin (accessible par URL uniquement)
   - Le formulaire de contact nécessite PHP (actif par défaut sur OVH mutualisé)
   - Le bandeau nécessite que le dossier `data/` soit accessible en écriture par PHP

### Fichiers à NE PAS uploader

- `.git/`, `.gitignore`, `.DS_Store`
- `CLAUDE.md` (documentation interne)
- Fichiers de screenshot temporaires

---

## Configurateur public vs admin

### Configurateur public (dans `index.html`, section `#calculateur`)

- Version simplifiée pour les visiteurs
- Permet d'estimer le prix d'une commande
- CTA vers le téléphone ou le formulaire de contact pour commander
- Indexé par les moteurs de recherche

### Configurateur admin (`configurateur.html`)

- Accès par URL directe uniquement (pas de lien dans la navigation)
- Contient la gestion du bandeau d'information (toggle on/off + texte)
- Contient le configurateur complet de commande
- Protégé par `<meta name="robots" content="noindex, nofollow">` et `robots.txt`
- Pas d'authentification serveur (protection par obscurité uniquement)

---

## Créer un article de blog

1. Copier `blog/template.html` → `blog/mon-article.html`
2. Modifier dans le `<head>` :
   - `<title>` (max ~60 caractères)
   - `<meta name="description">` (max ~155 caractères)
   - `<link rel="canonical">` (URL complète de l'article)
   - Les balises Open Graph (`og:title`, `og:description`, `og:image`, `og:url`)
   - Le JSON-LD (`headline`, `description`, `datePublished`, `dateModified`, `image`)
3. Modifier dans le `<body>` :
   - Le breadcrumb (dernier élément = titre court de l'article)
   - Le `<h1>` et la `<time>`
   - Le contenu dans `.article-content`
4. Placer les images dans `blog/images/`
5. Éléments disponibles : `<h2>`, `<h3>`, `<p>`, `<ul>`, `<ol>`, `<blockquote>`, `<table>`, `<figure>` + `<img>` + `<figcaption>`, `<strong>`, `<em>`

---

## Checklist SEO / Accessibilité

### SEO
- [ ] `<title>` unique par page, max 60 caractères, mot-clé principal en premier
- [ ] `<meta description>` unique, max 155 caractères, incluant un appel à l'action
- [ ] `<link rel="canonical">` sur chaque page
- [ ] Balises Open Graph renseignées
- [ ] Structured data JSON-LD (LocalBusiness sur l'accueil, Article sur les posts)
- [ ] Balises `<h1>` à `<h3>` hiérarchiques (un seul `<h1>` par page)
- [ ] Images avec `alt` descriptif, `loading="lazy"`, `width`/`height`
- [ ] URLs propres et descriptives (ex: `blog/comment-faire-ses-conserves.html`)
- [ ] Liens internes entre pages (maillage)
- [ ] `robots.txt` et sitemap.xml (sitemap à créer si besoin)

### Accessibilité
- [ ] Contraste texte/fond minimum 4.5:1 (WCAG AA)
- [ ] Skip link présent (`Aller au contenu principal`)
- [ ] Labels sur tous les champs de formulaire (`<label>` ou `aria-label`)
- [ ] `aria-expanded` sur les toggles (menu mobile)
- [ ] Focus visible sur tous les éléments interactifs (`:focus-visible`)
- [ ] Zones tactiles minimum 48x48px
- [ ] Texte lisible sans zoom (16px minimum)
- [ ] Navigation au clavier fonctionnelle

---

## Conventions de développement

### Commits Git
- Messages en français, descriptifs
- Pas de mention de co-auteur automatique
- Format : une ligne de résumé + détails si nécessaire

### Code
- Accents français obligatoires dans tout le texte visible (à, é, è, ê, ç, î, ô, ù, etc.)
- Symbole `€` (pas "EUR") pour les prix affichés
- Pas d'`innerHTML` avec des données dynamiques — utiliser `textContent` ou `createElement`
- CSS : utiliser les variables du design system (`var(--color-primary)`, etc.)
- JS : vanilla uniquement, pas de dépendances externes
- HTML : sémantique (header, nav, main, section, article, footer)

### Fichiers
- Ne pas créer de fichiers inutiles
- Ne pas ajouter de dépendances npm/node
- Garder la compatibilité hébergement OVH mutualisé (pas de build step)
