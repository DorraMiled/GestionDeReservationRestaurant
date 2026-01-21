# Système de Réservation de Restaurant

Un système de gestion de réservations de restaurant développé avec Laravel et Tailwind CSS.

## 📋 Description

Ce projet est une application web complète permettant la gestion des réservations dans un restaurant. Il offre une interface intuitive pour les clients pour réserver des tables et une interface d'administration pour gérer les réservations, les menus, les tables et les messages.

## ✨ Fonctionnalités

- **Gestion des réservations** : Création, modification et annulation de réservations
- **Gestion des tables** : Administration des tables avec différents statuts et emplacements
- **Gestion des menus** : Catalogue de plats organisé par catégories
- **Système de messages** : Communication entre clients et administration
- **Interface d'administration** : Dashboard complet pour gérer toutes les fonctionnalités
- **Authentification** : Système de connexion sécurisé pour les administrateurs

## 🛠️ Technologies Utilisées

- **Framework Backend** : Laravel 10.x
- **Framework Frontend** : Tailwind CSS
- **Base de données** : MySQL
- **Build Tool** : Vite
- **PHP** : 8.1+
- **Testing** : Pest PHP

## 📦 Prérequis

Avant d'installer ce projet, assurez-vous d'avoir :

- PHP >= 8.1
- Composer
- Node.js et NPM
- MySQL ou MariaDB
- Git

## 🚀 Installation

1. **Cloner le repository**
```bash
git clone <url-du-repository>
cd reservation-restaurant
```

2. **Installer les dépendances PHP**
```bash
composer install
```

3. **Installer les dépendances JavaScript**
```bash
npm install
```

4. **Configurer l'environnement**
```bash
cp .env.example .env
php artisan key:generate
```

5. **Configurer la base de données**

Éditez le fichier `.env` avec vos paramètres de base de données :
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=reservation_restaurant
DB_USERNAME=votre_utilisateur
DB_PASSWORD=votre_mot_de_passe
```

6. **Créer la base de données**
```bash
mysql -u root -p
CREATE DATABASE reservation_restaurant;
exit;
```

7. **Exécuter les migrations**
```bash
php artisan migrate
```

8. **Peupler la base de données (optionnel)**
```bash
php artisan db:seed
```

9. **Compiler les assets**

Pour le développement :
```bash
npm run dev
```

Pour la production :
```bash
npm run build
```

10. **Lancer le serveur de développement**
```bash
php artisan serve
```

L'application sera accessible à l'adresse : `http://localhost:8000`

## 📁 Structure du Projet

```
├── app/
│   ├── Models/          # Modèles Eloquent
│   ├── Http/
│   │   ├── Controllers/ # Contrôleurs
│   │   ├── Requests/    # Validation des requêtes
│   │   └── Middleware/  # Middlewares personnalisés
│   ├── Enums/           # Énumérations (TableStatus, TableLocation)
│   └── Rules/           # Règles de validation personnalisées
├── database/
│   ├── migrations/      # Fichiers de migration
│   └── seeders/         # Seeders pour peupler la base
├── resources/
│   ├── views/           # Vues Blade
│   ├── css/             # Fichiers CSS
│   └── js/              # Fichiers JavaScript
├── routes/
│   ├── web.php          # Routes web
│   ├── api.php          # Routes API
│   └── auth.php         # Routes d'authentification
├── public/              # Fichiers publics accessibles
└── tests/               # Tests unitaires et fonctionnels
```

## 🗃️ Modèles de Données

### Table
- Gestion des tables du restaurant
- Statuts : Disponible, Indisponible, Réservée
- Emplacements : Intérieur, Extérieur, Terrasse

### Reservation
- Informations de réservation
- Relations avec les tables et les clients
- Validation des dates et heures

### Menu
- Carte des plats
- Organisation par catégories
- Prix et descriptions

### Categorie
- Catégories de plats (Entrées, Plats, Desserts, etc.)

### Message
- Système de messagerie client-restaurant

## 🧪 Tests

Pour exécuter les tests :

```bash
# Tous les tests
php artisan test

# Tests spécifiques avec Pest
./vendor/bin/pest

# Tests avec couverture
./vendor/bin/pest --coverage
```

## 🔐 Sécurité

- Authentification avec Laravel Sanctum
- Protection CSRF activée
- Validation des entrées utilisateur
- Règles de validation personnalisées pour les dates et heures

## 🌐 Déploiement

Pour déployer en production :

1. Configurer les variables d'environnement de production
2. Compiler les assets : `npm run build`
3. Optimiser l'application :
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
composer install --optimize-autoloader --no-dev
```

## 📝 License

Ce projet est sous license MIT.

## 👥 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou soumettre une pull request.

## 📞 Support

Pour toute question ou problème, veuillez ouvrir une issue sur le repository.

---

Développé avec ❤️ en utilisant Laravel
