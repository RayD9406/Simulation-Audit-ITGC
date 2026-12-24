# A1 — Contexte

Préparé par : Rayan Dahel

Date : 1er octobre 2026

Référence : A1

Version : 1.10

## 1. Entité

La Banque Léman & Cie SA est une banque privée suisse fictive, établie à Genève et supervisée par la FINMA. Son activité couvre la gestion de fortune, le conseil en placement et le dépôt de titres. Elle emploie 250 collaborateurs sur un seul site opérationnel.

## 2. Environnement IT

Le système dans le périmètre est l'application du grand livre, celle qui produit les états financiers. Elle alimente aussi les rapports réglementaires transmis à la FINMA.

Les utilisateurs se connectent au grand livre avec leur compte Active Directory. Les profils sont attribués dans le grand livre par l'administrateur applicatif. Quelques comptes techniques locaux existent en dehors d'Active Directory.

Les mises en production sont enregistrées dans le journal du système de déploiement, indépendant de ServiceNow. Le grand livre conserve l'historique des ajouts, retraits et modifications de droits.

La base de données et les serveurs qui hébergent le grand livre existent, mais ils sont hors périmètre (voir A2, section Exclus).

### 2.1 Organisation des rôles

| Rôle | Qui |
|---|---|
| Propriétaire applicatif du grand livre | Responsable de la comptabilité |
| Administrateur applicatif (création et modification des profils dans le grand livre) | Équipe IT Applications |
| Développement des changements | Éditeur du logiciel pour le code, équipe IT Applications pour le paramétrage interne |
| Mise en production | IT Operations, sous la responsabilité du responsable des mises en production |
| Validation de la recette (UAT) | Utilisateur métier, désigné par le responsable de la comptabilité |
| Approbation des changements | DSI ou responsable des changements (les autres membres du CAB assistent à la revue sans signer) |
| Notification des départs | RH, par e-mail au support IT pour chaque départ ; le support IT ouvre un ticket de départ dans ServiceNow ; la liste mensuelle sert au rapprochement |

### 2.2 Environnements

Les environnements de développement, de recette et de production sont séparés. Les changements sont développés et testés hors production, puis mis en production après approbation.

### 2.3 Populations de référence

- 250 collaborateurs, environ 400 comptes Active Directory au total.
- Environ 100 comptes du grand livre : environ 85 comptes `Utilisateur (relié à AD)`, environ 10 comptes `Compte de service (relié à AD)`, environ 5 comptes `Technique local`. C'est la population de test pour les contrôles d'accès au grand livre.
- Environ 19 attributions de droits sur T3 : 7 créations de comptes pour les nouveaux arrivants et 12 changements de profil liés aux mutations.
- Environ 12 mutations et 7 départs sur T3.
- Environ 40 changements sur le grand livre sur T3.
- Environ 6 comptes à privilèges sur le grand livre. Ce chiffre est distinct des quelque 25 comptes à privilèges Active Directory.

Les comptes techniques locaux ne font pas l'objet d'un contrôle séparé. Ils sont couverts par la revue périodique des accès (A04) et par la revue spécifique des comptes à privilèges (A05) lorsqu'ils disposent de privilèges.

## 3. Cadre réglementaire et référentiels

La banque est soumise à la loi sur les banques (LB), à l'ordonnance sur les banques (OB) et à la circulaire FINMA 2023/1 « Risques et résilience opérationnels – banques ». La loi fédérale sur la protection des données (LPD) révisée s'applique également.

Référentiels d'audit : COBIT 2019 (ISACA), ISO/IEC 27001:2022 et ISO/IEC 27002:2022, normes IIA 2024. ISAE 3402 et SOC 1 servent de référence conceptuelle pour structurer les tests.

DORA (règlement UE 2022/2554) est cité comme point de comparaison sur la résilience opérationnelle numérique. Il n'a pas de valeur réglementaire directe pour une banque suisse.

Politiques internes utilisées comme critères de test : sécurité de l'information, gestion des accès, gestion des changements, séparation des tâches.

## 4. Règles internes (critères de test)

