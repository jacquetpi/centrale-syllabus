# Travaux pratiques — Impact environnemental des serveurs et du cloud

**Projet étudiant — 1 au 5 juin 2026**

Ce document vous guide jour par jour dans la mesure de la consommation énergétique d’un logiciel (sur laptop, serveur bare-metal, puis cloud), l’analyse de jeux de données industriels et la réflexion sur l’équivalent CO₂ et les autres impacts. La semaine se conclut par une présentation en équipe : méthodologie, estimations, limites et réflexions.

---

## Objectifs pédagogiques globaux

- Mesurer la consommation électrique d’un logiciel sur votre machine, puis sur un serveur dédié.
- Analyser un jeu de données industriel (serveurs bare-metal, VMs, GPU, sur/sous-abonnement) pour estimer la consommation en environnement virtualisé/cloud.
- Utiliser des outils statistiques (visualisation, régression, éventuellement ML) pour modéliser la consommation.
- Réfléchir à l’équivalent CO₂ et aux autres impacts (eau, matières, etc.) tout au long de la semaine.
- Produire une méthodologie reproductible, documenter les limites et présenter vos résultats en équipe.

---

## Jour 1 — Conférence introductive, mise en place sur laptop et premiers diagnostics

### Contexte

Après les keynotes de Grégory Lebourg (matérialité du cloud) et d’Anne-Laure Ligozat (impact de l’IA), vous mettez en place l’outil de mesure **Scaphandre** sur votre laptop et vous effectuez une première analyse de la consommation d’un logiciel.

### Instructions

1. **Installation de Scaphandre**  
   Installez Scaphandre sur votre machine selon la documentation fournie. Vérifiez que les métriques CPU et mémoire sont bien exposées.

2. **Choix du logiciel à mesurer**  
   Choisissez un logiciel à analyser (ex. script Python, WordPress en local, batch, autre). Ce même logiciel sera ensuite considéré sur serveur dédié puis en cloud (estimation à partir des données).

3. **Mesures sur laptop**  
   - Lancez Scaphandre et exécutez votre logiciel dans des conditions contrôlées (charge faible / moyenne / forte si possible).  
   - Relevez ou exportez : puissance (W), % CPU, utilisation mémoire.  
   - Reproduisez les mesures au moins 2 à 3 fois pour avoir une idée de la variabilité.

4. **Visualisation**  
   - Tracez la **puissance (W)** en fonction du **% CPU** (et éventuellement de la mémoire).  
   - Utilisez Python (matplotlib, seaborn ou autre) pour produire des graphiques lisibles (labels, unités, légende).

5. **Conversion en équivalent CO₂**  
   - À partir de la consommation énergétique (Wh ou kWh), estimez l’équivalent CO₂ (eqCO₂) en utilisant un facteur d’émission (ex. mix électrique français ou autre selon les consignes).  
   - Documentez la source du facteur (ex. base Carbone®, année, périmètre).

6. **Comparaison entre étudiants**  
   - Mettez en commun (tableau partagé ou dépôt commun) : logiciel testé, W moyen, % CPU moyen, eqCO₂ estimé.  
   - Observez la dispersion des résultats selon les machines et les logiciels.

### Questions pour la réflexion (Jour 1)

- **Q1.1** En quoi la « matérialité du cloud » (keynote) change-t-elle votre regard sur la mesure que vous venez de faire sur votre laptop ?
- **Q1.2** Comment la variabilité entre étudiants (modèle de laptop, logiciel, charge) influence-t-elle la généralisation des résultats ? Quelles précautions prendre pour comparer ?
- **Q1.3** Quelles limites voyez-vous déjà à l’usage d’un facteur d’émission « moyen » (ex. mix national) pour convertir Wh → eqCO₂ ?
- **Q1.4** Au-delà du CO₂, quels autres impacts environnementaux des serveurs et du cloud vous ont été évoqués (eau, matières, usage IA) ? Vous pourrez les mentionner dans votre présentation finale sans les traiter en détail dans le TP.

### Éléments statistiques (Jour 1)

- Calculer pour vos mesures : **moyenne**, **écart-type** (ou étendue) de la puissance et du % CPU.
- Représenter la **distribution** des points (W vs % CPU) et commenter : relation approximative (linéaire ?), présence de valeurs atypiques.
- Pour la comparaison entre étudiants : décrire la **dispersion** (min, max, moyenne du groupe) et discuter des facteurs qui l’expliquent.

