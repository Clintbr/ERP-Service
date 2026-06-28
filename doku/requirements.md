# ERP RESTAURANT MULTI-FILIALES

## Software Requirements Specification (SRS)

Version : 1.0
Date : Juin 2026

---

# 1. INTRODUCTION

## 1.1 Objectif

L'objectif du projet est de développer un ERP Restaurant moderne permettant la gestion complète d’un ou plusieurs établissements de restauration à partir d’une plateforme unique.

Le système devra permettre :

* Gestion des filiales
* Gestion des tables
* Gestion des réservations
* Gestion des commandes
* Gestion de la cuisine (KDS)
* Gestion des paiements
* Gestion des stocks
* Gestion des recettes produits
* Gestion des fournisseurs
* Gestion des achats
* Gestion des employés
* Gestion des clients
* Programme de fidélité
* Rapports et statistiques
* Administration du système

Le système devra fonctionner aussi bien en réseau local qu’en mode cloud.

---

# 2. STACK TECHNOLOGIQUE

## Frontend

* React 19+
* TypeScript
* React Query
* Zustand
* Material UI ou Ant Design
* React Router

## Backend

* Node.js
* TypeScript
* Express.js ou NestJS
* JWT Authentication
* Zod Validation
* Swagger Documentation

## Base de données

* Supabase PostgreSQL

## Services Supabase

* PostgreSQL
* Realtime
* Storage
* Auth (optionnel)
* Edge Functions

## Communication

* REST API
* HTTPS
* JSON
* Realtime Channels

---

# 3. ARCHITECTURE GÉNÉRALE

## Couche Frontend

Applications :

* POS
* KDS
* Dashboard Manager
* Administration
* Mobile Waiter

## Couche Backend

Services :

* Auth Service
* User Service
* Order Service
* Kitchen Service
* Inventory Service
* Purchase Service
* Customer Service
* Loyalty Service
* Analytics Service
* Notification Service
* Audit Service

## Couche Données

Supabase PostgreSQL

## Temps Réel

Supabase Realtime

## Stockage

Supabase Storage

---

# 4. MODULES FONCTIONNELS

## 4.1 Gestion Multi-Filiales

Le système devra permettre :

* Création de filiales
* Activation / désactivation
* Gestion indépendante des stocks
* Gestion indépendante des employés
* Gestion indépendante des fournisseurs
* Gestion indépendante des tables
* Consolidation des rapports

### Données

* Nom
* Code
* Adresse
* Ville
* Pays
* Téléphone
* Email

---

## 4.2 Gestion des Utilisateurs

### Rôles

* Administrateur
* Manager
* Serveur
* Cuisine
* Caissier

Fonctionnalités :

* CRUD utilisateurs
* Attribution des rôles
* Permissions
* Désactivation des comptes

---

## 4.3 Gestion des Employés

Le système devra permettre :

* Création des employés
* Gestion des horaires
* Gestion des présences
* Historique d’activité
* Affectation à une filiale

---

## 4.4 Gestion des Clients

Le système devra permettre :

* Création de profils clients
* Historique des commandes
* Historique des réservations
* Historique de fidélité
* Gestion des adresses
* Notes clients

### Données

* Nom
* Prénom
* Téléphone
* Email
* Date anniversaire
* Notes

---

## 4.5 Gestion des Réservations

Fonctionnalités :

* Réservation
* Confirmation
* Annulation
* No Show
* Affectation automatique des tables

### Statuts

* Pending
* Confirmed
* Arrived
* Completed
* Cancelled
* No Show

---

## 4.6 Gestion des Tables

Fonctionnalités :

* Création des zones
* Création des tables
* Fusion des tables
* Déplacement des clients

### Statuts

* Libre
* Occupée
* Réservée
* Nettoyage

---

## 4.7 POS (Point of Sale)

Fonctionnalités :

* Création de commandes
* Ajout d’articles
* Modification
* Annulation
* Split Bill
* Multi Paiement
* Impression ticket

---

## 4.8 KDS (Kitchen Display System)

Fonctionnalités :

* Réception temps réel
* Priorisation
* Mise à jour des statuts

### Statuts

