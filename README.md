# Lab 7 - Authentification et Autorisation avec JWT dans Node.js et Express.js

API REST de gestion de produits avec authentification JWT et autorisation par rôles (RBAC), construite sur l'API MySQL du Lab 6.

## Contenu

- Inscription et connexion des utilisateurs
- Mots de passe hachés avec bcrypt (10 rounds)
- Tokens JWT signés avec une durée de validité configurable
- Refresh token (exercice) avec un secret séparé et une durée de 7 jours
- Middleware d'authentification `authenticateToken`
- Autorisation par rôles : `authorizeRoles`, `isAdmin`, `isOwnerOrAdmin`
- Routes produits et catégories protégées selon le rôle
- Validation des données avec express-validator
- Gestion globale des erreurs
- CORS restreint à une origine configurée
- Requêtes SQL paramétrées avec le pool de connexions mysql2
- Collection Postman avec le scénario complet d'authentification

## Prérequis

- Node.js 18 ou supérieur
- MySQL Server 8.0 ou supérieur
- Postman ou cURL pour tester les endpoints

## Configuration

Copier le fichier d'exemple puis adapter les valeurs :

```bash
cp .env.example .env
```

Variables utilisées :

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=product_db
JWT_SECRET=change_this_secret_with_at_least_32_characters
JWT_EXPIRES_IN=1h
JWT_REFRESH_SECRET=change_this_refresh_secret_with_at_least_32_characters
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:3000
```

Remplacer `JWT_SECRET` et `JWT_REFRESH_SECRET` par des chaînes longues et aléatoires d'au moins 32 caractères. Le fichier `.env` ne doit jamais être commité.

## Base de données

La base utilisée est `product_db`, la même que celle du Lab 6. Le schéma ajoute la table `users` aux tables `categories` et `products` existantes.

Créer les tables puis insérer les données de départ :

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql
```

Le seed crée un compte administrateur local pour les tests :

- Email : `admin@example.com`
- Mot de passe : `Admin123!`

Le mot de passe n'est stocké en base que sous forme de hash bcrypt. Ce compte sert uniquement aux tests en local et son mot de passe doit être changé dans tout autre environnement.

## Lancement

```bash
npm install
npm start
```

Le serveur démarre sur `http://localhost:3000`.

## Endpoints

### Authentification

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Public | Inscription (rôle `user` par défaut) |
| POST | `/api/auth/login` | Public | Connexion, retourne un token JWT et un refresh token |
| POST | `/api/auth/refresh` | Public | Renouvelle le token d'accès avec le refresh token |
| GET | `/api/auth/me` | Connecté | Profil de l'utilisateur connecté |
| DELETE | `/api/auth/me` | Connecté | Supprime le compte de l'utilisateur connecté |

### Produits

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| GET | `/api/products` | Public | Liste des produits (recherche, filtrage, pagination, tri) |
| GET | `/api/products/:id` | Public | Détail d'un produit |
| POST | `/api/products` | Connecté | Créer un produit |
| POST | `/api/products/with-category` | Connecté | Créer une catégorie et un produit en transaction |
| PUT | `/api/products/:id` | Admin | Modifier un produit |
| PATCH | `/api/products/:id` | Admin | Modifier partiellement un produit |
| DELETE | `/api/products/:id` | Admin | Supprimer un produit |

### Catégories

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| GET | `/api/categories` | Public | Liste des catégories |
| GET | `/api/categories/:id` | Public | Détail d'une catégorie |
| POST | `/api/categories` | Connecté | Créer une catégorie |
| PUT | `/api/categories/:id` | Admin | Modifier une catégorie |
| PATCH | `/api/categories/:id` | Admin | Modifier partiellement une catégorie |
| DELETE | `/api/categories/:id` | Admin | Supprimer une catégorie |

## Protection des routes

Le token est envoyé dans l'en-tête `Authorization` :

```http
Authorization: Bearer <token>
```

| Situation | Réponse |
| --- | --- |
| Token absent | `401` Token manquant. Veuillez vous connecter. |
| Token invalide ou expiré | `403` Token invalide ou expiré. |
| Rôle insuffisant | `403` Accès refusé. Vous n'avez pas les permissions nécessaires. |

Le payload du token contient `id`, `username`, `email` et `role`. Le rôle envoyé lors de l'inscription est ignoré : tout nouveau compte reçoit le rôle `user`. Seul le compte admin du seed possède le rôle `admin`.

## Exemples cURL

Inscription :

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"mouaad","email":"mouaad@example.com","password":"secret123"}'
```

Connexion :

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"mouaad@example.com","password":"secret123"}'
```

Profil de l'utilisateur connecté :

```bash
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer <token>"
```

Créer un produit (utilisateur connecté) :

```bash
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name":"Clavier Mécanique","description":"Clavier mécanique AZERTY","price":79.99,"stock":20,"category_id":1}'
```

Modifier un produit (admin uniquement) :

```bash
curl -X PUT http://localhost:3000/api/products/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <adminToken>" \
  -d '{"price":1199.99}'
```

Renouveler le token d'accès :

```bash
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"<refreshToken>"}'
```

## Postman

Importer la collection `postman/LAB7 - JWT Auth.postman_collection.json`. Elle utilise les variables `baseUrl`, `token` et `adminToken`.

Scénario de test :

1. Register : créer un compte utilisateur
2. Login : se connecter, le token est enregistré dans la variable `token`
3. Get Me : vérifier le profil avec le token
4. Create Product : créer un produit avec le token utilisateur
5. Delete Product (user) : la suppression doit retourner `403`
6. Admin Login : se connecter avec le compte admin, le token est enregistré dans `adminToken`
7. Delete Product (admin) : la suppression réussit avec le token admin

La collection contient aussi les cas d'erreur : validation, token manquant, token invalide et identifiants incorrects.

## Sécurité

- Les mots de passe sont hachés avec bcrypt et ne sont jamais retournés par l'API
- Les secrets JWT vivent dans le fichier `.env`, jamais dans le code
- Utiliser un secret long et aléatoire, différent pour le refresh token
- Garder une durée de validité courte pour le token d'accès (1 heure par défaut)
- Le refresh token est sans état : il n'est pas révocable avant son expiration, c'est un exercice. En production, stocker les refresh tokens en base pour pouvoir les révoquer
- Restreindre `CORS_ORIGIN` à l'origine du frontend
- Servir l'API en HTTPS en production pour protéger les tokens en transit
- Toutes les requêtes SQL sont paramétrées, ce qui évite les injections SQL
- En production, ajouter helmet pour les en-têtes de sécurité et un rate limiting sur les routes d'authentification

## Structure

```text
product-api-jwt/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── postman/
│   └── LAB7 - JWT Auth.postman_collection.json
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── category.controller.js
│   │   └── product.controller.js
│   ├── middlewares/
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   └── validate.js
│   ├── repositories/
│   │   ├── category.repository.js
│   │   ├── product.repository.js
│   │   └── user.repository.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── category.routes.js
│   │   └── product.routes.js
│   └── services/
│       ├── auth.service.js
│       ├── category.service.js
│       └── product.service.js
├── .env.example
├── .gitignore
├── index.js
├── package.json
└── README.md
```
