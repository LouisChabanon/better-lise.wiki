# Documentation Technique : Le Scraper Lise

Ce document détaille la méthodologie employée pour extraire les données de Lise. L'application étant basée sur JavaServer Faces (JSF), elle est "stateful" (avec maintien d'état), ce qui complique l'automatisation.

Concrètement : il est impossible d'effectuer une simple requête `GET` sur une URL spécifique pour obtenir les notes. Il est nécessaire de simuler une navigation complète, de gérer la persistance des cookies de session et de manipuler l'état de la vue JSF (`ViewState`) à chaque étape.

## Partie 1 : Authentification (Contournement du CAS)

Pour éviter la complexité de l'authentification via le portail CAS (Microsoft Auth), le code (voir `actions/Auth.ts`) cible directement le point de terminaison d'authentification `/login`.

* **Objectif** : Obtenir le cookie de session `JSESSIONID`.
* **Méthode** : Une requête `POST `vers `https://lise.ensam.eu/login`.
* **Payload** : Les données sont envoyées au format `application/x-www-form-urlencoded` :
    * `username `: L'identifiant (ex: `2024-1234`).

    * `password `: Le mot de passe.

    * `j_idt28` : Un champ caché requis par le formulaire JSF (envoyé avec une valeur vide).

### Gestion de la réponse :

* **Succès (302 Found)** : Lise effectue une redirection. Le cookie `JSESSIONID `est alors automatiquement stocké dans la cookie jar (`tough-cookie`).

* **Échec (200 OK)** : Lise renvoie la page de connexion. Le code interprète ce statut comme un échec d'authentification.

**Comportement instable** : Pour une raison indéterminée, le endpoint `/login` redirige parfois vers le CAS au lieu de traiter l'authentification interne, ce qui provoque l'échec du script. Ce bug n'a pas encore été reproduit de manière fiable.

## Partie 2 : La Navigation JSF

### Les contraintes de JSF

JSF est un framework basé sur des composants côté serveur. Il n'expose pas d'API et n'utilise pas d'URL sémantiques pour la navigation interne. Tout repose sur un **ViewState** (l'état de la vue en cours) qui doit être extrait du HTML, conservé, et renvoyé au serveur lors de la requête suivante. L'oubli d'un champ caché (comme `"javax.faces.source"`) ou l'envoi d'un mauvais ViewState entraîne généralement une réponse vide ou une erreur serveur.

### La Séquence de Requêtes

Pour accéder aux données protégées (Notes ou Absences), il faut reproduire exactement les événements déclenchés par un clic utilisateur. Cela nécessite une séquence de 4 requêtes.

> **Conseil :** L'utilisation de Burp Suite est recommandée pour analyser les payloads si vous devez modifier cette séquence.

Le flux est le suivant :

1. Initialisation (GET)

    * Requête sur la racine (`https://lise.ensam.eu/`) avec le `JSESSIONID`.

    * Analyse du HTML (via Cheerio) pour extraire le `javax.faces.ViewState` initial et les champs d'initialisation comme `form:idInit`.

2. Navigation Menu (AJAX POST)

    * Envoi d'une requête `POST `AJAX (`Faces-Request: partial/ajax`) vers `.../MainMenuPage.xhtml`.

    * **Payload :** Simule le clic sur le menu latéral en renvoyant le `ViewState` obtenu à l'étape 1.

    * **Réponse :** Du XML partiel. Il faut parser ce XML pour extraire le nouveau `ViewState `(balise `<update id="j_id1:javax.faces.ViewState:0">`).

3. Sélection Sous-menu (AJAX POST)

    * Nouvelle requête vers `.../MainMenuPage.xhtml`.

    * **Payload :** Simule le clic sur "Mes Notes" ou "Absences".

        * `webscolaapp.Sidebar.ID_SUBMENU` : `"submenu_47356"` (Notes) ou `"submenu_47054"` (Absences).

        * `javax.faces.ViewState` : Utilisation du jeton récupéré à l'étape 2.

4. Chargement du Contenu (AJAX POST)

    * Dernière requête pour demander le rendu du tableau de données.

    * **Payload :**

        * `form:sidebar_menuid` : `"4_0"` (Notes) ou `"1_0"` (Absences). Le numéro du sous menu

        * `javax.faces.ViewState` : Toujours le jeton le plus récent.

    * **Réponse :** Le serveur renvoie le HTML contenant le tableau des données, prêt à être parsé.

## Partie 3 : L'Emploi du Temps (iCal)

Contrairement aux autres modules, l'accès à l'emploi du temps est standardisé via un endpoint public (voir `GetCalendar.ts`).

1. **Méthode :** Une simple requête GET (ne nécessite pas de cookie de session).

2. **URL :** `http://lise.ensam.eu/ical_apprenant/[username]`.

3. **Résultat** : Un flux de données au format iCalendar (`.ics`) standard.