### Objectifs de fin de journée

- Avoir défini la matérialité du cloud dans vos mots.
- Avoir compris comment mesurer et visualiser la consommation d’un logiciel sur laptop.
- Avoir une première estimation eqCO₂ et une prise de conscience des limites (variabilité, facteur d’émission).
- Test QCM n°1 (si prévu).

---

## Jour 2 — Exploration du contexte bare-metal (serveur dédié)

### Contexte

Vous avez accès à **un serveur dédié** (ex. Grid 5000). Vous y déployez votre logiciel et vous mesurez sa consommation en vous appuyant sur **deux types de mesure** : RAPL (estimation logicielle) et wattmètre externe (mesure physique), lorsque disponibles. Vous analysez en parallèle le **un seul serveur dédié** : aucun jeu de données OVHcloud n’est utilisé ce jour-là (le dataset fourni plus tard concerne uniquement des serveurs hébergeant des VMs). La keynote d’Aurore Vaudatin sur l’ACV vous donne un cadre pour penser l’impact environnemental au-delà de la seule consommation électrique, y compris la phase de fabrication du serveur.

### Instructions

1. **Environnement bare-metal (un serveur)**  
   - Utilisez l’accès Grid 5000 (ou l’environnement fourni) pour déployer votre application sur le serveur mis à disposition.  
   - Effectuez des mesures de puissance et % CPU pour votre logiciel. **Mettez en regard deux sources de mesure lorsqu’elles sont disponibles** :  
     - **RAPL** (Running Average Power Limit — métriques exposées par le matériel / Scaphandre) ;  
     - **wattmètre externe** (mesure au niveau de la prise ou PDU).  
   - Comparez les valeurs obtenues (écarts, cohérence, limites de chaque méthode) et documentez vos observations.

2. **Visualisation de vos mesures**  
   - À partir des mesures effectuées sur votre serveur, tracez la **consommation (W)** en fonction du **% CPU** (et éventuellement de la mémoire). Comparez les courbes ou points obtenus selon la source (RAPL vs wattmètre externe) si les deux sont disponibles.

3. **Impact environnemental (usage + fabrication)**  
   - Recalculez l’**eqCO₂** lié à la **consommation électrique** de votre logiciel sur ce serveur (facteur d’émission adapté si localisation connue).  
   - En vous appuyant sur la **méthodologie OVHcloud** (document Impact Tracker), réfléchissez à l’**eqCO₂ lié à la fabrication du serveur** : comment l’allouer à votre logiciel (amortissement sur la durée de vie, part d’utilisation, etc.) ? Proposez un ordre de grandeur ou une méthode d’estimation et documentez vos hypothèses.  
   - Consultez les ressources OVH (méthodo Impact Tracker, GHGP) pour le cadre serveur dédié et localisation.

### Questions pour la réflexion (Jour 2)

- **Q2.1** Quelle est la part de consommation **statique** (serveur à l’arrêt ou idle) vs **dynamique** (liée à la charge) dans le jeu de données ? En quoi cela influence-t-il le choix d’hébergement (partage vs dédié) ?
- **Q2.2** Comment le choix du **type de serveur** et de la **localisation** du datacenter modifie-t-il l’impact (énergie et CO₂) dans les documents OVH / GHGP ?
- **Q2.3** En quoi l’ACV (keynote Aurore) dépasse-t-elle la seule mesure « consommation électrique → CO₂ » ? Quelles étapes du cycle de vie ou quels autres impacts gardez-vous en tête pour la suite ?
- **Q2.4** Quelles hypothèses avez-vous faites pour extrapoler du laptop au serveur bare-metal ? Quelles sont les principales sources d’incertitude ?

### Éléments statistiques (Jour 2)

- **Descriptif** : moyenne, écart-type, min, max par type de serveur (ou par machine) pour W et % CPU.
- **Régression** : ajuster un modèle W = f(%CPU), éventuellement par sous-groupe (type de serveur). Interpréter les coefficients et le R².
- **Résidus** : tracer résidus vs % CPU (ou vs valeurs prédites), vérifier l’homoscédasticité et l’absence de tendance systématique.
- **Comparaison de modèles** : si plusieurs types de serveurs, comparer les pentes et ordonnées à l’origine (tests ou intervalles de confiance si vu en cours).

### Objectifs de fin de journée

