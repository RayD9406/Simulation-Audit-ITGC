# Audit ITGC — Banque Léman & Cie SA (fictive)

Simulation d'un audit ITGC complet sur l'application du grand livre d'une banque privée suisse fictive. Travail réalisé seul, avec l'IA en appui (voir la section Utilisation de l'IA), de la planification jusqu'au rapport final et au suivi des actions correctives.

Ce dépôt est en cours de construction. Les documents sont ajoutés au fur et à mesure, un commit par document.

Pour commencer : `00_Admin/00-1_Methodologie_et_hypotheses.md`.

## Contexte

Je viens du pricing et je me reconvertis vers l'audit IT. J'ai les certifications COBIT 2019 Foundation et ISO/IEC 27001 Foundation, et j'ai réussi l'examen CISA, mais je n'ai pas encore d'expérience professionnelle en audit IT. Ce projet me sert à montrer que je sais appliquer la méthode d'audit de bout en bout, comme sur une vraie mission.

La banque auditée est fictive. Les données sont générées par un programme Python écrit avec l'aide de l'IA, et le corrigé est scellé avant les tests. Tout est documenté dans le dépôt.

## Périmètre

- Application du grand livre, celle qui produit les états financiers.
- Période : T3 2026 (juillet à septembre).
- Deux domaines ITGC : gestion des accès et gestion des changements.
- Huit contrôles : création, mutation, départ, revue périodique, accès à privilèges, approbation des changements, tests des changements, séparation des tâches en mise en production.
- Référentiels : FINMA (circulaire 2023/1), COBIT 2019, ISO/IEC 27001:2022. DORA est cité comme point de comparaison.

Le détail des critères de test est dans A1. La RCM est dans A3. Le programme et l'échantillonnage sont dans A4.

## Structure du dépôt

- `00_Admin` : méthodologie, déclaration IA, journal IA.
- `A_Planification` : contexte, plan de mission, RCM, programme.
- `B_Preuves` : demandes, registre, dictionnaire, spécification, données.
- `C_Tests` : walkthroughs, IPE, tests par contrôle.
- `D_Constats` : exceptions, constats, plan d'actions, suivi.
- `E_Rapport` : rapport, synthèse, validation.
- `Z_Corrige_scelle` : vide jusqu'à l'étape E3, où le corrigé y est ajouté pour la traçabilité finale du dossier.

Le dossier `_vague2/` (preuves de vague 2 pour toute la population) est conservé hors dépôt. Son empreinte SHA-256 est publiée ci-dessous juste après la génération, avant son ouverture à l'étape B2.

Dans un cabinet, ce dossier serait tenu dans un logiciel d'audit. La structure en reprend la logique.

## Scellement des artefacts

Trois éléments sont scellés dès la génération. Chacun a son empreinte SHA-256 publiée juste après la génération, avant toute ouverture.

| Élément | Empreinte SHA-256 | Ouverture |
|---|---|---|
| `Corrige.xlsx` | `8799a11d6a1d63639950b000d95f4dd5dd79293df2aed6fa013471e6a590c8e6` | à l'étape E3 |
| `generate.py` | `5fc10157e8e0c9104665c02b45b4028dca4169f7aebcf58322acc9cf04311a77` | à l'étape E3 |
| `_vague2/` (archive `_vague2.zip`) | `9a1ac4e4828e7e600637236e6e3956ab73c2a5b74436b0605da6cea7da59156d` | à l'étape B2, après le tirage des échantillons |

Les trois empreintes sont publiées en même temps, juste après la génération et avant que quoi que ce soit soit ouvert, y compris les données de `B5_Donnees/`. Cette publication permet de vérifier que ces trois éléments n'ont pas été modifiés depuis.

Le dossier `_vague2/` est ouvert à l'étape B2, après le tirage des échantillons : seules les preuves des éléments sélectionnés sont utilisées et documentées dans B2. Le corrigé et le programme `generate.py` restent fermés jusqu'à l'étape E3, où le corrigé est comparé aux résultats de l'auditeur.

Commande de vérification :

- Windows : `certutil -hashfile <fichier> SHA256`
- macOS et Linux : `shasum -a 256 <fichier>`

## Utilisation de l'IA

Les données sont générées par un programme Python (`generate.py`), écrit avec l'aide de l'IA à partir de la spécification B4. La génération se fait dans une conversation séparée, qui n'est plus utilisée ensuite. L'IA sert aussi au cadrage du projet, à des conseils de méthode, à la relecture des documents et à la conversion de fichiers en PDF. Les tests, les conclusions et la qualification des constats sont réalisés par moi ; l'IA intervient seulement en relecture.

Le détail est dans `00_Admin/00-2_Declaration_IA.md` (à venir). Le journal des usages est dans `00_Admin/00-3_Journal_IA.xlsx` (complété en fin de projet).

## Limites

- Données fictives.
- Pas d'entretiens réels.
- Période de trois mois, alors qu'un audit réel couvre l'année complète.
- Un seul auditeur, pas de revue par les pairs.

## État d'avancement

- [x] 00_Admin — méthodologie
- [x] README provisoire
- [x] A_Planification — A1 Contexte, A2 Plan de mission, A3 RCM, A4 Programme et échantillonnage
- [x] B_Preuves — B1 Demandes de preuves, B3 Dictionnaire des données, B4 Spécification de génération
- [x] B_Preuves — B5 Génération des données
- [x] Scellement — empreintes publiées juste après la génération
- [ ] B_Preuves — B2 Registre des preuves
- [ ] C_Tests
- [ ] D_Constats
- [ ] E_Rapport
- [ ] Z_Corrige_scelle — vide jusqu'à l'étape E3

## Contexte Luxembourg

Dans une banque luxembourgeoise, les mêmes contrôles seraient évalués au regard des exigences de la CSSF et de DORA.

## Contact

Rayan Dahel — https://www.linkedin.com/in/rayandahel/
