# 00-1 — Méthodologie et hypothèses

Préparé par : Rayan Dahel

Date : 1er octobre 2026

Référence : 00-1

Version : 1.8

## 1. Objet

Ce document fixe la méthode, les hypothèses, les référentiels et les limites de la simulation d'audit ITGC menée sur la Banque Léman & Cie SA (fictive). C'est le document de référence du dossier.

## 2. Hypothèses

La banque est une banque privée suisse fictive, basée à Genève, supervisée par la FINMA.

Période auditée : du 1er juillet au 30 septembre 2026 (T3 2026).

Système dans le périmètre : l'application du grand livre, celle qui produit les états financiers.

Les données sont générées par un programme Python (`generate.py`), écrit avec l'aide de l'IA à partir de la spécification B4. Aucune donnée réelle n'est utilisée.

Volumes retenus :

- 250 collaborateurs et environ 400 comptes Active Directory au total.
- Environ 100 comptes du grand livre : environ 85 comptes `Utilisateur (relié à AD)`, environ 10 comptes `Compte de service (relié à AD)`, environ 5 comptes `Technique local`. C'est la population de test pour les contrôles d'accès au grand livre.
- Environ 19 attributions de droits sur T3 : 7 créations de comptes pour les nouveaux arrivants et 12 changements de profil liés aux mutations.
- Environ 12 mutations et 7 départs sur T3.
- Environ 40 changements sur le grand livre sur T3.
- Environ 6 comptes à privilèges sur le grand livre. Ce chiffre est distinct des quelque 25 comptes à privilèges Active Directory.

## 3. Référentiels

Référentiels généraux : COBIT 2019 (ISACA), ISO/IEC 27001:2022 et ISO/IEC 27002:2022, normes IIA 2024. ISAE 3402 et SOC 1 sont utilisés comme référence conceptuelle pour structurer les tests.

Cadre suisse applicable à une banque : loi sur les banques (LB), ordonnance sur les banques (OB), circulaire FINMA 2023/1 « Risques et résilience opérationnels – banques », loi fédérale sur la protection des données (LPD) révisée.

DORA (règlement UE 2022/2554) est cité comme point de comparaison sur la résilience opérationnelle numérique. Il n'a pas de valeur réglementaire directe pour une banque suisse.

## 4. Périmètre

### 4.1 Inclus

Gestion des accès : création (A01), mutation (A02), départ (A03), revue périodique (A04), accès à privilèges (A05), y compris les comptes techniques locaux (testés dans A04 et A05).

Gestion des changements : approbation (A06), tests (A07), séparation des tâches en mise en production (A08).

Application du grand livre et production des états financiers.

### 4.2 Exclus

Couches base de données, système d'exploitation et réseau. Gestion des opérations (sauvegardes, monitoring, batch). Gestion des incidents et des problèmes. Gestion des tiers et des fournisseurs. Sécurité physique. Continuité d'activité et plan de reprise. Autres applications que le grand livre.

## 5. Approche

### 5.1 Étapes de l'audit

1. Planification : contexte, plan de mission, RCM, programme, échantillonnage.
2. Collecte des preuves : demandes, registre, dictionnaire.
3. Tests : walkthroughs, validation IPE, tests d'efficacité.
4. Analyse des exceptions : vraie déficience, faux positif ou défaut de qualité.
5. Constats : condition, critère, cause, risque, recommandation, gravité, contrôle compensatoire.
6. Rapport, synthèse et suivi des actions.

### 5.2 Étapes propres à la simulation

1. Spécification des données (B4).
2. Génération des données par un programme Python (`generate.py`), écrit avec l'aide de l'IA à partir de la spécification.
3. Scellement du corrigé, du programme de génération et du dossier `_vague2/`, et publication des empreintes dans le README.
4. Comparaison des résultats au corrigé (E3), en fin de mission.

Les étapes 5.2 n'existent pas dans un audit réel. Elles sont isolées ici pour que le lecteur distingue ce qui relève de la méthode d'audit et ce qui relève de l'exercice de simulation.