- Comprendre la consommation statique et dynamique d’un serveur dédié.
- Savoir analyser et modéliser (régression simple) la consommation à partir du jeu de données bare-metal.
- Avoir une première extrapolation de la consommation de votre logiciel sur serveur et son eqCO₂.
- Test QCM n°2 (si prévu).

---

## Jours 3–4 — Modélisation du contexte cloud et enrichissements

### Contexte

Vous travaillez sur le **jeu de données 2**, qui inclut des serveurs bare-metal et des **statistiques d’utilisation de VMs** (virtualisation). Le dataset comporte notamment des serveurs **GPU**, des serveurs **non oversubscribed** et **oversubscribed** pour vous donner une idée de ce qui consomme le plus et comment le partage de ressources influence la consommation et l’efficacité. Vous enrichissez votre modèle avec davantage de variables et, si pertinent, des méthodes de prédiction plus avancées.

### Instructions

1. **Analyse du jeu de données 2 (VMs et divers types de serveurs)**  
   - Chargez le jeu de données 2. Repérez les variables : puissance, % CPU, mémoire, stockage, réseau, type (GPU / non-GPU, oversubscribed / non oversubscribed), etc.  
   - Faites une **analyse exploratoire** : distributions, corrélations (matrice ou paires de variables).  
   - Comparez les **consommations moyennes** (ou médianes) entre : serveurs GPU vs non-GPU, oversubscribed vs non oversubscribed. Formuler des hypothèses sur les différences observées.

2. **Modélisation multifactorielle**  
   - Construisez un **modèle de régression multiple** (ou un arbre de régression / modèle simple de ML si vous le souhaitez) pour prédire la consommation (W) à partir de : % CPU, mémoire, stockage, réseau, type de serveur (GPU, sur/sous-abonnement), etc.  
   - Utilisez des variables catégorielles (type GPU, oversubscribed) encodées (ex. one-hot) si nécessaire.  
   - Sélectionnez un sous-ensemble de variables pertinent (critères : R², AIC, ou validation croisée selon le niveau). Interprétez les signes des coefficients (quelle variable augmente ou diminue la consommation).

3. **Métriques datacenter (PUE, WUE)**  
   - Intégrez dans votre raisonnement le **PUE** (Power Usage Effectiveness) et, si fourni ou documenté, le **WUE** (Water Usage Effectiveness) ou d’autres métriques d’équipements annexes du datacenter.  
   - Expliquez comment vous passeriez de la consommation du serveur à une consommation « site » (bâtiment, refroidissement) en utilisant un PUE typique.  
   - Indiquez comment cela modifie l’eqCO₂ (et éventuellement l’eau) dans votre présentation.

4. **Estimation consommation en environnement cloud pour votre logiciel**  
   - À partir de votre modèle (et des hypothèses sur la charge CPU/mémoire de votre logiciel en environnement virtualisé), **estimez** la consommation électrique de votre logiciel s’il tournait sur une VM hébergée sur les serveurs du jeu de données (ex. type de serveur moyen, ou scénario pessimiste/optimiste).  
   - Proposez un **scénario GPU** si pertinent (ex. si votre logiciel ou un équivalent pourrait utiliser un GPU) et comparez à un scénario sans GPU.  
   - Donnez une fourchette (point estimate + ordre de grandeur d’incertitude) et l’eqCO₂ associé.

5. **Bonnes pratiques**  
   - À partir des résultats (impact du sur/sous-abonnement, GPU vs CPU, PUE), rédigez une courte liste de **bonnes pratiques** pour réduire l’impact énergétique (et CO₂) d’un déploiement logiciel (choix du type d’instance, localisation, partage de ressources, etc.).

### Questions pour la réflexion (Jours 3–4)

- **Q3.1** En quoi l’**oversubscription** (sur-abonnement) modifie-t-elle la consommation totale du serveur et l’efficacité par VM ? Quels arbitrages entre utilisation des ressources et impact environnemental ?
- **Q3.2** Quelle est l’ordre de grandeur de la consommation des serveurs **GPU** par rapport aux serveurs CPU dans le dataset ? Comment l’usage de l’IA (keynote Anne-Laure) vous amène-t-il à réfléchir à la place du GPU dans l’impact global ?
- **Q3.3** Comment le **PUE** (et éventuellement le WUE) change-t-il votre estimation d’impact par kWh consommé au niveau du datacenter ?
- **Q3.4** Quelles variables vous ont semblé les plus discriminantes pour prédire la consommation (CPU, mémoire, type GPU, oversubscribed) ? Quelles variables manqueraient dans un dataset réel pour affiner encore l’estimation ?
- **Q3.5** Quelles **limites** de votre méthodologie (données, hypothèses, modèle) comptez-vous présenter clairement lors de la soutenance ?

