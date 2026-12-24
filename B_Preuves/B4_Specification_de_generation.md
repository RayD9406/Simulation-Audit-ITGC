# B4 — Spécification de génération

Préparé par : Rayan Dahel

Date : 4 octobre 2026

Référence : B4

Version : 1.9

## 1. Objet

Ce document est le cahier des charges pour la génération des données synthétiques (`B5_Donnees/`), des documents DOC-01 à DOC-07, et du corrigé (`Z_Corrige_scelle/Corrige.xlsx`).

C'est le document de référence de la simulation. Il décrit ce que les données doivent contenir, ce que le fonctionnement normal implique, quels types d'anomalies sont injectés, quels faux positifs et défauts de qualité sont prévus.

Cette étape n'existe pas dans un audit réel. Elle est propre à la simulation, comme rappelé dans `00-1_Methodologie_et_hypotheses.md`.

Le corrigé est produit sur **toute la population**, pas sur un échantillon. L'auditeur tire son échantillon après avoir reçu les données, et compare à l'étape E3 les anomalies de son échantillon à celles du corrigé. Le générateur ne connaît pas et ne peut pas connaître l'échantillon.

## 2. Paramètres généraux

### 2.1 Entité et période

- Banque : Banque Léman & Cie SA (fictive), Genève, supervisée par la FINMA.
- Période auditée : du 1er juillet 2026 au 30 septembre 2026 (T3 2026).
- Extraction des données : 30 septembre 2026 à 23 h 59.

### 2.2 Formats

- Dates : `AAAA-MM-JJ`.
- Dates et heures : `AAAA-MM-JJ HH:MM` (24 heures, sans secondes).
- Encodage CSV : UTF-8.
- Séparateur CSV : point-virgule (`;`).
- Identifiants : voir section 3.

### 2.3 Jours ouvrés

Jours ouvrés : du lundi au vendredi, hors jours fériés genevois.

Jours fériés sur la période T3 2026 :
- 1er août 2026 (fête nationale suisse). Tombant un samedi, sans impact.
- Jeudi 10 septembre 2026 (Jeûne genevois, le jeudi qui suit le premier dimanche de septembre).

Le délai de « 1 jour ouvré » (A03) et le délai de « 5 jours ouvrés » (A02, A06) s'appuient sur cette définition.

Pendant les tests, l'auditeur utilise la fonction `NB.JOURS.OUVRES` avec les jours fériés placés dans une **plage de cellules** (par exemple `Fériés!A1:A2`), contenant les deux dates 2026-08-01 et 2026-09-10. Une constante littérale du type `{2026-08-01 ; 2026-09-10}` ne fonctionne pas avec des dates dans Excel.

### 2.4 Graine du générateur

Le programme de génération fixe une graine (variable `SEED` en tête de `generate.py`). La valeur exacte est choisie par le générateur. Relancer le programme avec la même graine et les mêmes versions de bibliothèques produit les mêmes fichiers.

Cette graine est **distincte** de celle utilisée par l'auditeur pour tirer son échantillon. Le tirage de l'échantillon est effectué après réception des données, documenté dans les papiers de travail C3 à C9 (méthode, liste des nombres tirés, date). Le présent document n'a pas à connaître l'échantillon.

## 3. Référentiels communs

### 3.1 Format des identifiants

| Type | Format | Exemple |
|---|---|---|
| Matricule collaborateur | `EMP-#####` (5 chiffres) | `EMP-00123` |
| Compte du grand livre | `GL-#####` | `GL-00045` |
| Profil du grand livre | `PROF-##` | `PROF-01` |
| Ticket d'accès ServiceNow | `RITM#######` (7 chiffres) | `RITM0012345` |
| Ticket de changement ServiceNow | `CHG#######` | `CHG0001234` |
| Déploiement (journal système) | `DEP-#####` | `DEP-00234` |
| Mouvement de droits | `MVT-#####` | `MVT-00045` |
| Revue des accès | `REV-AAAA-Q#-##` | `REV-2026-Q2-01` |
| Développeur de l'éditeur | `EDITEUR-##` | `EDITEUR-01` |

Les numéros de matricule, de compte et de profil sont attribués sans logique visible (pas de plage réservée, pas de séquence chronologique stricte).

### 3.2 Personnes clés

Les matricules ci-dessous sont **exclus de la plage de tirage aléatoire** des autres collaborateurs. La plage de tirage pour les 250 actifs et les 7 sortis est `EMP-00010` à `EMP-00300`, en évitant tous les matricules fixés ci-dessous.

| Rôle | Matricule | Nom | Prénom | Département |
|---|---|---|---|---|
| Propriétaire applicatif du grand livre | `EMP-00001` | Favre | Claire | Comptabilité |
| DSI | `EMP-00002` | Rochat | Marc | Direction |
| Responsable des changements | `EMP-00003` | Bonvin | Sophie | IT Applications |
| RSSI | `EMP-00004` | Delacroix | Anne | Conformité |
| Responsable Conformité | `EMP-00005` | Mercier | Luc | Conformité |
| Membre CAB (comptabilité 1) | `EMP-00006` | Suter | Marie | Comptabilité |
| Membre CAB (comptabilité 2) | `EMP-00007` | Favre | Paul | Comptabilité |
| Membre CAB (IT Operations) | `EMP-00008` | Chappuis | Yves | IT Operations |
| Membre CAB (IT Applications) | `EMP-00009` | Morand | Nadia | IT Applications |
| Administrateur applicatif principal | `EMP-00055` | Girard | Alain | IT Applications |
| Administrateur applicatif secondaire | `EMP-00056` | Morel | Sylvie | IT Applications |
| Support IT (service desk) | `EMP-00078` | Bertrand | Yves | IT Support |
| Responsable des mises en production | `EMP-00167` | Perrin | Thomas | IT Operations |

Note : `EMP-00009` (Morand Nadia) et `EMP-00056` (Morel Sylvie) sont deux personnes distinctes. `EMP-00008` (Chappuis Yves) et `EMP-00078` (Bertrand Yves) sont deux personnes distinctes, malgré le prénom identique.

### 3.3 Membres du CAB et approbateurs autorisés (DOC-05)

Composition attendue, ~10 personnes :

| Matricule | Rôle | Justification |
|---|---|---|
| `EMP-00002` | Approbateur | DSI, peut approuver un changement urgent |
| `EMP-00003` | Approbateur | Responsable des changements, peut approuver un changement urgent |
| `EMP-00001` | Membre CAB | Propriétaire applicatif du grand livre |
| `EMP-00167` | Membre CAB | Responsable des mises en production |
| `EMP-00004` | Membre CAB | RSSI |
| `EMP-00005` | Membre CAB | Responsable Conformité |
| `EMP-00006` | Membre CAB | Comptabilité |
| `EMP-00007` | Membre CAB | Comptabilité |
| `EMP-00008` | Membre CAB | IT Operations |
| `EMP-00009` | Membre CAB | IT Applications |

**Approbateur d'un changement** : doit être un « Approbateur » de DOC-05 (DSI ou Responsable des changements). Les « Membres CAB » assistent à la revue mais ne signent pas l'approbation. L'attribut A06-c (approbateur autorisé) teste cette exigence : `Approbateur_CAB` doit être `EMP-00002` ou `EMP-00003` pour un changement normal, et pour un changement urgent, l'approbation d'urgence (avant MEP) doit être portée par l'un de ces deux matricules.

C'est cette distinction qui rend l'attribut A06-c testable : un changement approuvé par un simple « Membre CAB » sera une anomalie.

### 3.4 Éditeurs du logiciel

