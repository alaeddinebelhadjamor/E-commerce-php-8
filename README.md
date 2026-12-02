# E-commerce PHP

Site e-commerce en PHP (architecture MVC simplifiée) avec catalogue par catégories, inscription et connexion, panier en session, paiement PayPal (sandbox) et espace d'administration.

Le projet vend des bouteilles d'huile d'olive aromatisées (basilic, ail, piment, romarin, citron...). Les images fournies sont dans `assets/img/` et `uploads/`.

## Fonctionnalités

**Côté client**
- Page d'accueil listant les produits.
- Navigation par catégorie et fiche détaillée d'un produit.
- Création de compte et connexion / déconnexion (sessions PHP).
- Panier : ajout d'un produit, quantité incrémentée si déjà présent, suppression d'une ligne.
- Paiement via le bouton PayPal Checkout (mode sandbox), puis page de remerciement.

**Côté administration** (`/index.php/admin/...`)
- Gestion des **catégories** : liste, ajout, suppression, import CSV.
- Gestion des **produits** : liste, ajout (avec image envoyée dans `uploads/`), suppression.
- Gestion des **utilisateurs** et des **administrateurs** : liste, ajout, suppression, import CSV.

## Technologies

- PHP (PDO / MySQL)
- Bootstrap 4 (fichiers locaux dans `assets/`)
- PayPal Checkout (`checkout.js`, API REST v1)
- Format CSV pour les imports (`data/`)

## Structure du projet

```
.
├── index.php          # Point d'entrée et routeur (selon l'URL)
├── controllers.php    # Contrôleurs : une fonction par action
├── config.php         # Connexion à la base de données (PDO)
├── paypal.php         # Classe PaypalExpress (validation d'un paiement)
├── pay.php            # Ancien script de retour de paiement
├── front/             # Vues côté client (accueil, produits, panier, login...)
├── admin/             # Vues d'administration
├── _partials/         # Header, header admin et footer
├── assets/            # CSS, JS et images
├── uploads/           # Images des produits ajoutés depuis l'admin
└── data/              # Exemples de fichiers CSV à importer
```

## Routes

Toutes les routes passent par `index.php` (par exemple `/index.php/panier`).

| Route | Action |
|---|---|
| `/index.php` | Accueil |
| `/index.php/products?id=` | Produits d'une catégorie |
| `/index.php/product?id=` | Fiche produit |
| `/index.php/register`, `/login`, `/logout` | Compte utilisateur |
| `/index.php/panier`, `/panier/add?id=`, `/panier/del?id=` | Panier |
| `/index.php/pay`, `/thanks` | Paiement et confirmation |
| `/index.php/admin/index` | Accueil de l'administration |
| `/index.php/admin/categories`, `/category/add`, `/category/del`, `/categories/import` | Catégories |
| `/index.php/admin/products`, `/products/add`, `/product/del` | Produits |
| `/index.php/admin/users`, `/admins`, `/user/add`, `/user/del`, `/user/import` | Utilisateurs |

## Installation

### Prérequis

- PHP 7.4 ou supérieur, avec les extensions `pdo_mysql` et `curl`
- MySQL ou MariaDB

### Étapes

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/alaeddinebelhadjamor/E-commerce-php-8.git
   cd E-commerce-php-8
   ```
2. Créer la base de données `ecommerce` et ses tables (utilisateurs, catégories, produits).
3. Adapter les identifiants de connexion dans `config.php` :
   ```php
   $host = 'localhost';
   $db_name = 'ecommerce';
   $username = 'root';
   $password = 'root';
   ```
4. Renseigner vos clés PayPal sandbox dans `paypal.php` (`PAYPAL_API_CLIENT_ID`, `PAYPAL_API_SECRET`) et dans `front/panier.php` (`client: { sandbox: '...' }`). Elles valent actuellement `changer moi`.
5. Vérifier que le dossier `uploads/` est accessible en écriture.
6. Adapter la balise `<base href="http://localhost:8888/">` de `_partials/header.php` à votre adresse, puis lancer le serveur :
   ```bash
   php -S localhost:8888
   ```
7. Ouvrir <http://localhost:8888/index.php>.

## Import CSV

Depuis l'administration, vous pouvez importer des fichiers CSV dont la première ligne (en-têtes) est ignorée :

- **Catégories** (`data/categories.csv`) : une colonne `name`.
- **Utilisateurs** (`data/users.csv`) : colonnes `email`, `password`, `admin` (1 pour un administrateur, 0 pour un client).

## Points à corriger avant une mise en ligne

Ce projet est une base pédagogique. Les points suivants sont importants :

- **Fichiers manquants** : `index.php` inclut `modele.php` (fonctions `get_products()`, `set_user()`, etc.), qui n'est pas présent dans le dépôt, tout comme le script SQL de création des tables. Sans eux, le site ne démarre pas.
- **Accès à l'administration** : les routes `/admin/...` ne vérifient pas que l'utilisateur est connecté et administrateur. Il faut contrôler `$_SESSION['logged']` et le rôle admin avant chaque action.
- **Suppressions via GET** : les liens de suppression sont des requêtes GET sans protection CSRF. Passez à des formulaires POST avec jeton.
- **Mots de passe** : `data/users.csv` contient des mots de passe en clair. Utilisez `password_hash()` et `password_verify()`, et ne publiez pas de vrais identifiants.
- **Identifiants** : `config.php` contient `root` / `root`. Utilisez un utilisateur dédié, avec les identifiants dans des variables d'environnement.
- **Paiement** : la fonction `pay()` accepte les paramètres de l'URL sans appeler `PaypalExpress::validate()`. N'importe qui peut donc ouvrir la page de remerciement. Il faut valider le paiement côté serveur. Le prix du panier est aussi codé en dur (10 par article) et `CURLOPT_SSL_VERIFYPEER` est désactivé dans `paypal.php`.
- **XSS** : les valeurs affichées (`$p['name']`, etc.) ne sont pas échappées. Utilisez `htmlspecialchars()`.
- **Envoi de fichiers** : les imports CSV et l'envoi d'images ne contrôlent ni le type réel ni la taille des fichiers.
- **Divers** : `pay.php` contient un `var_dump` de debug et peut être supprimé, `admin/admins.php` et `admin/users.php` gagneraient à être factorisés, et les routes ne sont pas des URL propres (pas de `.htaccess`).

## Auteur

[alaeddinebelhadjamor](https://github.com/alaeddinebelhadjamor)
