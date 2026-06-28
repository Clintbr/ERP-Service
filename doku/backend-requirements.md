# Document des exigences : Backend Mini-ERP pour Restaurant

Ce document définit les fondations techniques, l’architecture, la structure des répertoires ainsi que les contraintes de test du backend API du Mini-ERP Restaurant.

---

# 1. Pile technologique et écosystème

Le backend est conçu comme une API REST légère, fortement typée et hautement évolutive, adaptée aux environnements locaux disposant de ressources limitées ainsi qu’aux petites instances cloud.

* **Environnement d'exécution :** Node.js (version 20 ou supérieure recommandée)
* **Langage :** TypeScript (mode Strict activé, configuration ES Modules)
* **Framework :** Express.js (architecture API REST)
* **Base de données :** Supabase (PostgreSQL) servant de couche de stockage relationnelle
* **Validation des données :** Zod (validation stricte des schémas à l’exécution)
* **Authentification :** Écosystème Supabase Auth utilisant la vérification des JWT via `jsonwebtoken`
* **Framework de tests :** Vitest (framework de tests natif pour ESM et TypeScript)

---

# 2. Structure des répertoires et architecture

Le projet adopte une **architecture modulaire en couches**. Chaque fonctionnalité métier est strictement encapsulée dans son propre module autonome.

```text
restro-erp-backend/
├── .env.example            # Modèle des variables d'environnement
├── .gitignore              # Fichiers ignorés par Git
├── nodemon.json            # Configuration du rechargement automatique en développement
├── package.json            # Dépendances du projet et scripts
├── tsconfig.json           # Configuration du compilateur TypeScript
├── vitest.config.ts        # Configuration de la chaîne de tests
└── src/
    ├── app.ts              # Configuration de l'application Express et routage des middlewares principaux
    ├── server.ts           # Point d'entrée du système (démarrage du serveur HTTP)
    │
    ├── config/             # Configurations globales du système
    │   ├── environment.ts  # Lecture des variables d'environnement et validation stricte avec Zod
    │   └── supabase.ts     # Initialisation du client Supabase
    │
    ├── constants/          # Constantes globales de l'application
    │   └── roles.ts        # Définition des rôles utilisateurs du système
    │
    ├── middlewares/        # Middlewares Express
    │   ├── auth.middleware.ts      # Vérification hors ligne des JWT Supabase et contrôle des autorisations
    │   ├── error.middleware.ts     # Gestionnaire global des erreurs asynchrones
    │   └── validate.middleware.ts  # Validation générique des requêtes via Zod
    │
    ├── modules/            # Modules métier encapsulés (orientés fonctionnalités)
    │   ├── auth/           # Comptes du personnel et gestion des sessions
    │   ├── orders/         # Gestion des commandes
    │   │   ├── orders.controller.ts  # Correspondance directe des requêtes HTTP
    │   │   ├── orders.routes.ts      # Définition des routes HTTP et association des middlewares
    │   │   ├── orders.schema.ts      # Validation des entrées et sorties avec Zod
    │   │   └── orders.service.ts     # Logique métier et requêtes Supabase
    │   ├── tables/         # Gestion des tables et des plans de salle
    │   ├── kitchen/        # Gestion du Kitchen Display System (KDS)
    │   ├── inventory/      # Gestion des stocks et inventaires
    │   └── payments/       # Facturation, paiements partagés et clôture de caisse
    │
    ├── services/           # Services globaux et intégrations externes
    │   ├── print.service.ts   # Impression sur imprimantes thermiques ESC/POS
    │   └── email.service.ts   # Envoi des factures et notifications
    │
    └── utils/              # Utilitaires génériques
        └── logger.ts       # Implémentation de la journalisation structurée
```

---

# 3. Configuration et garanties d'exécution

## Variables d'environnement (.env)

L'application refusera de démarrer si une variable requise est absente ou invalide.

```ini
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_PUBLISHABLE_KEY=your-anon-public-key
SUPABASE_JWT_SECRET=your-supabase-jwt-secret-from-dashboard
PORT=5000
```

## Analyse sécurisée des configurations

* Toutes les variables du fichier `.env` sont validées dès le démarrage grâce à un **schéma Zod** dédié.
* En environnement normal, toute incohérence structurelle provoque immédiatement un `process.exit(1)`.
* Pendant les tests, les erreurs de configuration génèrent des exceptions interceptables afin de ne pas interrompre l’exécution de Vitest.

---

# 4. Contraintes relatives aux tests

Chaque version destinée à la production doit respecter les définitions de tests automatisés exécutés avec Vitest.

## Tests de connectivité à la base de données

* Vérifier que les variables d’environnement permettent une connexion correcte à Supabase.
* Vérifier que les requêtes réseau vers les points d’accès PostgREST répondent correctement sans erreur d’authentification (`Invalid API key`).

## Vérification cryptographique de l'authentification

* Simuler les revendications (*claims*) produites par Supabase Auth (`sub`, `email`, `user_metadata`).
* Vérifier que la validation hors ligne des JWT à l’aide de `SUPABASE_JWT_SECRET` décode correctement les informations et extrait les rôles personnalisés.

## Matrice de modularité et simulation (Mocking)

* **Tests unitaires des routes :** les routes doivent isoler les contrôleurs en utilisant des données simulées afin de garantir que les validations s’exécutent correctement avant tout accès à la base de données.
* Tous les services métier interagissant avec Supabase doivent être testés à l’aide de simulations afin de vérifier la robustesse de la gestion des erreurs et des mécanismes de rollback transactionnel.

```bash
# Opérations de test disponibles
npm run test        # Exécute une fois l'ensemble de la suite de tests
```

---

# 5. Spécifications non fonctionnelles

* **Architecture sans état (Stateless) :** les instances Node.js ne conservent aucun contexte utilisateur en mémoire ; l’intégrité des sessions repose entièrement sur les signatures d’authentification de Supabase.
* **Protection contre les erreurs asynchrones :** aucune erreur non interceptée ne doit compromettre la stabilité du serveur HTTP.
* **Cohérence des données :** les processus métier impliquant des modifications sur plusieurs tables (par exemple `orders` et `order_items`) doivent être exécutés de manière atomique afin de garantir un rollback propre en cas d’erreur.
