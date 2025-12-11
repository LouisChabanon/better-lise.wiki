# Installation & Configuration

## Prérequis
* Node.js 18+
* PostgreSQL (Local ou via Docker)
* Git

## Développement Local

1.  **Cloner le dépôt**
    ```bash
    git clone https://github.com/LouisChabanon/better-lise.git
    cd better-lise
    ```

2.  **Installer les dépendances**
    ```bash
    npm install
    ```

3.  **Variables d'Environnement**
    Copiez `.env.example` vers `.env` et configurez les clés :
    ```bash
    # Connexion BDD
    DATABASE_URL="postgresql://user:password@localhost:5432/better_lise_local"
    
    # Sécurité (Générer via `openssl rand -base64 32`)
    JWT_SECRET="votre_cle_secrete"
    
    # Cible
    LISE_URI="https://lise.ensam.eu"
    
    # Clés VAPID (pour les Notifications)
    # Générer avec : npx web-push generate-vapid-keys
    NEXT_PUBLIC_VAPID_PUBLIC_KEY=""
    VAPID_PRIVATE_KEY=""
    VAPID_SUBJECT="mailto:votre@email.com"
    ```

4.  **Initialisation de la Base de Données**
    ```bash
    npx prisma db push
    ```

5.  **Lancer le Serveur de Développement**
    ```bash
    npm run dev
    ```
    Accédez à `http://localhost:3000`.

## Déploiement Docker
Un `Dockerfile` est inclus pour le déploiement en production.
```bash
docker build -t better-lise .
docker run -p 3000:3000 --env-file .env better-lise