## 6. Échantillonnage

Pour les contrôles manuels transactionnels, le tirage est aléatoire simple sans remise. Pour les contrôles périodiques, la totalité des occurrences sur T3 est testée.

Aucun contrôle automatisé dans le périmètre. A08 est manuel. La séparation des rôles est vérifiée sur le ticket de mise en production (MEP) par le responsable des mises en production, ou par la personne qui réalise la MEP. Le CAB intervient sur l'approbation du changement (A06), pas sur cette vérification.

Chaque papier de travail (C3 à C9) documente la méthode de tirage, la liste des nombres tirés, la liste des éléments sélectionnés et la date du tirage. Si le tirage est fait sous Python, le seed est également indiqué. Sous Excel, la fonction ALEA ne permet pas de fixer une graine : c'est la liste des nombres tirés qui fait foi.

Les tailles sont détaillées dans A4.

## 7. Scellement du corrigé et des artefacts de génération

Le corrigé (`Z_Corrige_scelle/Corrige.xlsx`) est produit par le programme de génération, à partir des anomalies qu'il injecte. Il reste hors du dépôt Git pendant toute la durée des tests. Son empreinte SHA-256 est publiée dans le README juste après la génération.

Le programme de génération (`generate.py`), qui contient la logique des anomalies, est conservé hors dépôt. Son empreinte SHA-256 est publiée dans le README en même temps que celle du corrigé. Le programme n'est ouvert qu'à la fin, en même temps que le corrigé.

Le dossier des preuves de vague 2 (`_vague2/`), qui contient les tickets, e-mails, preuves de recette et justifications pour toute la population, est conservé hors dépôt. Son empreinte SHA-256 est publiée dans le README en même temps que les deux autres, juste après la génération. Il est ouvert à l'étape de réception (B2), après le tirage des échantillons, et seules les preuves des éléments sélectionnés sont utilisées et documentées dans B2.

Les trois empreintes sont publiées ensemble, avant toute ouverture, y compris celle des données de `B5_Donnees/`.

Aucun autre document ne reprend ces trois empreintes. Elles figurent uniquement dans le README.

Le corrigé n'est ouvert qu'à la fin, pour la comparaison dans E3. Il est ensuite ajouté dans `Z_Corrige_scelle/` pour la traçabilité finale du dossier.

## 8. Gravité et tolérance zéro

### 8.1 Échelle

| Gravité | Définition | Délai d'action |
|---|---|---|
| Élevée | Exception sur un contrôle clé avec impact direct et significatif sur la fiabilité des états financiers, sans contrôle compensatoire efficace, ou présentant un risque de fraude significatif. | 30 jours |
| Moyenne | Exception sur un contrôle important avec impact limité sur la fiabilité des états financiers, ou contrôle compensatoire partiel. | 90 jours |
| Faible | Exception isolée, impact mineur, contrôle compensatoire efficace. | 180 jours |

### 8.2 Tolérance zéro

Pour les tests de contrôles, une seule exception sur l'échantillon suffit à conclure que le contrôle n'est pas efficace sur la période. Un contrôle compensatoire ne rend pas le contrôle testé efficace. Il peut seulement réduire la gravité de la déficience. Aucune exception n'est écartée sans analyse.

## 9. Limites

- Données fictives.
- Pas d'entretiens réels.
- Période de 3 mois. Un audit ITGC réel couvre normalement l'année complète. Ici, les tests se limitent à un seul cycle de revue trimestrielle des accès.
- Un seul auditeur, donc pas de revue par les pairs.
- IA utilisée pour l'écriture du programme de génération des données, le cadrage du projet, des conseils de méthode, la relecture des documents et la conversion de fichiers en PDF (voir 00-2 et 00-3).

## 10. Renvois

Critères de test (règles internes) : A1. RCM et référentiels détaillés : A3. Programme et échantillonnage : A4. Spécification des données : B4.
