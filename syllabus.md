Syllabus projet étudiant — 1 au 5 juin 2026, 8h15–17h
Contexte

26 etudiants.
Keynotes: 
- Gregory Lebourg sur la materialite du cloud
- Anne-Laure Ligozat sur l'impact de l'IA
- Aurore Vaudatin sur l'ACV

> Cas particulier de l'IA

Tentative schedule
Lundi: Lebourg matin, Vaudatin mardi
Mardi: Leo-Paul en physique?
Mercredi: visio
Jeudi: visio
Vendredi: PM Gregory Lebourg

Python3: mardi vendredi
15h-17h

Contexte
Projet sur une problématique industrielle d’OVHcloud liée à la consommation énergétique des serveurs, avec des enjeux environnementaux, de traitement du signal, de statistiques et de machine learning.

Objectif : développer une méthodologie de suivi environnemental permettant d’analyser l’impact d’un logiciel (WordPress, batch, autre) en exploitant notamment un dataset de consommation serveur.
Il s’agira de modéliser et d’analyser la consommation énergétique (mais pas que) et son équivalent CO₂ selon différents facteurs (matériel, charge, localisation).
L'approche se veut progressive: exécution sur laptop, puis en serveur dédié, puis en cloud, tout en intégrant au fur et à mesure de nouvelles métriques.

Tentative planning intervenant OVHcloud:
Lundi matin: Gregory Lebourg (presentiel) Anne Laure Ligozat (IA)
Mardi matin: Aurore Vaudatin (presentiel)
Mercredi:  Leo Paul (visio)
Jeudi (matin uniquement): Leo Pau (visio)
Vendredi apres-midi: Leo Paul | Aurore (préférée a distance)

    + Pierre en assistance (visio) sur les apres-midi (15h-17h)


Jour 1 — Conférence introductive, mise en place sur laptop et premiers diagnostics

    Conférences Grégory et Anne-Laure

    Installation et prise en main de Scaphandre (outil de mesure de consommation serveur)

    Analyse initiale des métriques CPU/mémoire

    Visualisation de la consommation (W) en fonction de l’usage CPU (%)

    Conversion de la consommation énergétique en équivalent CO₂ (eqCO₂)

    Comparaison des résultats entre étudiants

Ressources OVH

    Gregory Lebourg [keynote]

Objectifs de fin de journée

    Définir la matérialité du cloud

    Comprendre la consommation énergétique d’un logiciel sur laptop

    Test QCM simple n°1


Jour 2 — Exploration du contexte bare-metal (hébergement du logiciel sur serveur dédié)

    Installation d’un environnement virtualisé (ex. application Python + librairies)

    Analyse du jeu de données de consommation serveur

    Visualisation comparée de la consommation (W) par %CPU sur différents serveurs

    Identification des différences matérielles et de charge

    Proposition d’un modèle statistique simple de consommation serveur en fonction du matériel et de la charge

    Extrapolation de cette consommation serveur à celle du logiciel étudié

Ressources OVH

    Jeu de données 1 : consommation de serveurs bare-metal

    Impact environnemental d’un serveur dédié

    Keynote Aurore ACV/

    https://corporate.ovhcloud.com/sites/default/files/2025-07/methodo_impacttracker_fr.pdf

    https://ghgprotocol.org/sites/default/files/2023-03/GHGP-ICTSG%20-%20ALL%20Chapters.pdf

Ressources tierces à provisionner

    serveurs Grid 5000

    comptes individuels (x23 étudiants + 4 formateurs)

Objectifs de fin de journée (ou jour et demi?)

    Comprendre la consommation statique et dynamique d’un serveur

    Évaluer l’impact du choix de l’hébergement (choix serveur, choix localisation)

    Test QCM simple n°2


Jours 3–4 (3 demi journées) — Modélisation du contexte cloud et enrichissements

    Analyse du jeu de données de VMs

    Extension de la méthodologie avec une modélisation multifactorielle

    Intégration de variables additionnelles : mémoire, stockage, réseau

    Prise en compte du PUE (Power Usage Effectiveness), WUE (Water Usage Effectiveness) ou autre métrique et équipements annexes du datacenter

    Utilisation d’algorithmes de machine learning/statistiques pour affiner la prédiction

    Définition de bonnes pratiques pour réduire l’impact énergétique

Ressources OVH

    Jeu de données 2 : consommation de serveurs bare-metal et statistiques d’utilisation de VMs

    Impact environnemental des VMs (partiel?)


Jour 5 — Finalisation et restitution

    Matin : finalisation du projet et documentation (périmètre et limites identifiées)

    Après-midi : présentation orale et démonstration des résultats par équipes de 4 env.


Prérequis attendus

    Notions de statistiques de base

    Connaissances élémentaires en traitement du signal ou machine learning


Questions ouvertes

    La revue de l’état de l’art fait-elle partie du périmètre ? -> on peut leur demander de lire des choses, mais vu la période courte, il faudrait idéalement que les keynotes donnent un maximum de vision et de points d'entrée.

    Quels outils seront retenus (Python, Excel, autres) ? -> python

    Quel format de livrable est attendu ? -> gitlab code + présentation avec recul (pas seulement technique) 


Actions à mener

    contacter Grid 5000 -> PJ

    https://www.grid5000.fr/w/Grid5000:SpecialUsage

    Organiser réunion de préparation keynotes -> GF

    créer un repo gitlab -> GF

    Finalisation du dataset -> PJ

    Partager les données -> PJ 

    Brouillon de TP -> PJ