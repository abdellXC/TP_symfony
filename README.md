# TP Symfony 3 - Les Formulaires

**Module** : Framework Web (Symfony)
**Année** : 2025/2026

## Description
Ce dépôt contient le code source pour le TP 3 sur les formulaires Symfony.

## Fonctionnalités Implémentées

### Enoncé 1 : Structure & Catalogue
- Mise en place du layout Bootstrap (`templates/layout.html.twig`).
- Création du contrôleur `CatalogController` et des templates associés.
- Page d'accueil (`PageController`) et page de sécurité (`SecurityController`).

### Enoncé 2 : Services & Injection de Dépendances
- Refactorisation de la logique métier dans `DefaultCourseHandler`.
- Utilisation du pattern Factory (`DefaultCourseFactory`).
- Injection de dépendances dans les contrôleurs.

### Enoncé 3 : Page Produit & Formulaires (Le TP courant)
- Création de la page **Premium Wireless Headphones** (`/product`).
- Implémentation du formulaire Symfony `AddToCartType` (`src/Form/AddToCartType.php`).
    - Champs : Quantité (Integer) et Couleur (Choice).
    - Validation via attributs HTML et Symfony.
- Gestion de la soumission dans `ProductController` avec message flash.

