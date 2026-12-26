# Portfolio Nuxt 3 - One Page

Portfolio développeur web en mode one page avec scroll fluide entre les sections.

## 🚀 Technologies

- **Nuxt 3** - Framework Vue.js
- **Vue 3** - Composition API
- **Tailwind CSS** - Framework CSS utilitaire
- **Docker** - Conteneurisation
- **Font Awesome** (via Nuxt Icon) - Icônes

## 📦 Installation et démarrage avec Docker

### Mode développement

```bash
# Construire et démarrer le conteneur de développement
docker-compose up portfolio-dev

# Ou en mode détaché
docker-compose up -d portfolio-dev
```

L'application sera accessible sur http://localhost:3002

### Mode production

```bash
# Construire et démarrer le conteneur de production
docker-compose --profile production up portfolio-prod

# Ou en mode détaché
docker-compose --profile production up -d portfolio-prod
```

L'application sera accessible sur http://localhost:3001

### Commandes utiles

```bash
# Arrêter les conteneurs
docker-compose down

# Reconstruire les images
docker-compose build

# Voir les logs
docker-compose logs -f portfolio-dev

# Accéder au shell du conteneur
docker-compose exec portfolio-dev sh
```

## 🛠️ Installation locale (sans Docker)

```bash
# Installer les dépendances
npm install

# Démarrer en mode développement
npm run dev

# Construire pour la production
npm run build

# Prévisualiser la version de production
npm run preview
```

## ✉️ Formulaire de contact

L'envoi des messages utilise ces variables, à définir dans `.env` (requis par Docker Compose) :

```bash
NUXT_SMTP_HOST=
NUXT_SMTP_PORT=587
NUXT_SMTP_SECURE=false
NUXT_SMTP_USER=
NUXT_SMTP_PASS=
NUXT_CONTACT_EMAIL=
```

## 📁 Structure du projet

```
.
├── assets/          # Styles CSS et polices
├── components/      # Composants Vue
├── composables/     # Projets et thème
├── i18n/            # Traductions (fr, en)
├── layouts/         # Layouts Vue
├── pages/           # Pages de l'application (index.vue en one page)
├── server/api/      # Envoi du formulaire de contact
├── error.vue        # Page d'erreur (404...)
├── public/          # Fichiers publics statiques
├── Dockerfile       # Dockerfile pour la production
├── Dockerfile.dev   # Dockerfile pour le développement
└── docker-compose.yml # Configuration Docker Compose
```

## 🎨 Sections du portfolio

1. **Accueil** - Introduction avec animation de code
2. **Projets** - Liste des projets réalisés
3. **Parcours** - Expériences professionnelles
4. **Compétences** - Technologies maîtrisées
5. **CV** - Téléchargement et lien vers CV en ligne
6. **Contact** - Formulaire de contact

## 📝 Notes

- La navigation scrolle automatiquement vers les sections
- Le système détecte la section visible et met à jour la navigation
- Design responsive (mobile, tablette, desktop)
- Thème sombre par défaut, thème clair disponible