### Éléments statistiques (Jours 3–4)

- **Comparaisons de groupes** : comparaison des distributions de W (ou kWh) entre GPU vs non-GPU, oversubscribed vs non oversubscribed (moyennes, écarts-types, boxplots). Commenter la significativité des écarts (test t ou non paramétrique si approprié).
- **Régression multiple** : interprétation des coefficients, R² ajusté, analyse des résidus.  
- **Sélection de variables** : critère R², AIC ou validation croisée pour un modèle parcimonieux.
- **Incertitude** : fourchette d’estimation pour votre logiciel (ex. intervalle de confiance sur la prédiction, ou scénarios min/max selon les hypothèses).

### Objectifs de fin des Jours 3–4

- Avoir analysé le jeu de données 2 (VMs, GPU, oversubscribed) et identifié les facteurs qui influencent le plus la consommation.
- Avoir construit un modèle multifactoriel (régression multiple ou équivalent) et intégré PUE (et éventuellement WUE).
- Avoir une estimation de la consommation et de l’eqCO₂ de votre logiciel en environnement cloud, avec bonnes pratiques et limites identifiées.

---

## Jour 5 — Finalisation et restitution

### Matin : finalisation du projet et documentation

- **Périmètre** : Rédigez clairement ce qui est dans le scope de votre étude (logiciel, types de serveurs, périmètre géographique, périmètre ACV si abordé) et ce qui est hors scope.
- **Limites** : Listez les limites de la méthodologie (qualité des données, hypothèses d’extrapolation, facteurs d’émission, PUE moyen, etc.).
- **Code et reproductibilité** : Vérifiez que le dépôt GitLab contient le code (Python), les notebooks ou scripts d’analyse, et un README expliquant comment reproduire les résultats.
- **Préparation de l’oral** : Préparez la présentation en équipe (voir ci-dessous).

### Après-midi : présentation orale par équipes (~4 personnes)

Chaque équipe présente (durée selon consignes des encadrants) :

1. **Contexte et objectif**  
   Logiciel étudié, objectif de la démarche (mesure → bare-metal → estimation cloud).

2. **Méthodologie**  
   - Outils (Scaphandre, Python, jeux de données).  
   - Modèles utilisés (régression simple, multiple, autres).  
   - Choix des facteurs d’émission et du PUE.

3. **Résultats**  
   - Consommation sur laptop, sur serveur dédié (ou extrapolée), **estimation en environnement cloud** (point estimate + fourchette).  
   - Équivalent CO₂ pour chaque contexte.  
   - Comparaison GPU vs non-GPU, oversubscribed vs non oversubscribed (résumé des résultats du dataset).

4. **Limites reconnues**  
   - Hypothèses, données manquantes, incertitudes sur les facteurs d’émission et le PUE.  
   - Ce que vous feriez pour améliorer l’étude avec plus de temps ou de données.

5. **Réflexions**  
   - Prise de conscience sur la matérialité du cloud et l’impact CO₂.  
   - Autres impacts mentionnés (eau, IA, etc.) sans les traiter en détail.  
   - Bonnes pratiques proposées pour réduire l’impact.

Le jury attend une **démonstration** (résultats, graphiques) et un **recul critique** (méthodologie, limites, réflexion), pas uniquement un exposé technique.

---

## Livrables attendus

- **Code** : dépôt GitLab avec scripts/notebooks Python, données ou références aux jeux de données, README.
- **Présentation orale** : support (slides) + démonstration, avec méthodologie, estimations, limites et réflexions.
- **Documentation** : périmètre et limites écrits (dans le dépôt ou dans les slides, selon consignes).

---

## Ressources utiles (rappel)

- OVH : [méthodo Impact Tracker](https://corporate.ovhcloud.com/sites/default/files/2025-07/methodo_impacttracker_fr.pdf), GHGP ICT Sector Guide.
- Keynotes : Grégory Lebourg (matérialité du cloud), Anne-Laure Ligozat (IA), Aurore Vaudatin (ACV).
- Jeu de données (serveurs hébergeant des VMs, OVHcloud), Scaphandre, Grid 5000 (comptes et accès selon organisation).

Bonne semaine de TP.