Deux identifiants éditeur sont utilisés pour les développeurs externes (le code est développé par l'éditeur, le paramétrage interne par IT Applications) :

- `EDITEUR-01` (développeur principal)
- `EDITEUR-02` (développeur secondaire)

Ces identifiants n'apparaissent pas dans B5-01 (liste RH). Ils ne figurent que dans B5-07 (champ Developpeur) lorsqu'un changement est développé par l'éditeur.

### 3.5 Profils du grand livre (B5-04)

| Profil | Libellé | Niveau d'accès | Description |
|---|---|---|---|
| `PROF-01` | GL_READ | Lecture | Lecture seule des comptes et des états |
| `PROF-02` | GL_WRITE | Écriture | Saisie et modification des écritures comptables |
| `PROF-03` | GL_REPORT | Écriture | Production des rapports financiers et réglementaires |
| `PROF-04` | GL_ADMIN_READ | Admin | Administration en lecture (consultation des paramètres) |
| `PROF-05` | GL_ADMIN | Admin | Administration complète du grand livre |
| `PROF-06` | GL_RECON | Lecture | Rapprochements et contrôles de cohérence |
| `PROF-07` | GL_AUDIT | Lecture | Accès lecture pour l'audit interne |
| `PROF-08` | GL_PARAM | Écriture | Paramétrage des référentiels comptables |
| `PROF-09` | GL_BATCH | Écriture | Comptes techniques de traitement par lots |
| `PROF-10` | GL_TECH | Admin | Comptes techniques d'administration système |

Les profils à privilèges (au sens de B5-05 et DOC-06) sont `PROF-04`, `PROF-05`, `PROF-08`, `PROF-10`.

### 3.6 Groupes Active Directory

- `GRP_GL_READ` : lecture du grand livre
- `GRP_GL_WRITE` : écriture du grand livre
- `GRP_GL_ADMIN` : administration du grand livre
- `GRP_FINANCE` : collaborateurs de la comptabilité
- `GRP_ALL` : tous les collaborateurs

### 3.7 Organisation et effectifs

- 250 collaborateurs actifs au 30 septembre 2026.
- 7 collaborateurs sortis sur T3 2026.
- ~400 comptes Active Directory : 250 comptes utilisateurs actifs, ~7 comptes utilisateurs désactivés pendant T3 (un compte désactivé de moins par anomalie AN-A03-01 ou AN-A03-02 injectée), ~40 comptes de service actifs, ~103 comptes historiques désactivés avant T3. Total ~400.
- ~100 comptes du grand livre : ~85 comptes de type `Utilisateur (relié à AD)`, ~10 comptes de type `Compte de service (relié à AD)`, ~5 comptes de type `Technique local`. Total ~100.
- ~6 comptes à privilèges sur le grand livre (parmi les comptes ci-dessus, essentiellement des `Utilisateur (relié à AD)` et des `Technique local` avec privilèges).
- ~25 comptes à privilèges Active Directory (administrateurs AD, service accounts).

**Périmètre des départs et mutations** :
- Sur les 7 départs, ~5 concernent des utilisateurs disposant d'un compte du grand livre. Les ~2 autres sont des collaborateurs de départements hors Finance, sans compte du grand livre. Tous les 7 départs sont testés sur la désactivation AD (A03-b, A03-c). Seuls les ~5 départs avec compte du grand livre sont testés sur la connexion post-départ (A03-d).
- Sur les 12 mutations, les 12 concernent des utilisateurs du grand livre (mutations internes à la Finance/Comptabilité). Chaque mutation donne lieu à un changement de profil dans le grand livre, sauf anomalie AN-A02-01.

## 4. Règles par fichier

Pour chaque fichier, les champs et leurs formats sont décrits dans `B3_Dictionnaire_des_donnees.xlsx`. La présente section ne fixe que le volume et les règles de génération.

### 4.1 B5-01 — Liste RH

- **Volume** : ~257 lignes (250 présents au 30/09/2026 + 7 sortis pendant T3).
- **Entrées sur T3** : ~7 créations de comptes (les 7 « nouveaux arrivants » correspondant aux 7 créations de comptes dans B5-03 et B5-06).
- **Mutations sur T3** : 12 (champ `Date_mutation` renseigné, `Ancien_poste`/`Nouveau_poste` et `Ancien_departement`/`Nouveau_departement` renseignés). Toutes concernent des utilisateurs du grand livre.
- **Sorties sur T3** : 7 (`Statut` = `Sorti`, `Date_sortie` renseignée). Environ 5 concernent des utilisateurs du grand livre.
- **Date_sortie** : dernier jour travaillé. Une connexion le jour de `Date_sortie` (avant la fin de journée) n'est pas une anomalie. C'est ce que vérifie le faux positif FP-06.
- **Managers** : chaque collaborateur actif a un manager (`EMP-#####`) dans la plage. Le manager est toujours un collaborateur actif.
- **Cohérence avec B5-02** : chaque collaborateur actif ou sorti pendant T3 dispose d'un compte AD avec le même `employeeID`. Un départ non notifié (AN-A03-01) a bien un compte AD, qui reste actif au 30/09.

### 4.2 B5-02 — Export Active Directory

- **Volume** : ~400 lignes.
  - 250 comptes utilisateurs actifs (les 250 présents au 30/09/2026).
  - ~7 comptes utilisateurs désactivés pendant T3 (les 7 sortis), **un compte désactivé de moins par anomalie AN-A03-01 ou AN-A03-02 injectée** (6 comptes désactivés si une seule anomalie, 5 si les deux).
  - ~40 comptes de service actifs.
  - ~103 comptes historiques désactivés avant T3.
- **`userAccountControl`** : 512 pour actif, 514 pour désactivé. Cohérent avec `Date_desactivation` (renseignée si et seulement si UAC = 514).
- **`Date_desactivation`** (champ reconstitué, équivalent de l'événement 4725) : cohérente avec la date de sortie RH à ± 1 jour ouvré pour les départs normaux. Vide si AN-A03-01 ou AN-A03-02.
- **`lastLogonTimestamp`** : toujours antérieure ou égale à `Date_desactivation` pour un compte désactivé. Pour un compte actif, entre le 15/09/2026 et le 30/09/2026 (précision ~14 jours).
- **`whenCreated`** : antérieure ou égale à la date d'entrée RH pour les comptes créés sur T3. Pour les comptes historiques, date antérieure à 2026.
- **`employeeID`** : vide pour les comptes de service, comme `Nom`, `Prenom` et `Email`. Les comptes historiques désactivés avant T3 portent un matricule absent de B5-01 (collaborateurs partis avant la période).

### 4.3 B5-03 — Comptes du grand livre

- **Volume** : ~100 lignes.
  - ~85 comptes de type `Utilisateur (relié à AD)`.
  - ~10 comptes de type `Compte de service (relié à AD)`.
  - ~5 comptes de type `Technique local`.
  - Total ~100. Le total exact est choisi par le générateur.
- **Un compte, un profil** : chaque compte a un seul `Profil` renseigné (option A retenue).
- **Cohérence avec B5-02** :
  - Pour un compte de type `Utilisateur (relié à AD)` : `sAMAccountName` correspond à un compte AD de B5-02, `Matricule` correspond à `employeeID` de B5-02, `Date_creation` correspond à `whenCreated` de B5-02.
  - Pour un compte de type `Compte de service (relié à AD)` : `sAMAccountName` correspond à un compte AD de B5-02, `Matricule` est vide, `Date_creation` correspond à `whenCreated` de B5-02.
  - Pour un compte de type `Technique local` : `sAMAccountName` vide, `Matricule` vide, `Date_creation` libre.
- **Cohérence avec B5-05** : les ~6 comptes à privilèges de B5-05 correspondent à des comptes de B5-03 dont le `Profil` est `PROF-04`, `PROF-05`, `PROF-08` ou `PROF-10`. Réciproquement, tout compte de B5-03 ayant l'un de ces profils figure dans B5-05. Aucune création ni mutation de T3 n'attribue un profil à privilèges.
- **`Date_derniere_connexion`** : pour un compte actif, entre le 01/09/2026 et le 30/09/2026. Pour un compte désactivé, antérieure ou égale à `Date_desactivation`. Sauf anomalie A03-d (connexion post-départ). Pour un collaborateur sorti dont le compte est resté actif (AN-A03-01 ou AN-A03-02), cette date et `lastLogonTimestamp` (B5-02) sont antérieures ou égales à `Date_sortie`, sauf AN-A03-04 pour la connexion au grand livre.
- **`Date_dernier_changement_mot_de_passe`** : renseigné **uniquement pour les comptes `Technique local`** (les comptes reliés à AD s'authentifient par SSO, leur mot de passe est géré dans Active Directory). Pour les comptes `Technique local`, la date est entre le **2026-04-03** (limite des 180 jours avant le 30/09/2026) et le 30/09/2026, afin que la grande majorité respecte la règle « moins de 180 jours ». Pour les comptes `Utilisateur (relié à AD)` et `Compte de service (relié à AD)`, le champ est vide.
- **Dates de création** : réparties de 2010 à 2026, cohérentes avec l'ancienneté des comptes. Aucune logique séquentielle visible.
- **Dates de désactivation** : vides pour les comptes actifs, renseignées pour les comptes désactivés. Seuls les ~5 départs de T3 avec un compte du grand livre génèrent une désactivation dans B5-03 (les ~2 départs sans compte GL n'apparaissent pas dans B5-03). Sauf AN-A03-01 ou AN-A03-02. S'y ajoutent les comptes à retirer identifiés par la revue du T2 (voir 4.10).
- **Snapshot au 30/06/2026** (population utilisée pour la revue A04) : comptes dont `Date_creation ≤ 2026-06-30` et (`Date_desactivation` vide ou > 2026-06-30). Pour les comptes mutés pendant T3, le profil affiché au 30/06/2026 est **l'ancien profil** (avant la mutation) — cette précision sert à la cohérence de B5-10 (A04).

### 4.4 B5-04 — Profils du grand livre

- **Volume** : 10 lignes (voir section 3.5).
- **`Comptes_associes`** : somme = ~100 (nombre total de comptes B5-03).

### 4.5 B5-05 — Comptes à privilèges du grand livre

- **Volume** : ~6 lignes.
- **Cohérence** : chaque `Compte_ID` de B5-05 existe dans B5-03 et son `Profil` est un profil à privilèges (voir section 3.5).
- **Répartition** : ~4 comptes `Utilisateur (relié à AD)` + ~2 comptes `Technique local` avec privilèges.
- **`Approbateur`** : matricule du Propriétaire applicatif (`EMP-00001`) ou du DSI (`EMP-00002`).
- **`Responsable_nomme`** : matricule d'un responsable nommé (IT Applications ou IT Operations) pour les comptes locaux ; vide pour les comptes utilisateurs.
- **`Date_nomination`** : entre 2024 et 2026.

### 4.6 B5-06 — Tickets d'accès ServiceNow

- **Volume** : 26 tickets (7 créations, 12 mutations, 7 départs), **sauf anomalie AN-A03-01** (départ non notifié → 25 tickets, 6 départs). AN-A02-01 ne change pas le volume : le ticket de mutation existe dans B5-06, mais aucun mouvement de droits correspondant dans B5-12.
- **Circuit des départs** : les RH envoient un e-mail au support IT, qui ouvre un ticket ServiceNow de type `Départ`. Dans les données, seule la trace du ticket est conservée dans B5-06 ; les e-mails RH sont conservés comme preuves de vague 2 (voir section 9.3). Un départ sans ticket est une anomalie (AN-A03-01), ce qui signifie que soit l'e-mail n'a pas été envoyé, soit le support n'a pas créé le ticket — indistinguable dans les données.
- **Cohérence** : chaque ticket est rattaché à un `Beneficiaire_Matricule` de B5-01. Pour une création, le compte n'existe pas encore avant le ticket et correspond à un nouveau compte de B5-03. Pour une mutation, `Compte_ID_concerne` existe dans B5-03. Pour un départ, `Compte_ID_concerne` existe dans B5-03 et sera désactivé après le ticket, sauf AN-A03-01 ou AN-A03-02. Pour les ~2 départs sans compte du grand livre, `Compte_ID_concerne` est vide.
- **`Profil_demande`** : pour une création, profil initial demandé. Pour une mutation, nouveau profil demandé (l'ancien profil est dans B5-12).
- **Dates cohérentes** : `Date_demande` < `Date_approbation_manager` < `Date_approbation_proprietaire` < `Date_creation_compte_ou_attribution` pour la majorité des tickets. Sauf anomalie A01-d (approbation postérieure) ou AN-A02-01 (attribution non exécutée).
- **`Statut`** : `Fermé` pour tous les tickets finalisés.

### 4.7 B5-07 — Tickets de changement

- **Volume** : ~40 changements.
- **Répartition** : ~35 normaux, ~5 urgents (`Type` = `Urgent`).
- **Cohérence avec B5-11** : chaque changement mis en production figure dans B5-11 (via `Change_ID`), sauf cas d'anomalie A06-a.
- **`Developpeur`** : soit un matricule interne (`EMP-#####`), soit un identifiant éditeur (`EDITEUR-01` ou `EDITEUR-02`). Environ 60 % éditeur, 40 % interne.
- **`Testeur`** : c'est le **validateur de la recette**, un utilisateur métier de la comptabilité (matricule EMP-##### de B5-01, département Finance ou Comptabilité). C'est ce champ qui porte l'attribut A07-c (validation par un utilisateur métier). B3 Dictionnaire des données précise ce sens du champ.
- **`Approbateur_CAB`** : matricule d'un « Approbateur » de DOC-05 (`EMP-00002` DSI ou `EMP-00003` Responsable des changements). Un simple « Membre CAB » ne suffit pas pour A06-c.
- **`Realisateur_mep`** : matricule d'un membre de l'IT Operations (`EMP-#####`), **sauf pour AN-A08-01 et AN-A08-03** où le réalisateur n'est pas un membre d'IT Operations (voir section 6.9 pour les deux cas). Dans ces cas, la règle de génération « réalisateur ∈ IT Operations » n'est pas respectée ; c'est intentionnel et déclaré. Le champ `Lanceur_ID` de B5-11 porte la même personne que `Realisateur_mep` pour ces changements, pour ne pas contredire le ticket.
- **`Environnement`** : `PROD` pour toutes les mises en production.
- **`Environnement_test`** : `RECETTE` ou `PREPROD` (jamais `PROD`, sauf anomalie A07-b).
- **Dates pour les changements normaux** : `Date_demande` < `Date_approbation_CAB` < `Date_mep`. Le champ `Date_regularisation_CAB` reste vide.
- **Dates pour les changements urgents** :
  - `Date_approbation_CAB` porte l'**approbation d'urgence avant la mise en production** (par le DSI ou le Responsable des changements). Elle est antérieure à `Date_mep`. C'est ce champ qui porte l'attribut A06-b pour les urgents.
  - `Date_regularisation_CAB` porte la **régularisation au CAB suivant**, postérieure à la mise en production et au plus tard 5 jours ouvrés après. C'est ce champ qui porte l'attribut A06-e pour les urgents.
  - Les deux champs sont obligatoires pour un urgent normal. Une régularisation manquante ou tardive = anomalie AN-A06-05.
- **`Date_test_UAT`** : pour un changement normal, postérieure à `Date_demande` et antérieure à `Date_approbation_CAB`, car le CAB vérifie la preuve de recette avant d'approuver. Pour un changement urgent, antérieure à `Date_mep`. Sauf anomalie A07-d.
- **`Resultat_test`** : `OK` pour tous les changements, sauf AN-A07-01. La valeur `KO` n'est pas utilisée.

### 4.8 B5-08 — Registre des revues des accès

- **Volume** : 2 lignes.
  - `REV-2026-Q2-01` : revue générale du T2 2026, réalisée en juillet 2026 (date exacte choisie par le générateur dans la fenêtre du 15 au 22 juillet). `Type_revue` = `Générale`. `Perimetre` = `Accès grand livre`. `Nb_comptes_revus` ≈ nombre de comptes existant au 30/06/2026 (voir 4.3, snapshot 30/06). `Nb_ecarts` et `Date_correction` choisis par le générateur ; ils peuvent être vides ou en anomalie A04-d.
  - `REV-2026-Q2-02` : revue spécifique des privilèges du T2 2026, réalisée en juillet 2026 (date légèrement postérieure à la revue générale). `Type_revue` = `Spécifique privilèges`. `Perimetre` = `Comptes à privilèges du grand livre`. `Nb_comptes_revus` = nombre de comptes à privilèges existant au 30/06/2026 (voir 4.5).

### 4.9 B5-09 — Tickets d'approbation CAB (population complète)

- **Format** : PDF, 1 page par changement.
- **Volume** : ~40 pages (une par changement de B5-07, qu'il soit dans l'échantillon ou non).
- **Contenu par page** : entête ServiceNow (Change_ID, titre, type, dates), workflow d'approbation (nom de l'approbateur, date), pièces jointes (preuve de recette si présente), mention de la vérification de la preuve de recette par le CAB.
- **Emplacement** : le PDF B5-09 est généré dans le périmètre scellé `_vague2/` (couvert par l'empreinte SHA-256 du dossier, publiée dans le README avant ouverture). Le PDF complet n'est pas dans le dépôt. À l'étape B2, seules les pages des changements de l'échantillon A06 sont extraites, placées dans `B_Preuves/B5_Donnees/Vague_2/` et documentées comme reçues.

### 4.10 B5-10 — Compte rendu de la revue trimestrielle des accès T2 2026

- **Format** : PDF.
- **Contenu** :
  - Page de garde : titre, période (T2 2026), date de revue (celle de `REV-2026-Q2-01` dans B5-08), propriétaire applicatif (`EMP-00001`).
  - Extraction des comptes actifs au 30/06/2026 (population déterminée par le snapshot, voir 4.3) : Compte_ID, Libellé, Profil, Date_creation, Date_desactivation, Indicateur_compte_local. **Pour les comptes mutés pendant T3, le Profil indiqué est l'ancien profil** (avant mutation).
  - Marquages du propriétaire : conservé / à retirer.
  - Liste des écarts (dont le nombre exact est celui de `B5-08.Nb_ecarts`) et des corrections (dates).
  - Signature et date.
- **Cohérence** : la liste d'extraction correspond aux comptes de B5-03 qui existaient au 30/06/2026. Le contenu du PDF peut contenir ou non les comptes techniques locaux selon l'anomalie A04-b éventuelle.
- **Corrections** : le nombre de comptes marqués « à retirer » est égal à `Nb_ecarts`. Chacun est désactivé dans B5-03 à la date de correction, sans ligne dans B5-12. Ces comptes ne sont pas à privilèges et leurs titulaires ne sont ni mutés ni sortis pendant T3. En cas d'AN-A04-04, la désactivation est absente ou tardive.

### 4.11 B5-11 — Journal des mises en production

- **Volume** : ~40 lignes (aligné sur B5-07).
- **Cohérence avec B5-07** : chaque `Change_ID` de B5-11 doit exister dans B5-07 (sauf cas A06-a, où un déploiement dans B5-11 n'a pas de `Change_ID` correspondant). `Date_heure` ≈ `Date_mep` de B5-07 à quelques minutes près.
- **`Lanceur_ID`** : matricule IT Operations (parfois identique à `Responsable_MEP`). Sauf AN-A08-01 et AN-A08-03, où il porte la même personne que `Realisateur_mep` (voir section 6.9).
- **`Responsable_MEP`** : matricule `EMP-00167` ou autre IT Operations.
- **`Statut`** : `Succès` pour la majorité, `Échec` possible pour 1 cas (non traité comme anomalie, simple incident technique).

### 4.12 B5-12 — Historique des modifications de droits

- **Volume** : ~31 lignes (7 attributions initiales, 12 retraits, 12 ajouts), **sauf anomalie AN-A02-01** qui supprime 2 lignes (1 retrait + 1 ajout) → ~29 lignes.
- **Répartition** : 7 attributions initiales (créations de comptes) + 12 retraits (mutations) + 12 ajouts (mutations), sauf AN-A02-01.
- **Cohérence** : chaque ligne avec `Type_action` = `Ajout` ou `Retrait` porte un `Ticket_ID` de B5-06. Pour une mutation, les deux lignes (Retrait et Ajout) portent le même `Ticket_ID`. Les 7 attributions initiales portent le `Ticket_ID` du ticket de création correspondant.
- **Dates** : `Date_heure` cohérente avec `Date_creation_compte_ou_attribution` du ticket B5-06 correspondant.
- **`Administrateur_applicatif`** : matricule `EMP-00055` ou `EMP-00056`.

### 4.13 B5-13 — Compte rendu de la revue spécifique des privilèges T2 2026

- **Format** : PDF.
- **Contenu** : liste des comptes à privilèges au 30/06/2026, justifications, approbations, résultats de la revue (conservé / retiré), signature, date (celle de `REV-2026-Q2-02` dans B5-08).

### 4.14 DOC-05 — Liste des membres du CAB

- **Format** : XLSX.
- **Volume** : ~10 lignes (voir section 3.3).
- **Colonnes** : Matricule, Nom, Prenom, Role, Date_debut, Date_fin.

### 4.15 DOC-06 — Matrice des profils à privilèges

- **Format** : XLSX.
- **Volume** : ~4 lignes (`PROF-04`, `PROF-05`, `PROF-08`, `PROF-10`).
- **Colonnes** : Profil_ID, Libelle, Niveau_privilege, Description.

### 4.16 DOC-07 — Équipes IT Applications et IT Operations

- **Format** : XLSX.
- **Volume** : ~30 lignes.
- **Colonnes** : Nom, Prenom, Matricule, Equipe, Role.
- **Rôles** : Administrateur applicatif, Développeur (interne), Réalisateur MEP, Responsable MEP. Pas de rôle « Testeur » (la recette est validée par un utilisateur métier, pas par l'IT).
- **Cohérence** : les matricules correspondent à B5-01, hors personnes clés de la section 3.2 (sauf si elles font partie des équipes IT, auquel cas elles y figurent aussi).

## 5. Fonctionnement normal

La grande majorité des éléments respecte les règles de A1 Contexte, section 4.

Le générateur suit une contrainte globale simple : **au moins 5 des 8 contrôles présentent au moins une anomalie, et au moins 1 des 8 contrôles n'en présente aucune**. Cette contrainte garantit que l'exercice ne se termine ni par « tout est propre », ni par « tout est en anomalie ». Elle remplace toute répartition chiffrée par contrôle.

Le nombre exact d'anomalies par type est tiré par le générateur dans les fourchettes de la section 6. Les fourchettes incluent 0, ce qui signifie que pour certains types, il peut n'y avoir aucune anomalie à trouver.

## 6. Types d'anomalies

Chaque type est relié à un attribut de A4 Programme et échantillonnage. La fourchette indique le nombre de cas à injecter. La colonne Gravité indique la gravité attendue (échelle 00-1). Le générateur tire au sort dans cette fourchette, sous la contrainte globale de la section 5.

Règle générale de gravité (appliquée dans les tableaux ci-dessous, cohérente avec l'échelle de 00-1) :
- **Élevée** : compte à privilèges, accès après départ, changement mis en production sans approbation préalable, cumul de droits, violation de la séparation des rôles en MEP, changement sans ticket.
- **Moyenne** : délai dépassé, approbation manquante, écart non corrigé, recette absente ou tardive, validateur non métier, changement urgent non régularisé.
- **Faible** : trace manquante (dans le ticket, dans la revue), revue non signée.

Cette gravité est indicative. À l'étape D, l'auditeur peut la réviser après analyse des contrôles compensatoires.

### 6.1 A01 — Approbation des accès avant attribution

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A01-01 | Droit ajouté sans ticket ServiceNow : l'une des 7 créations n'a pas de ticket dans B5-06 (un ticket de moins), et son mouvement dans B5-12 a un `Ticket_ID` vide | A01-a | 0 à 1 | Moyenne |
| AN-A01-02 | Approbation du manager manquante (`Date_approbation_manager` vide) | A01-b | 0 à 2 | Moyenne |
| AN-A01-03 | Approbation du propriétaire applicatif manquante (`Date_approbation_proprietaire` vide) | A01-c | 0 à 2 | Moyenne |
| AN-A01-04 | Approbation postérieure à l'attribution (`Date_approbation_proprietaire` ou `Date_approbation_manager` > `Date_creation_compte_ou_attribution`, avec au moins une minute d'écart pour éviter DQ-07) | A01-d | 0 à 2 | Moyenne |
| AN-A01-05 | Profil attribué différent du profil demandé (`Profil_attribue` ≠ `Profil_demande`, ou `Profil_attribue` ≠ `Profil` du compte dans B5-03) | A01-e | 0 à 1 | Élevée |

### 6.2 A02 — Retrait des anciens droits après mutation

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A02-01 | Profil non changé après la mutation : le compte affiche encore l'ancien profil dans B5-03, sans mouvement dans B5-12 pour cette mutation. Le ticket de mutation existe dans B5-06 (statut `Fermé`), mais son champ `Date_creation_compte_ou_attribution` est **vide**, comme `Profil_attribue` (aucune attribution n'a eu lieu). Conséquence sur les volumes : la population effective d'A01 passe de 19 à 18 attributions, et B5-12 compte 29 lignes au lieu de 31. | A02-a, A02-b, A02-c | 0 à 1 | Élevée |
| AN-A02-02 | Retrait effectué après le délai de 5 jours ouvrés (`Date_heure` de la ligne `Retrait` > `Date_mutation` + 5 jours ouvrés) | A02-b | 0 à 2 | Moyenne |
| AN-A02-03 | Trace du retrait absente dans le ticket (ligne `Retrait` dans B5-12 avec `Ticket_ID` vide) | A02-c | 0 à 1 | Faible |

### 6.3 A03 — Désactivation des accès après départ

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A03-01 | Départ non notifié à l'IT : collaborateur avec `Statut` = `Sorti` dans B5-01 mais aucun ticket de type `Départ` dans B5-06. Le compte AD reste actif au 30/09 (`userAccountControl` = 512, `Date_desactivation` vide). Cette anomalie couvre A03-a, A03-b, A03-c (désactivation jamais faite, donc tardive) et A03-e (départ dans la liste RH, pas de ticket). | A03-a, A03-b, A03-c, A03-e | 0 à 1 | Élevée |
| AN-A03-02 | Compte AD non désactivé après un départ notifié (`userAccountControl` = 512, `Date_desactivation` vide au 30/09 pour un collaborateur `Statut` = `Sorti`, alors que le ticket de départ existe dans B5-06). À appliquer à un autre départ que celui de AN-A03-01, si les deux sont injectés. | A03-b, A03-c | 0 à 1 | Élevée |
| AN-A03-03 | Désactivation tardive (`Date_desactivation` dans B5-02 > `Date_sortie` dans B5-01 + 1 jour ouvré, compte désactivé mais en retard). | A03-c | 0 à 2 | Moyenne |
| AN-A03-04 | Connexion au grand livre après la date de sortie (`Date_derniere_connexion` dans B5-03 > `Date_sortie` de B5-01, comparaison sur la **date seule** — voir note ci-dessous). Concerne les ~5 départs avec compte du grand livre. | A03-d | 0 à 1 | Élevée |

**Note sur la comparaison de dates** : `Date_derniere_connexion` contient une heure (format AAAA-MM-JJ HH:MM), `Date_sortie` n'en contient pas (format AAAA-MM-JJ). La comparaison se fait sur la **date seule** : une connexion le jour même de `Date_sortie` (à 10 h comme à 17 h) n'est pas postérieure à la sortie (voir FP-06). Une connexion le lendemain ou plus tard est une anomalie.

### 6.4 A04 — Revue trimestrielle des accès

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A04-01 | Extraction incomplète dans B5-10 (le PDF ne contient pas tous les comptes de B5-03 existant au 30/06/2026) | A04-a | 0 à 1 | Moyenne |
| AN-A04-02 | Comptes techniques locaux absents de la revue (les ~5 comptes locaux ne figurent pas dans B5-10) | A04-a, A04-b | 0 à 1 | Moyenne |
| AN-A04-03 | Revue non signée ou non datée par le propriétaire applicatif (champ absent du PDF B5-10, ou signature manquante) | A04-c | 0 à 1 | Faible |
| AN-A04-04 | Écart non corrigé sous 30 jours (`Date_correction` vide pour un écart de B5-08, ou > `Date_revue` + 30 jours) | A04-d | 0 à 1 | Moyenne |

### 6.5 A05 — Revue spécifique des comptes à privilèges

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A05-01 | Justification absente pour un compte à privilèges (`Justification` vide dans B5-05) | A05-a | 0 à 2 | Élevée |
| AN-A05-02 | Approbation absente pour un compte à privilèges (`Approbateur` vide dans B5-05) | A05-b | 0 à 1 | Élevée |
| AN-A05-03 | Compte technique local à privilèges sans responsable nommé (`Responsable_nomme` vide dans B5-05 pour un compte local à privilèges) | A05-c | 0 à 1 | Élevée |
| AN-A05-04 | Compte à privilèges non revu dans la revue spécifique T2 (compte présent dans B5-05 au 30/06 mais absent du PDF B5-13) | A05-d | 0 à 1 | Élevée |
| AN-A05-05 | Mot de passe d'un compte technique local **présent dans B5-05** (compte à privilèges) non changé depuis plus de 180 jours (`Date_dernier_changement_mot_de_passe` < 2026-04-03). L'anomalie porte sur un compte à privilèges, la population d'A05 (les ~2 comptes locaux à privilèges), et non sur un compte local sans privilèges (hors population d'A05). | A05-e | 0 à 2 | Élevée |

### 6.6 A06 — Approbation des changements par le CAB

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A06-01 | Changement mis en production sans ticket (déploiement dans B5-11 avec `Change_ID` vide, ou avec un `Change_ID` absent de B5-07) | A06-a (exhaustivité) | 0 à 1 | Élevée |
| AN-A06-02 | Approbation CAB postérieure à la mise en production (`Date_approbation_CAB` > `Date_mep`). Pour un urgent, ce champ porte l'approbation d'urgence ; pour un normal, l'approbation standard. | A06-b | 0 à 2 | Élevée |
| AN-A06-03 | Approbateur non autorisé (`Approbateur_CAB` absent de DOC-05 en rôle « Approbateur », ou approbateur « Membre CAB » non autorisé à signer) | A06-c | 0 à 1 | Élevée |
| AN-A06-04 | Preuve de recette non vérifiée par le CAB (page B5-09 du changement sans pièce jointe de recette) | A06-d | 0 à 2 | Moyenne |
| AN-A06-05 | Changement urgent non régularisé dans le délai (`Date_regularisation_CAB` vide, ou > `Date_mep` + 5 jours ouvrés) | A06-e | 0 à 1 | Moyenne |

### 6.7 A07 — Tests de recette (UAT)

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A07-01 | Preuve de recette absente (`Resultat_test` = `Non testé`, ou `Date_test_UAT` vide) | A07-a | 0 à 2 | Moyenne |
| AN-A07-02 | Recette réalisée en production (`Environnement_test` = `PROD`) | A07-b | 0 à 1 | Élevée |
| AN-A07-03 | Validation par un utilisateur non métier (`Testeur` dans B5-07 est un membre IT Applications ou IT Operations, pas un utilisateur métier de la comptabilité) | A07-c | 0 à 1 | Moyenne |
| AN-A07-04 | Recette postérieure à la mise en production (`Date_test_UAT` > `Date_mep`) | A07-d | 0 à 2 | Moyenne |

### 6.8 A08 — Séparation des rôles en mise en production

| Code | Anomalie | Attribut A4 | Fourchette | Gravité |
|---|---|---|---|---|
| AN-A08-01 | Développeur identique au réalisateur de la mise en production (`Developpeur` = `Realisateur_mep`, ou `Developpeur` = `Lanceur_ID` dans B5-11) | A08-a | 0 à 2 | Élevée |
| AN-A08-02 | Testeur identique au développeur (`Testeur` = `Developpeur`). Implique AN-A07-03 (voir interactions). | A08-b | 0 à 1 | Élevée |
| AN-A08-03 | Approbateur identique au réalisateur de la mise en production (`Approbateur_CAB` = `Realisateur_mep`). Implique que le réalisateur n'est pas un membre d'IT Operations (voir interactions). Le champ `Lanceur_ID` de B5-11 porte la même personne que `Realisateur_mep` pour ce changement, pour ne pas contredire le ticket. | A08-c | 0 à 1 | Élevée |
| AN-A08-04 | Vérification de la séparation des rôles non tracée sur le ticket de mise en production (ticket de MEP détaillé, dans `_vague2/`, sans mention de la vérification par le responsable des mises en production ou le réalisateur) | A08-d | 0 à 1 | Faible |

### 6.9 Interactions obligatoires entre anomalies

Certaines anomalies entraînent mécaniquement une autre anomalie, ou une violation d'une règle de génération. Ces interactions sont **déclarées** pour que la vérification automatique (12.2) ne lève pas d'écart non intentionnel.

| Code source | Code impliqué ou règle | Description |
|---|---|---|
| AN-A08-02 | AN-A07-03 | Testeur = développeur : le développeur est de l'IT ou de l'éditeur (jamais un utilisateur métier), donc le testeur n'est pas un utilisateur métier. L'attribut A07-c est aussi violé. Le corrigé doit lister les deux anomalies (A08-b et A07-c) pour le même changement. |
| AN-A08-03 | (règle de génération 4.7) | Approbateur = réalisateur : l'approbateur est EMP-00002 (DSI) ou EMP-00003 (Responsable des changements), qui ne sont pas dans IT Operations. La règle de génération « Réalisateur_mep ∈ IT Operations » n'est pas respectée pour ce changement. C'est intentionnel. L'auto-vérification ignore cette contrainte pour ce cas. |
| AN-A03-01 | AN-A03-02, AN-A03-03 (même départ) | Départ non notifié : le compte AD reste actif au 30/09. Cela viole A03-b (non désactivé) et A03-c (désactivation tardive, car jamais effectuée). Une seule anomalie AN-A03-01 couvre A03-a, A03-b, A03-c et A03-e pour ce départ. Les anomalies AN-A03-02 et AN-A03-03, si elles sont aussi injectées, portent sur **d'autres** départs. |
| AN-A02-01 | (impact volume) | Profil non changé : le ticket de mutation existe dans B5-06 mais son `Date_creation_compte_ou_attribution` est vide. Aucun mouvement dans B5-12 pour cette mutation. La population effective d'A01 passe de 19 à 18, B5-12 compte 29 lignes au lieu de 31. Le corrigé documente cet impact. |
| AN-A08-01 | (règle de génération 4.7) | Développeur = réalisateur : un développeur interne d'IT Applications réalise la mise en production. La règle « Réalisateur_mep ∈ IT Operations » n'est pas respectée pour ce changement. C'est intentionnel. `Lanceur_ID` porte la même personne. L'auto-vérification ignore cette contrainte pour ce cas. |
| AN-A07-01 | AN-A06-04 | Recette absente : aucune preuve dans `_vague2/` ni en pièce jointe de B5-09. A06-d n'est pas respecté non plus. Le corrigé liste les deux anomalies pour le même changement. |
| AN-A07-04 (changement normal) | AN-A06-04 | Recette postérieure à la mise en production : le CAB a approuvé sans preuve de recette. Le corrigé liste les deux anomalies pour le même changement. |
| AN-A05-03 | (cohérence B5-03) | Le champ `Responsable` de B5-03 est vide pour ce compte, comme `Responsable_nomme` dans B5-05. |

Règle générale : si une anomalie rend d'autres attributs du même contrôle non respectés ou non testables pour le même élément, une seule anomalie est comptée, avec tous les attributs touchés. Si elle touche un autre contrôle, le corrigé liste aussi l'anomalie impliquée, qui s'ajoute à la fourchette de la section 6. L'auto-vérification applique cette règle.

### 6.10 Anomalies qui interagissent (facultatif)

Le générateur est invité à créer 2 ou 3 cas où une anomalie en masque une autre ou la rend plus difficile à analyser. Exemples :

- Un compte resté actif après un départ (AN-A03-02) mais dont la `Date_derniere_connexion` reste antérieure au départ : exception sur A03-b, mais le risque d'accès résiduel ne s'est pas matérialisé. Raisonnement sur le contrôle compensatoire.
- Un compte à privilèges sans justification (AN-A05-01) qui aurait dû être repéré par la revue spécifique (AN-A05-04) : deux anomalies liées, le constat peut viser la cause commune.
- Un changement mis en production sans ticket (AN-A06-01) qui ne peut pas être testé sur A07 ni sur A08 (hors population des attributs). À documenter comme limite dans le constat A06.

Le générateur documente ces interactions dans le corrigé (colonne `Interaction`).

## 7. Faux positifs

Cas qui ressemblent à des anomalies mais qui respectent les règles. Ils doivent apparaître dans les données et être identifiés comme faux positifs dans le corrigé.

Le générateur tire au sort le nombre de cas par type dans une fourchette (0 à 2 pour la plupart).

| Code | Description | Contrôle concerné | Fourchette | Explication |
|---|---|---|---|---|
| FP-01 | Départ un vendredi, désactivation le lundi suivant | A03 | 0 à 1 | Le délai de 1 jour ouvré est respecté (le week-end ne compte pas) |
| FP-04 | Différence de casse entre `sAMAccountName` (AD) et le même identifiant dans le grand livre (`J.Dupont` vs `j.dupont`) | A03, A01 | 0 à 2 | Les systèmes normalisent la casse différemment, comportement normal |
| FP-05 | Changement urgent approuvé par téléphone par le DSI, e-mail de confirmation joint au ticket le jour même, régularisé au CAB suivant sous 5 jours ouvrés | A06 | 0 à 1 | Procédure d'urgence respectée : la trace est dans le ticket, l'approbation est avant MEP, la régularisation est dans le délai |
| FP-06 | Connexion au grand livre le jour de la date de sortie (`Date_derniere_connexion` a pour date `Date_sortie`) | A03 | 0 à 2 | La date de sortie est le dernier jour travaillé ; une connexion ce jour-là est normale (voir A1 Contexte, section 4). La comparaison pour A03-d se fait sur la date seule. |
| FP-08 | Recette réalisée en `PREPROD` (pas en `RECETTE`) | A07 | 0 à 1 | Les deux sont des environnements hors production, conformes |

**Cas retirés par rapport à la v1.2** :
- FP-03 (compte technique local sans matricule mais avec responsable nommé) : c'est l'état normal de tous les comptes locaux à privilèges, ce n'est pas un piège à compter. Retiré.
- FP-07 (compte utilisateur dont le mot de passe n'a pas changé depuis 200 jours) : les comptes reliés à AD s'authentifient par SSO, le mot de passe est géré dans AD, le champ `Date_dernier_changement_mot_de_passe` est vide pour eux. Ce faux positif n'existe plus.

## 8. Défauts de qualité des données

Cas qui ne sont pas des anomalies de contrôle, mais qui gênent l'analyse et doivent être identifiés comme défauts de qualité dans le corrigé.

Le générateur tire au sort le nombre de cas par type dans une fourchette.

| Code | Description | Fichier concerné | Fourchette | Traitement attendu |
|---|---|---|---|---|
| DQ-01 | Lignes RH avec `Date_sortie` = `N/A` (valeur visible, pas une chaîne vide ni un vide réel) | B5-01 | 1 à 3 | Normaliser en vide |
| DQ-02 | Dates de création de compte au format `JJ/MM/AAAA` (au lieu de `AAAA-MM-JJ`) | B5-02, B5-03 | 1 à 3 | Convertir |
| DQ-03 | Doublon exact dans B5-06 (même `Ticket_ID` sur 2 lignes) | B5-06 | 0 à 1 | Dédupliquer |
| DQ-04 | Lignes de B5-06 avec `Profil_demande` ou `Profil_attribue` en minuscules (`prof-01` au lieu de `PROF-01`) | B5-06 | 1 à 3 | Normaliser la casse pour le rapprochement |
| DQ-05 | Espaces en trop en début ou fin de champ `Libelle` dans B5-03 | B5-03 | 1 à 3 | Trim |
| DQ-06 | Champ `Responsable` vide pour un compte technique local dans B5-03 (compte non à privilèges, donc hors A05) | B5-03 | 0 à 1 | À qualifier (défaut de qualité ou anomalie de gouvernance, non testé dans A05) |
| DQ-07 | Lignes de B5-06 où `Date_approbation_proprietaire` et `Date_creation_compte_ou_attribution` sont dans la même minute (ordre non déterminable à la seconde près). L'ordre manager < propriétaire < attribution étant respecté par construction, si manager et attribution partagent la même minute, le propriétaire est aussi dans la même minute ; DQ-07 porte sur la paire propriétaire/attribution, la plus significative. | B5-06 | 1 à 2 | Classé en DQ, pas en anomalie A01-d. Le corrigé tranche : DQ, car la précision à la minute ne permet pas de conclure |
| DQ-08 | Ligne de `Date_test_UAT` au format `AAAA/MM/JJ` | B5-07 | 0 à 1 | Convertir |

## 9. Documents à produire

Outre les fichiers B5, le générateur produit :

### 9.1 PDF

- `B5-10_CR_revue_des_acces.pdf` : compte rendu de la revue trimestrielle des accès T2 2026 (extraction au 30/06/2026 avec ancien profil pour les mutés T3, marquages, écarts, corrections, signature). Placé dans `B5_Donnees/`.
- `B5-13_CR_revue_specifique_privileges.pdf` : compte rendu de la revue spécifique des privilèges T2 2026 (comptes à privilèges au 30/06/2026, justifications, approbations, résultats, signature). Placé dans `B5_Donnees/`.

Le PDF B5-09 n'est pas dans `B5_Donnees/`. Il est généré dans le périmètre scellé `_vague2/` (voir section 9.3 et 4.9).

### 9.2 Excel

- `DOC-05_Membres_CAB.xlsx` : liste nominative (10 lignes, voir section 3.3). Placé dans `B5_Donnees/` (ou dossier équivalent).
- `DOC-06_Matrice_profils_privileges.xlsx` : matrice des profils à privilèges (4 lignes). Placé dans `B5_Donnees/`.
- `DOC-07_Equipes_IT.xlsx` : liste des équipes IT Applications et IT Operations (~30 lignes). Placé dans `B5_Donnees/`.

### 9.3 Preuves de la vague 2 pour tous les éléments

Le générateur produit les preuves détaillées pour **tous** les éléments de toutes les populations concernées, pas seulement ceux de l'échantillon. Ces preuves sont stockées dans un dossier séparé (`_vague2/`).

**Ouverture du dossier** : le dossier `_vague2/` est ouvert à l'étape de réception (B2), après le tirage des échantillons. Seules les preuves des éléments sélectionnés sont copiées dans `B_Preuves/B5_Donnees/Vague_2/` et enregistrées dans B2. Le reste du dossier n'est pas dans le dépôt.

**Scellement** : pour pouvoir prouver que le dossier n'a pas été modifié avant son ouverture, une empreinte SHA-256 du dossier (ou de l'archive qui le contient) est calculée avant son ouverture et publiée dans le README, en même temps que le hash du corrigé et celui du programme de génération.

Liste des preuves à générer dans `_vague2/` :

- **B5-09_Tickets_approbation_CAB.pdf** : ~40 pages (une par changement de B5-07, qu'il soit dans l'échantillon ou non). Un ticket par changement, avec entête ServiceNow, workflow d'approbation, pièce jointe de recette, mention de la vérification de la preuve de recette par le CAB. Couvre A06-d pour toute la population. À B2, seules les pages des changements de l'échantillon A06 sont extraites.
- **Tickets d'accès détaillés** (B5-06 détail) : un PDF ou une capture par ticket ServiceNow (~26 tickets). Contient workflow d'approbation complet, dates et pièces jointes.
- **E-mails RH des départs** (B5-01 détail) : un e-mail par **départ notifié** (~7 si aucune anomalie AN-A03-01, sinon ~6). Contient expéditeur RH, destinataire support IT, date et heure d'envoi, collaborateur concerné, date de sortie. Un départ non notifié (AN-A03-01) n'a pas d'e-mail correspondant.
- **Extraits AD des départs** (B5-02 détail) : un extrait par **départ** (~7, un par collaborateur sorti, qu'il soit notifié ou non). Contient `sAMAccountName`, `userAccountControl`, `Date_desactivation`. En cas d'AN-A03-01 ou AN-A03-02, l'extrait montre un compte encore actif (`userAccountControl` = 512, `Date_desactivation` vide).
- **Logs de connexion au grand livre des départs** (B5-03 détail) : un extrait par compte GL concerné (~5 départs avec compte GL). Contient `Date_derniere_connexion` et éventuelles connexions post-départ.
- **Tickets de changement détaillés** (B5-07 détail) : un PDF ou une capture par changement (~40 changements). Contient description, type, dates, rôles (développeur, testeur, réalisateur, approbateur).
- **Preuves de recette UAT** (B5-07 détail) : un document par changement (~40 changements). Contient document de test, résultat, validateur, environnement de test.
- **Tickets de mise en production détaillés** (B5-07 détail) : un PDF ou une capture par changement (~40 changements). Contient rôles et trace de vérification SoD (attribut A08-d).
- **Justifications et approbations des comptes à privilèges** (B5-05 détail) : un document par compte à privilèges (~6 comptes). Contient justification écrite, approbation, preuve de revue spécifique du T2.
- **Preuves de rotation des mots de passe** (B5-03 détail) : un document par compte `Technique local` (~5 comptes). Contient date du dernier changement de mot de passe. Les comptes reliés à AD ne sont pas concernés (SSO).

Le dossier `_vague2/` est généré en même temps que les CSV. Son empreinte SHA-256 est publiée dans le README avant son ouverture à B2.

### 9.4 DOC-01 à DOC-04 (PDF)

- **Format** : PDF.
- **Volume** : 4 documents.
- **Contenu** : chaque document reprend fidèlement les règles de A1 Contexte, section 4, rédigées comme une vraie procédure interne (objet, champ d'application, rôles, règles, version). Aucune règle ne doit être contredite, aucune règle ne doit être omise. Ces documents sont le référentiel écrit des critères de test.
  - `DOC-01` : Politique de sécurité de l'information.
  - `DOC-02` : Procédure de gestion des accès (création, mutation, départ, revue périodique, accès à privilèges).
  - `DOC-03` : Procédure de gestion des changements (CAB, tests, mise en production, changements urgents).
  - `DOC-04` : Procédure de séparation des tâches (dev / test / mise en production / approbation).
- **Version et date d'approbation** : antérieure au 1er juillet 2026 (par exemple : version 3.2, approuvée le 15 mars 2026). Le générateur choisit une date cohérente, identique ou légèrement différente pour chaque document.
- **Emplacement** : `B5_Donnees/`.

## 10. Format du corrigé

Le corrigé `Z_Corrige_scelle/Corrige.xlsx` est produit par le programme de génération lui-même, à partir des anomalies qu'il injecte. Il n'est pas écrit à la main. Il contient trois onglets.

### 10.1 Feuille `Synthèse`

| Colonne | Description |
|---|---|
| Réf. contrôle | A01 à A08 |
| Population totale | Volume de la population (nombre d'éléments) |
| Nb anomalies attendues | Nombre total d'anomalies injectées sur la population (pas l'échantillon) |
| Nb faux positifs attendus | Nombre de faux positifs sur la population |
| Nb défauts de qualité attendus | Nombre de défauts de qualité sur la population |
| Conclusion attendue (population) | Efficace (aucune anomalie), ou Déficience avec gravité Faible / Moyenne / Élevée selon l'anomalie la plus grave |

La colonne « Taille échantillon » ne figure pas : le générateur ne connaît pas l'échantillon. À l'étape E3, l'auditeur compare son échantillon aux anomalies de la population en filtrant sur les éléments qu'il a sélectionnés.

### 10.2 Feuille `Anomalies`

| Colonne | Description |
|---|---|
| Anomaly_ID | `AN-A01-01`, `FP-01`, `DQ-01` |
| Type | Anomalie / FP / DQ |
| Réf. contrôle | A01 à A08 |
| Attribut(s) | A01-a (une valeur si l'anomalie couvre un seul attribut, plusieurs séparées par virgule si elle en couvre plusieurs, par exemple `A03-a, A03-b, A03-c, A03-e` pour AN-A03-01) |
| Description | Une phrase décrivant le cas |
| Élément concerné | `Compte_ID`, `Ticket_ID`, `Change_ID`, etc. |
| Interaction | Référence à une autre anomalie si liée (voir section 6.9) |
| Gravité attendue | Élevée / Moyenne / Faible (ou N/A pour FP et DQ) |

La colonne `Attribut(s)` accepte plusieurs valeurs pour les anomalies multi-attributs (AN-A03-01, AN-A08-02 qui implique AN-A07-03). La gravité de l'anomalie est la gravité maximale de ses attributs.

### 10.3 Feuille `Contrôles`

| Colonne | Description |
|---|---|
| Réf. contrôle | A01 à A08 |
| Atteint | Oui / Non (le contrôle présente au moins une anomalie sur la population) |
| Gravité globale | Élevée / Moyenne / Faible / Aucune |

Le corrigé est scellé avant les tests. Son empreinte SHA-256, celle du programme de génération et celle du dossier `_vague2/` sont publiées dans le README. Le programme de génération est conservé dans un fichier séparé, hors dépôt, avec son propre hash publié.

## 11. Règles à respecter

Le générateur doit respecter les règles suivantes :

- **Aucune colonne cachée, aucun commentaire, aucun nom de fichier** ne doit révéler la présence d'une anomalie. Pas de champ `Anomalie` dans les CSV, pas de suffixe `_ANOMALIE` dans les fichiers.
- **Aucune logique visible dans les identifiants**. Pas de plage réservée aux anomalies, pas de séquence chronologique stricte. Les identifiants sont tirés au hasard dans la plage.
- **Les anomalies ne doivent pas être regroupées**. Elles doivent être réparties dans la population selon un tirage aléatoire.
- **Les dates doivent être cohérentes**. Pas de date de désactivation antérieure à la date de création, pas de recette avant la demande de changement, pas de départ avant l'entrée.
- **Les clés doivent être respectées**. Un `Compte_ID` de B5-05 existe dans B5-03. Un `employeeID` de B5-02 existe dans B5-01, sauf pour les comptes de service (vide) et les comptes historiques désactivés avant T3. Un `Change_ID` de B5-09 existe dans B5-07.
- **Les faux positifs et défauts de qualité** doivent être générés en cohérence avec les cas décrits en sections 7 et 8. Pas de faux positifs « en trop ».
- **Les interactions obligatoires** de la section 6.9 doivent être respectées (une anomalie source entraîne ses anomalies impliquées et les violations de règle de génération déclarées).
- **Le silence**. Le générateur ne commente pas ce qu'il génère. Aucun fichier annexe ne liste les anomalies. Tout est dans le corrigé, scellé.

## 12. Programme de génération

Le générateur est un programme Python. Il est livré sous la forme d'un fichier `generate.py` avec la graine en variable globale, et d'un `requirements.txt` qui fixe les versions des bibliothèques.

### 12.1 Scellement

- Le programme `generate.py` est conservé hors dépôt.
- Son empreinte SHA-256 est publiée dans le README, en même temps que celle du corrigé et celle du dossier `_vague2/`.
- Le programme n'est ouvert qu'à la fin, en même temps que le corrigé, pour comparaison dans E3.

### 12.2 Reproductibilité

- La graine est fixée en tête de `generate.py`.
- Les versions des bibliothèques sont fixées dans `requirements.txt` (par exemple `faker==25.0.0`, `pandas==2.2.2`, `openpyxl==3.1.2`, `reportlab==4.2.0`). La reproductibilité n'est garantie qu'avec ces versions exactes, pas avec des versions « à jour ».
- Le programme produit les CSV, les PDF, les DOC, le dossier `_vague2/` et le corrigé.
- Une vérification automatique est intégrée : le programme recalcule les écarts à partir des données générées (par exemple, détecte les approbations manquantes, les délais dépassés, les cumuls de rôles) et vérifie que la liste des écarts reconstituée correspond à celle du corrigé. Toute divergence fait échouer la génération (exception levée).
- Les interactions obligatoires de la section 6.9 sont prises en compte dans la vérification : par exemple, si AN-A08-02 est injectée, la vérification attend aussi AN-A07-03 pour le même changement. Si AN-A08-03 ou AN-A08-01 est injectée, la vérification n'échoue pas sur la règle « réalisateur ∈ IT Operations » (elle est déclarée intentionnelle). Si AN-A03-01 est injectée, la vérification attend les quatre attributs A03-a, A03-b, A03-c, A03-e pour ce départ. Si AN-A07-01 est injectée, la vérification attend aussi AN-A06-04. Si AN-A07-04 est injectée sur un changement normal, la vérification attend aussi AN-A06-04. Si AN-A05-03 est injectée, la vérification attend que le champ `Responsable` de B5-03 soit vide pour le même compte. La règle générale de la section 6.9 s'applique : une anomalie qui rend d'autres attributs du même contrôle non respectés ou non testables est comptée une seule fois avec tous les attributs touchés ; si elle touche un autre contrôle, les deux anomalies sont listées dans le corrigé.
- Cette vérification automatique évite les anomalies involontaires (par exemple, une date de mot de passe au 1er avril qui violerait la règle des 180 jours sans avoir été déclarée).

### 12.3 Vérification après génération

L'auditeur, après génération, vérifie uniquement la structure :

- Nombre de lignes par fichier.
- Clés primaires uniques.
- Formats de date.
- Cohérence des clés étrangères (une clé de B5-05 existe dans B5-03, etc.).
- Encodage et séparateur.

L'auditeur **ne cherche pas** les anomalies dans les données à ce stade. Cette vérification est documentée dans B2 (contrôle de réception) et ne porte que sur la forme.

## 13. Hypothèses à confirmer avant génération

- Option A retenue : un compte, un profil. Une mutation = 1 retrait + 1 ajout.
- Population A01 = ~19 attributions de droits (7 créations + 12 changements de profil), **sauf anomalie AN-A02-01** (→ 18).
- Population A02 = 12 mutations (toutes concernent des utilisateurs du grand livre).
- Population A03 = 7 départs (~5 avec compte du grand livre, ~2 sans).
- Population A04 = 1 revue générale (T2 2026, réalisée en juillet).
- Population A05 = ~6 comptes à privilèges + 1 revue spécifique (T2 2026, réalisée en juillet).
- Population A06 = ~40 changements, dont ~5 urgents.
- Population A07 = ~40 changements.
- Population A08 = ~40 mises en production.
- Contrainte globale : au moins 5 des 8 contrôles présentent au moins une anomalie, au moins 1 des 8 n'en présente aucune.

Le lecteur qui ouvre ce document à la fin verra les fourchettes. Le corrigé donnera les valeurs exactes.

## 14. Renvois

- Critères de test (règles internes) : A1 Contexte.
- RCM : A3 RCM.
- Programme et échantillonnage : A4.
- Dictionnaire des données : B3.
- Demande de preuves : B1.