Précision préalable : les délais exprimés en jours ouvrés s'entendent du lundi au vendredi, hors jours fériés genevois (1er août, Jeûne genevois le jeudi qui suit le premier dimanche de septembre). La date de sortie d'un collaborateur est son dernier jour travaillé ; une connexion au grand livre ce jour-là n'est pas une anomalie.

| Règle | Critère |
|---|---|
| Création d'accès (A01) | Ticket ServiceNow, approbation du manager et du propriétaire applicatif avant attribution au grand livre. Cette règle s'applique aussi à tout ajout de droits sur un compte existant, y compris lors d'une mutation. |
| Mutation (A02) | Ticket, approbation du manager. Les droits existants sont revus et les droits non nécessaires au nouveau rôle sont retirés dans un délai de 5 jours ouvrés après la date de mutation. Le ticket porte la trace de l'approbation et du retrait. |
| Départ (A03) | Les RH envoient un e-mail au support IT pour chaque départ. Le support IT ouvre un ticket ServiceNow de type Départ. La liste mensuelle des RH sert de rapprochement. Les accès sont désactivés sous 1 jour ouvré après la date de sortie. La désactivation du compte Active Directory coupe l'accès au grand livre. |
| Revue périodique des accès (A04) | Revue trimestrielle par le propriétaire applicatif. La liste des comptes est extraite du grand livre par l'administrateur applicatif, inclut les comptes techniques locaux, et est signée par le propriétaire applicatif. Preuve conservée : l'extraction signée. Les écarts sont corrigés sous 30 jours. La revue testée est celle du T2 2026, réalisée en juillet 2026. |
| Accès à privilèges (A05) | Identification des comptes à privilèges sur le grand livre, justification documentée, approbation, revue trimestrielle spécifique par le propriétaire applicatif, limitation au strict nécessaire. La revue spécifique testée est celle du T2 2026, réalisée en juillet 2026, comme pour A04. |
| Comptes techniques locaux | Chaque compte local a un responsable nommé. Il est inclus dans la revue trimestrielle des accès (A04) et dans la revue spécifique des comptes à privilèges (A05) lorsqu'il dispose de privilèges. Son mot de passe est changé au moins tous les 180 jours. La règle des 180 jours ne s'applique qu'aux comptes techniques locaux : les comptes reliés à AD s'authentifient par SSO, leur mot de passe est géré dans Active Directory. |
| Approbation des changements (A06) | Passage en CAB et approbation avant mise en production. L'approbation est donnée par le DSI ou le responsable des changements ; les autres membres du CAB assistent à la revue sans signer. Le CAB vérifie la preuve de recette (UAT) avant d'approuver. Pour les changements urgents, approbation par le DSI ou le responsable des changements, régularisée au CAB suivant, et au plus tard sous 5 jours ouvrés ; la preuve de recette est vérifiée lors de la régularisation. La trace figure dans le ticket. |
| Tests des changements (A07) | Recette (UAT) dans un environnement non-production avant mise en production, validée par un utilisateur métier. Résultats documentés et validés. |
| Séparation des tâches en mise en production (A08) | Le développeur ne met pas en production. Le testeur est distinct du développeur. L'approbateur est distinct du réalisateur de la mise en production. La vérification de la séparation des rôles est faite sur le ticket de mise en production (MEP) par le responsable des mises en production, ou par la personne qui réalise la MEP. Le CAB intervient sur l'approbation du changement (A06), pas sur cette vérification. |

## 5. Période auditée

Du 1er juillet au 30 septembre 2026 (T3 2026).

Pour A04 et A05, la revue testée est celle du T2 2026, réalisée en juillet 2026. La revue du T3 2026 est réalisée en octobre 2026 et sort donc de la période auditée.

## 6. Enjeux

Fiabilité des états financiers, fiabilité des rapports réglementaires transmis à la FINMA, protection des accès au grand livre, intégrité des changements, conformité FINMA.

## 7. Objectif de la mission

Évaluer la conception et l'efficacité opérationnelle des huit contrôles ITGC (A01 à A08) sur l'application du grand livre, puis formuler des constats et des recommandations.