* Nouvelle commande
* En préparation
* Prête
* Servie
* Annulée

---

## 4.9 Produits & Menus

Fonctionnalités :

* Catégories
* Produits
* Prix
* TVA
* Disponibilité

---

## 4.10 Gestion des Recettes

Chaque produit pourra être associé à une recette.

Exemple :

Pizza Margherita :

* 200g pâte
* 100g fromage
* 50g sauce tomate

Le stock devra être décrémenté automatiquement lors des ventes.

---

## 4.11 Gestion des Stocks

Fonctionnalités :

* Entrées
* Sorties
* Ajustements
* Inventaires
* Alertes de stock faible

---

## 4.12 Gestion des Fournisseurs

Fonctionnalités :

* CRUD fournisseurs
* Historique achats
* Contacts

---

## 4.13 Gestion des Achats

Fonctionnalités :

* Commandes fournisseurs
* Réception marchandises
* Factures
* Mise à jour automatique du stock

---

## 4.14 Paiements

Méthodes :

* Espèces
* Carte
* Mobile
* Banque

Fonctionnalités :

* Paiement multiple
* Paiement partiel
* Remboursement

---

## 4.15 Programme de Fidélité

Niveaux :

* Bronze
* Silver
* Gold
* Platinum

Fonctionnalités :

* Attribution de points
* Utilisation de points
* Bonus
* Historique

---

## 4.16 Notifications

Notifications :

* Cuisine
* Stock faible
* Réservations
* Administration

---

## 4.17 Rapports et Analytics

Rapports :

* Ventes
* Stocks
* Employés
* Produits populaires
* Heures de pointe
* CA journalier
* CA mensuel
* CA annuel

---

# 5. SERVICES TRANSVERSES

## 5.1 Impression

Support :

* ESC/POS
* Réseau
* USB

## 5.2 Email

* Factures
* Notifications
* Alertes

## 5.3 Stockage de Fichiers

Supabase Storage :

* Factures PDF
* Images produits
* Documents

## 5.4 Sauvegarde

* Automatique
* Manuelle
* Cloud

## 5.5 Temps Réel

Supabase Realtime :

* Commandes
* Tables
* Cuisine
* Stocks
* Notifications

---

# 6. BASE DE DONNÉES

## Tables Principales

### Sécurité

* roles
* users

### RH

* employees

### Multi-filiales

* branches

### Salle

* zones
* tables

### Clients

* customers
* customer_addresses
* reservations

### Catalogue

* categories
* products

### Commandes

* orders
* order_items
* payments

### Inventaire

* inventory_items
* inventory_movements

### Production

* recipes
* recipe_items

### Achats

* suppliers
* purchases
* purchase_items

### Fidélité

* loyalty_accounts
* loyalty_transactions

### Système

* notifications
* audit_logs

---

# 7. EXIGENCES NON FONCTIONNELLES

## Performance

* Temps de réponse < 300ms
* Requêtes indexées
* Pagination

## Sécurité

* JWT
* HTTPS
* Hashage bcrypt
* RBAC

## Scalabilité

* Multi-filiales
* Multi-utilisateurs
* Cloud Ready

## Maintenabilité

* Architecture modulaire
* Documentation Swagger
* Code TypeScript strict

---

# 8. DÉPLOIEMENT

## Frontend

* Vercel
* Netlify

## Backend

* Railway
* Render
* VPS Linux

## Base de données

* Supabase

## CI/CD

* GitHub Actions

## Monitoring

* Sentry
* UptimeRobot

---

# 9. OBJECTIFS BUSINESS

Le système devra permettre :

* Réduction des erreurs de caisse
* Optimisation du service
* Réduction des ruptures de stock
* Fidélisation des clients
* Centralisation des opérations
* Gestion multi-sites

---

# 10. CONCLUSION

L’ERP Restaurant devra être une solution SaaS moderne, temps réel, sécurisée et multi-filiales basée sur :

* React + TypeScript
* Node.js + TypeScript
* Supabase PostgreSQL
* Supabase Realtime
* Supabase Storage

Le système devra permettre la gestion complète d’un restaurant ou d’une chaîne de restaurants depuis une plateforme unique.
