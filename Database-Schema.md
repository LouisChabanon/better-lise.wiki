# Schéma de Base de Données

Better Lise utilise **PostgreSQL** comme système de gestion de base de données relationnelle. L'interaction avec la base de données est gérée par l'ORM **Prisma**, ce qui garantit le typage statique et facilite les migrations.

> **Note importante sur la confidentialité :**
> Conformément à la politique de confidentialité, le mot de passe Lise n'est **jamais** stocké. L'emploi du temps et les détails des absences (la table dans la base est vide et n'est pas utilisée) ne sont pas non plus stockés en base de données (ils sont récupérés à la volée). 

## Diagramme Entité-Relation (ERD)

```mermaid
erDiagram
    User ||--o{ Grade : "Possède"
    User ||--o{ Achievement : "Débloque"
    User ||--o{ PushSubscription : "Abonné via"
    User ||--o{ GradeWeightVote : "Contribue"

    User {
        String id PK
        String username "Identifiant Lise (20xx-xxxx)"
        DateTime lastLogin
        String class "Promo (ex: GIM2)"
        String tbk "Campus (ex: Sibers)"
    }

    Grade {
        String id PK
        String userId FK
        String code "Code de note (ex: FITE_...)"
        String name "Libellé"
        Float grade "Note /20"
        String teachers
        String comment
        String absence
        Boolean opened "Lu ou Non lu"
        String date
    }

    Achievement {
        String id PK
        String userId FK
        String code "ID du succès (ex: PILLIER)"
        DateTime unlockedAt
    }

    PushSubscription {
        String id PK
        String userId FK
        String endpoint "URL WebPush"
        String p256dh "Clé chiffrement"
        String auth "Clé auth"
        createdAt DateTime
    }

    GradeWeightVote {
        String id PK
        String userId FK
        String code "Code de la note FITE_..."
        Float weight "Proposition de coeff"
        DateTime updatedAt
    }

    ScraperLog {
        String id PK
        String endpoint "pas utilisé"
        Int duration "Temps en ms"
        String status "pas utilisé pour l'instant"
        DateTime createdAt
    }
```

## Détail des Modèles

### 1\. `User` (Utilisateur)

Représente un étudiant connecté à l'application.

  * **`username`** : L'identifiant unique (ID Lise, format `20xx-xxxx`). C'est la clé naturelle utilisée pour l'authentification.
  * **`class`** (PromoCode) : La demi-promo de l'utilisateur (ex: `GIM1`, `GIE2`). Utilisé pour cibler les notifications push.
  * **`tbk`** : Le campus de l'utilisateur (ex: `Sibers`, `Cluny`). Sert pour l'intégration des menus Crous et le ciblage des notifications.

### 2\. `Grade` (Note)

Stocke l'historique des notes de l'utilisateur.

  * **`code`** : Identifiant technique de l'épreuve (ex: `FITE_S7_EEAA_DS1`).
  * **`grade`** : La valeur numérique de la note.
  * **`opened`** : Booléen indiquant si l'utilisateur a vu cette note. Si une note est scrapée et qu'elle n'existe pas en BDD, elle est insérée avec `opened: false`, ce qui déclenche l'indicateur "Nouveau".

### 3\. `PushSubscription`

Stocke les informations techniques pour l'API Web Push Standard.

  * Un utilisateur peut avoir plusieurs souscriptions (ex: une sur son téléphone, une sur son PC portable).
  * Contient les clés cryptographiques (`p256dh`, `auth`) nécessaires pour chiffrer la payload de la notification.

### 4\. `GradeWeightVote` (Vote de Coefficient)

Partie communautaire de l'application.

  * Permet aux utilisateurs de suggérer un coefficient pour un code d'examen donné.
  * L'application calcule la moyenne de ces votes pour proposer un coefficient par défaut fiable dans le simulateur de moyenne.

### 5\. `Achievement` (Succès)

Système de gamification.

  * Associe un code de succès (défini dans `lib/achievements-config.tsx`) à un utilisateur.
  * Sert uniquement à savoir quels succès ont déjà été débloqués pour ne pas les déclencher à nouveau.

### 6\. `ScraperLog`

Table technique pour l'affichage du `ping` de Lise.

  * Enregistre anonymement la durée d'exécution du scraper.
  * Permet d'afficher le badge de statut "Lise est lent/opérationnel" dans l'interface utilisateur.
  * TODO: Purger les données régulièrement 