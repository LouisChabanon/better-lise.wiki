# Simulateur de Moyennes

L'une des fonctionnalités phares de Better Lise est le **Simulateur de Notes**. Comme Lise ne fournit pas toujours des moyennes en temps réel ni ne permet de scénarios "et si...", cet outil vous aide à suivre votre situation académique.

## Comment ça marche

1.  **Notes Réelles :** L'application récupère vos notes existantes depuis la base de données.
2.  **Coefficients Communautaires :** 
    * Le code source de Lise ne fournit pas explicitement le poids (coefficient) de chaque examen.
    * Better Lise utilise une base de données **participative**. Si vous connaissez le coefficient d'un examen (via un syllabus par exemple), vous pouvez le saisir.
    * En cliquant sur l'icône **Nuage (Upload)**, vous votez pour ce coefficient. L'application fait la moyenne des votes pour proposer le coefficient le plus précis à tout le monde.
3.  **Simulations :**
    * Cliquez sur **"Nouvelle Simulation"**.
    * Sélectionnez une UE.
    * Entrez une note et un coefficient hypothétiques.
    * L'application recalcule instantanément votre moyenne semestrielle pour montrer l'impact.

## "Non Classé"
Parfois, le scraper n'arrive pas à déterminer à quelle UE appartient une note (ex: code `FITE_S7_...`). Vous pouvez cliquer sur le code de la note pour l'assigner manuellement à la bonne UE. Cette préférence est sauvegardée localement.