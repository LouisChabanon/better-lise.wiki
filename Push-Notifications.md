# Système de Notifications Push

Better Lise utilise l'API **Web Push** pour alerter les étudiants lorsque de nouvelles notes sont disponibles.

## Fonctionnement

1.  **Déclencheur :** Le système n'a pas de robot qui tourne 24/7 en arrière-plan. Il repose sur l'activité de la communauté.
2.  **Détection :** Lorsqu'un utilisateur se connecte et actualise ses notes :
    * Le système compare les notes récupérées avec celles en base de données.
    * Si une **nouvelle note** est détectée (une note qui n'existait pas en BDD pour ce code d'examen) :
        * Il identifie la **Promo** de l'utilisateur (ex: GIM1) et son **tabagn'ss** (ex: Sibers).
3.  **Diffusion :** Le serveur envoie une notification push aux **autres utilisateurs abonnés** qui correspondent à la même Promo et au même Tabagn'ss.

*Note : Cela crée un système de notification "participatif". Vous recevez une notification parce qu'un camarade de promo vient de vérifier ses notes.*

*Note 2: Les codes de demi-promo étant différents dans dans certains tabagn'ss, ce système est susceptible de ne pas bien fonctionner hors de Siber'ss

## Configuration
Pour recevoir les notifications :
1.  Allez dans les **Paramètres**.
2.  Assurez-vous d'avoir sélectionné votre **Demi-Promo** et votre **tabagn'ss**.
3.  Activez l'option "Notifications".