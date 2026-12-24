# A2 — Plan de mission

Préparé par : Rayan Dahel

Date : 1er octobre 2026

Référence : A2

Version : 1.4

## 1. Objectifs

Évaluer la conception et l'efficacité opérationnelle des huit contrôles ITGC sur l'application du grand livre, puis formuler des constats et des recommandations.

Le grand livre est retenu parce qu'il produit les états financiers et alimente les rapports réglementaires transmis à la FINMA.

## 2. Périmètre

### 2.1 Inclus

| Élément | Détail |
|---|---|
| Système | Application du grand livre, y compris la production des états financiers et des rapports réglementaires |
| Période | T3 2026, du 1er juillet au 30 septembre 2026 |
| Contrôles | Les huit contrôles ci-dessous |

| Réf. | Contrôle |
|---|---|
| A01 | Approbation des accès avant attribution |
| A02 | Retrait des anciens droits après mutation |
| A03 | Désactivation des accès après départ |
| A04 | Revue trimestrielle des accès |
| A05 | Revue spécifique des comptes à privilèges |
| A06 | Approbation des changements par le CAB |
| A07 | Tests de recette (UAT) avant mise en production |
| A08 | Séparation des rôles en mise en production |

Les intitulés sont ceux de A3 RCM. Les règles de test sont dans A1 Contexte.

### 2.2 Exclus

- Base de données et serveurs qui hébergent le grand livre.
- Couches système d'exploitation et réseau.
- Gestion des opérations (sauvegardes, monitoring, batch).
- Gestion des incidents et des problèmes.
- Gestion des tiers et des fournisseurs.
- Sécurité physique.
- Continuité d'activité et plan de reprise.
- Autres applications que le grand livre.

Ces éléments sont hors du périmètre retenu pour cette mission, centrée sur l'application du grand livre. Ils pourraient faire l'objet d'une mission ultérieure.

## 3. Approche

Six contrôles reçoivent un test complet : A01, A03, A04, A05, A06 et A08.

Deux contrôles reçoivent un test allégé : A02 et A07. Leur risque est en partie couvert par d'autres contrôles. A04 rattrape les droits non retirés après une mutation, et A06 limite le risque d'A07, car le CAB vérifie la preuve de recette avant d'approuver un changement.

Chaque contrôle fait l'objet d'un walkthrough, d'une validation des IPE, puis d'un test d'efficacité. Le détail des attributs, des populations et des tailles d'échantillon est dans A4 Programme et échantillonnage.

## 4. Calendrier

| Étape | Date |
|---|---|
| Lancement de la mission | 1er octobre 2026 |
| Envoi des demandes de preuves (B1), vague 1 | 2 octobre 2026 |
| Date limite de réponse aux demandes, vague 1 | 9 octobre 2026 |
| Envoi des demandes de preuves (B1), vague 2 (échantillons) | 16 octobre 2026 |
| Date limite de réponse aux demandes, vague 2 | 23 octobre 2026 |
| Travail sur le terrain | octobre et novembre 2026 |
| Réunion de clôture et remise du rapport | décembre 2026 |
| Suivi des actions | T1 2027 |

## 5. Équipe et interlocuteurs

| Rôle | Interlocuteur |
|---|---|
| Auditeur | R.D |
| Propriétaire applicatif du grand livre | Responsable de la comptabilité |
| Administrateur applicatif | Équipe IT Applications |
| Support IT (désactivation des accès) | Service desk |
| Changements | CAB, responsable des changements, DSI |
| Recette (UAT) | Utilisateur métier désigné par le responsable de la comptabilité |
| Mises en production | Responsable des mises en production |
| Ressources humaines | RH, pour la liste mensuelle et les notifications de départ |

## 6. Déroulement de la mission

Une réunion de lancement est tenue avec le propriétaire applicatif et l'IT. Elle fixe le périmètre, le calendrier et les points de contact.

Une réunion de clôture présente les constats à la direction et au propriétaire applicatif.

Le rapport est diffusé à la direction, au propriétaire applicatif et au comité d'audit.

## 7. Livrables

- A_Planification : contexte, plan de mission, RCM, programme et échantillonnage.
- B_Preuves : demandes, registre, dictionnaire, spécification, données.
- C_Tests : walkthroughs, IPE, tests par contrôle.
- D_Constats : exceptions, constats, plan d'actions, suivi.
- E_Rapport : rapport d'audit, note de synthèse, validation.

Le corrigé est ajouté dans `Z_Corrige_scelle/` en fin de mission.

## 8. Hypothèses et limites

Les hypothèses de volumes, la méthode et les limites de la mission sont décrites dans 00-1 Méthodologie et hypothèses. Elles ne sont pas reprises ici.

## 9. Validation

| Rôle | Nom | Date | Signature |
|---|---|---|---|
| Auditeur | Rayan Dahel | 1er octobre 2026 | |
| Revue | Non applicable, auditeur seul (voir 00-1 Méthodologie et hypothèses, limites) | | |
