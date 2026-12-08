<p align="center"><a href="https://oppdrag.tech/"><img src="https://raw.githubusercontent.com/ForOppdrag/oppdrag-brand-assets/main/svg/01-icone-transparente.svg" width="100" alt="Oppdrag.tech"></a></p>

# Oppdrag.tech — première version du site institutionnel (legacy)

Ce dépôt conserve la première version Laravel du site institutionnel d'Oppdrag.tech, bureau d'études et éditeur de solutions technologiques spécialisé en intelligence artificielle, data science et génie logiciel. Il documente une étape historique de développement et ne doit pas être confondu avec le code de la version actuelle du site.

Site officiel : [oppdrag.tech](https://oppdrag.tech/) · [Profil GitHub](https://github.com/ForOppdrag)

## Périmètre du dépôt

Présentation de l'entreprise, pages institutionnelles, formulaire de contact et inscription à la newsletter. Le code de Mnemo et des autres produits propriétaires n'est pas distribué dans ce dépôt.

## Stack technique

| Composant | Technologie |
| --- | --- |
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | Blade, Vite 6, Tailwind CSS 4 |
| Données locales | SQLite (configuration d'exemple) |
| Tests | PHPUnit 11, Laravel test runner |
| Déploiement | GitHub Actions / OVH |

## Démarrage local

Prérequis : PHP compatible avec les dépendances Composer, Composer, Node.js 20 (version utilisée dans le workflow), npm et les extensions PHP requises.

```bash
git clone https://github.com/ForOppdrag/landing-page.git
cd landing-page
composer install
npm ci
```

Copier `.env.example` vers `.env` et adapter les paramètres à l'environnement local.

```bash
php artisan key:generate
```

Pour la configuration SQLite par défaut, créer le fichier `database/database.sqlite` s'il n'existe pas, puis lancer :

```bash
php artisan migrate
composer run dev
```

Le serveur Laravel est normalement accessible à l'adresse http://localhost:8000. Configurer un transport de mail de test avant d'essayer les formulaires ; ne pas utiliser de données personnelles réelles.

## Vérifications

```bash
composer test
npm run build
```

Ces commandes correspondent aux scripts du dépôt. Elles ne constituent pas une attestation de sécurité ni un benchmark du site.

## Architecture

- `app/` : logique applicative et contrôleurs
- `routes/` : routage
- `resources/` : vues et ressources frontend
- `database/` : migrations et configuration locale
- `tests/` : tests applicatifs
- `.github/workflows/` : automatisation du déploiement

## Déploiement et sécurité

Le workflow `deploy-ovh.yml` se déclenche sur les pushes vers `main`. Vérifier sa cible et son état avant toute fusion ; ne pas supposer que ce dépôt historique est le site actuellement en production. Ne pas publier de fichier `.env`, de jeton ou de données de production. Pour signaler une vulnérabilité, contacter [contact@oppdrag.tech](mailto:contact@oppdrag.tech) en privé.

## Licences

Laravel est distribué sous licence MIT. Les conditions propres aux contenus et éléments de marque Oppdrag.tech ne sont pas modifiées par ce README. Consulter [oppdrag-brand-assets](https://github.com/ForOppdrag/oppdrag-brand-assets) pour les ressources graphiques et leurs conditions d'utilisation.

Documentation du framework : [Laravel](https://laravel.com/docs).
