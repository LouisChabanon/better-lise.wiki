# Architecture Technique

**Better Lise** est une application utilisant l'App Routeur du Framework **Next.js**.
## Vue d'Ensemble de la Stack

L'application est construite autour de l'écosystème TypeScript/Node.js.

| Couche | Technologie | Rôle |
| :--- | :--- | :--- |
| **Framework** | [Next.js 15](https://nextjs.org/) | Framework Fullstack (Frontend + Backend via Server Actions). |
| **Langage** | [TypeScript](https://www.typescriptlang.org/)| Typage statique pour la robustesse. |
| **Base de Données** | [PostgreSQL](https://www.postgresql.org/) | Stockage persistant (Utilisateurs, Notes, Configs). |
| **ORM** | [Prisma](https://www.prisma.io/) | Interaction type-safe avec la base de données. |
| **UI / Styling** | [Tailwind CSS](https://tailwindcss.com/) | Styling utilitaire. |
| **Scraping** | [Cheerio](https://cheerio.js.org/) | Parsing du HTML retourné par Lise. |
| **Session HTTP** | [Tough-Cookie](https://github.com/salesforce/tough-cookie) | Gestion des cookies (JSESSIONID) pour le scraping. |
| **Analytics** | [PostHog](https://posthog.com/) | Télémétrie et logs d'erreurs (via OpenTelemetry). |

## Structure du Projet

L'arborescence suit les conventions du **Next.js App Router**, séparant clairement la logique serveur, l'interface utilisateur et les utilitaires.

```bash
better-lise/
├── app/(dashboard)/     # Pages et Routes
│   ├── absences/        # Page des absences
│   ├── grades/          # Page des notes
│   ├── moyenne/         # Page des moyennes
│   ├── layout.tsx       # Mise en page (barre latérale)
│   ├── page.tsx         # Page du calendrier
├── actions/             # Server Actions (Backend)
│   ├── Auth.ts          # Gestion connexion/déconnexion
│   ├── GetGrades.ts     # Logique de scraping des notes
│   └── ...
├── components/          # Composants React (UI)
│   ├── ui/              # Composants génériques (Boutons, Modales)
│   └── simulation/      # Composants métiers (Simulateur de notes)
|   └── ...
├── lib/                 # Utilitaires et Configuration
|   ├── utils/           # Utilitaires pour scraper, agenda etc...
│   ├── db.ts            # Instance Prisma
│   └── session.ts       # Gestion JWT et Cookies
├── prisma/
│   └── schema.prisma    # Définition du modèle de données
```

## Flux de Données

L'application utilise une approche hybride pour la gestion des données :

### 1\. Données Persistantes (Base de données)

Certaines données sont stockées dans la base PostgreSQL pour permettre certaines fonctionnalités (statistiques, notifications, simulateur) et éviter de surcharger Lise.

  * **Entités :** `User`, `Grade` (Notes), `GradeWeightVote` (Coeffs communautaires), `Achievement`.
  * **Mécanisme :** Lors d'une connexion, l'application compare les données scrapées avec la BDD. Si une nouvelle note apparaît, elle est insérée et une notification est déclenchée.

### 2\. Données Éphémères (Live Fetching)

Pour garantir la confidentialité et la fraîcheur des données sensibles ou volumineuses, certaines informations ne transitent que par la mémoire vive et ne sont pas stockées en BDD.

  * **Entités :** `Calendar` (Emploi du temps), `Absence` (Détails des absences).
  * **Mécanisme :** Ces données sont récupérées "à la volée" via des Server Actions à chaque chargement de page et envoyées directement au client React.

## Authentification et Sécurité

Better Lise n'utilise pas d'authentification tierce (OAuth) mais agit comme un client pour Lise.

1.  **Login :** L'utilisateur envoie ses identifiants Lise au serveur Better Lise.
2.  **Proxy :** Le serveur tente une connexion sur `lise.ensam.eu`.
3.  **Session :** Si succès, le cookie `JSESSIONID` de Lise est récupéré.
4.  **Token :** Ce `JSESSIONID` est chiffré (via `jose`) dans un **JWT** stocké dans un cookie `httpOnly` nommé `jwt_token` sur le navigateur de l'utilisateur.
5.  **Persistance :** Le mot de passe n'est **jamais** stocké. Seul le cookie de session Lise est conservé le temps de la navigation (expiration 2h).

## Le Moteur de Scraping

Le scraping est géré côté serveur. Pour chaque action nécessitant des données de Lise :

1.  Le serveur récupère le `JSESSIONID` depuis le cookie utilisateur déchiffré.
2.  Il instancie un `CookieJar` avec ce session ID.
3.  Il effectue la séquence de requêtes HTTP nécessaire (voir la page **[Logique du Scraper](https://www.google.com/search?q=The-Scraper-Logic&authuser=1)**).
4.  Il parse le HTML brut avec `Cheerio` pour extraire les JSON ou les tableaux de données.
5.  Il retourne des objets JavaScript propres au Frontend.

## Infrastructure de Notification

L'architecture de notification est "passive" pour économiser les ressources serveur, ne pas avoir a stocker les mdp et ne pas surcharger Lise (pas de workers 24/7).

  * **Technologie :** Web Push API (VAPID).
  * **Déclencheur :** C'est l'activité de la communauté qui déclenche les notifications. Quand un utilisateur *A* (GIM2) actualise ses notes, si le système détecte une nouvelle note pour lui, il envoie une notification à tous les utilisateurs *B, C, D* qui sont aussi en GIM2, du même tabagn'ss et abonnés aux notifications.