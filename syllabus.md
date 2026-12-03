# Syllabus — Les vulnérabilités et techniques d'attaques

> **Parcours :** Sécurité EISI · **Position :** journées 2 et 3 · **Durée :** 2 jours
> **Version du cours documentée :** v1.0.8 · **Langue :** français
> **RNCP** : Répertoire national des certifications professionnelles · **EISI** : Expert en informatique et systèmes d'information

## 1. Fiche d'identité

| Rubrique | Valeur |
| --- | --- |
| Intitulé | Les vulnérabilités et techniques d'attaques |
| Certification visée | RNCP40573 — Expert en informatique et systèmes d'information |
| Niveau | 7 |
| Certificateur | 3W ACADEMY |
| Bloc de compétences | RNCP40573BC03 — Concevoir et développer une application informatique |
| Compétence | C25 — Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses |
| Position dans le parcours | 2e cours du socle sécurité, journées 2 et 3, après *Fondamentaux de la cybersécurité* (J1) et avant *Authentification* (J4) |
| Durée | 2 jours de contenu |
| Modalité | Autoformation, à distance ou en présentiel, à son rythme |
| Public | Adultes préparant le titre EISI, parcours Data-IA |
| Prérequis | Acquis de J1 : confidentialité, intégrité et disponibilité ; surface d'attaque ; menace et vulnérabilité ; ordre de grandeur du risque. Aucun prérequis offensif. |
| Langue | Français |
| Dépôt du cours | [DiginamicAcademy/cours-securite-vulnerabilites-attaques](https://github.com/DiginamicAcademy/cours-securite-vulnerabilites-attaques) |

Le détail du rattachement à la certification et la couverture chapitre par chapitre figurent dans [`RNCP.yaml`](RNCP.yaml).

## 2. Finalité

La fromagerie **DIGICHEESE**, entreprise d'étude du parcours, a mis sa boutique en
ligne. Son développeur a écrit une recherche produits en une ligne de Python :
cela fonctionne, c'est rapide, et c'est précisément le problème. Les failles les
plus graves tiennent souvent dans les lignes les plus simples à écrire.

Ce cours couvre les journées 2 et 3 du parcours de sécurité applicative :

- **J2 — Vulnérabilités applicatives** : apprendre à *voir* une faille. Cause
  racine, exposition, exploitation, impact, puis les grandes familles du Top 10
  de l'**OWASP** (Open Web Application Security Project).
- **J3 — Techniques d'attaque** : suivre un attaquant de bout en bout. Profils,
  chaîne de compromission, course entre correctif et exploitation, puis les
  mesures qui coupent la chaîne.

L'enjeu n'est pas de devenir un attaquant, mais de savoir, devant un extrait de
code ou une configuration, dire **où est la faille, pourquoi elle existe et ce
qu'elle coûterait**, afin de décider quoi corriger en premier.

## 3. Objectifs pédagogiques

À l'issue de ce cours, la personne formée est capable de :

- **Retracer** les quatre étapes de la vie d'une faille : cause racine,
  exposition, exploitation, impact.
- **Distinguer** une cause racine d'un symptôme, et dire si un correctif ferme
  vraiment la faille.
- **Identifier** les dix familles du Top 10 de l'OWASP dans un scénario concret.
- **Relier** la gravité d'une faille à son exposition et à son contexte métier.
- **Décrire** les étapes d'une attaque : reconnaissance, accès initial,
  escalade, mouvement, exfiltration.
- **Relier** chaque mode opératoire à la mesure de prévention ou de détection
  qui le coupe.
- **Lire** un avis de faille connue, identifiée par une **CVE** (Common
  Vulnerabilities and Exposures), et en tirer un avis d'exposition pour un
  système d'information.
- **Repérer** les signes d'une vulnérabilité dans un extrait de code ou de
  configuration.
- **Justifier** les priorités de défense d'une application selon les attaques
  les plus probables.

### 3.1 Objectifs de la journée 2

À l'issue de la journée 2, la personne formée est capable de :

- **Identifier** les vulnérabilités du Top 10 de l'OWASP (version 2021).
- **Expliquer** les causes racines : validation, confiance, configuration,
  dépendances.
- **Distinguer** vulnérabilité, faille exploitable et risque métier.
- **Associer** chaque famille de vulnérabilité à la couche du système
  d'information concernée.
- **Reconnaître** les signes d'une vulnérabilité dans un extrait de code ou de
  configuration.
- **Évaluer** la gravité d'une vulnérabilité selon son contexte d'exploitation.

### 3.2 Objectifs de la journée 3

À l'issue de la journée 3, la personne formée est capable de :

- **Décrire** les étapes d'une attaque : reconnaissance, accès initial,
  escalade, mouvement, exfiltration.
- **Distinguer** les approches *black box*, *grey box* et *white box*.
- **Expliquer** le modèle **ATT&CK** (Adversarial Tactics, Techniques and Common
  Knowledge) et la kill chain.
- **Relier** un mode opératoire d'attaque aux mesures de prévention et de
  détection.
- **Analyser** un scénario d'attaque multi-étapes pour identifier les points de
  rupture.
- **Justifier** les priorités de défense d'une application selon les attaques
  les plus probables.

## 4. Programme

Le programme représente **7 h 15 de lecture cumulée**, hors exercices, ateliers
et TP (travaux pratiques) intégrateur. Les chapitres se lisent dans l'ordre ;
chaque chapitre qui le prévoit propose un exercice intégré, corrigé sous
l'énoncé.

### 4.1 Journée 2 — Vulnérabilités applicatives (chapitres 01 à 06)

| # | Chapitre | Contenu | Lecture | Exercice intégré |
| --- | --- | --- | --- | --- |
| 01 | Anatomie d'une vulnérabilité — Vie d'une faille | Cause racine, exposition, exploitation, impact ; cause racine ou symptôme ; gravité et exposition | 30 min | Exercice 1 — Classer des scénarios dans le Top 10 de l'OWASP (25 min, découverte) |
| 02 | Les injections — quand les données deviennent des instructions | Données et instructions ; injections SQL (Structured Query Language), NoSQL (bases non relationnelles) et de commandes ; causes racines et barrières | 40 min | Exercice 1 — Repérer une injection SQL dans un extrait Python/SQL (40 min, application) |
| 03 | Les failles web — quand le navigateur se retourne contre vous | XSS (Cross-Site Scripting) réfléchi, stocké et DOM (Document Object Model) ; CSRF (Cross-Site Request Forgery) ; Broken Access Control ; rangement dans la carte OWASP | 40 min | — |
| 04 | Configuration, dépendances et failles connues | Mauvaise configuration, défaillances cryptographiques, composants vulnérables ; CVE, CVSS (Common Vulnerability Scoring System), advisory, SCA (Software Composition Analysis) | 35 min | Exercice 1 — Lire un advisory et rédiger un avis d'exposition (35 min, application) ; Exercice 2 — Lister les vulnérabilités et leur gravité sur un extrait de code (55 min, intégration) |
| 05 | Autres familles de failles — le même raisonnement, d'autres portes | SSRF (Server-Side Request Forgery), XXE (XML External Entity), désérialisation non fiable, prototype pollution ; confiance et validation | 25 min | Exercice bonus — Modéliser les vulnérabilités d'un pipeline de données (libre, défi facultatif) |
| 06 | Lire du code vulnérable — la méthode des trois passes | Entrées, sorties et appels système ; marqueurs à chercher ; checklist de dix points ; apports et limites des outils SAST (Static Application Security Testing) | 30 min | — |

### 4.2 Journée 3 — Techniques d'attaque (chapitres 07 à 13)

| # | Chapitre | Contenu | Lecture | Exercice intégré |
| --- | --- | --- | --- | --- |
| 07 | Modèles d'attaquant — Qui attaque, et avec quoi | Profils, motivations, moyens ; menace la plus probable ; défense proportionnée | 35 min | Exercice 1 — Reconstituer les étapes d'une attaque (25 min, découverte) |
| 08 | La kill chain — Une attaque en sept étapes | Étapes de la chaîne, points où la couper, enchaînement des échecs | 35 min | Exercice bonus — Modéliser la kill chain d'une fuite de données (libre, défi facultatif) |
| 09 | Failles connues et course contre la montre — La vie d'une CVE | Anatomie d'une CVE, course patch / exploit, effet de l'IA (intelligence artificielle), organisation de la veille | 40 min | Exercice 1 — Reconstituer la course patch / exploit (40 min, application) ; Exercice 2 — Exploiter, documenter, corriger une faille connue (70 min, intégration) |
| 10 | Attaques appliquées — Trois scénarios, un même raisonnement | Injection SQL et vol de données ; XSS et vol de session ; chaîne API (Application Programming Interface) et base de données | 40 min | — |
| 11 | Attaques d'authentification — Le premier rempart, et ses failles | Credential stuffing, force brute, hameçonnage, détournement de session ; mesures de protection | 30 min | — |
| 12 | Prévention et détection — Prévenir, détecter, répondre | Mesures de prévention, journalisation, alertes exploitables, premiers gestes de réponse | 30 min | Exercice 1 — Écrire une analyse menace / prévention (55 min, intégration) |
| 13 | Tests d'intrusion — Une preuve, pas un exercice de hacking | Périmètre, règles d'engagement, autorisations ; déroulé d'une mission ; limites ; qualité du rapport | 25 min | — |

Les niveaux suivent la progression découverte, application, intégration et défi
facultatif. Un défi facultatif ne bloque jamais la progression.

### 4.3 TP intégrateur

Le **TP intégrateur — Dossier d'analyse et de sécurisation** porte sur
l'ensemble du programme. Il se déroule sur le lab Docker **DIGICHEESE**
(services `vulnerable`, `secure`, `db` et `cve`) et aboutit à un livrable
unique, structuré en six parties : cadrage, cartographie des vulnérabilités,
modélisation de l'attaque, preuve d'exploitation, prévention, détection et
réponse. Durée : **3 h 10**, en fin de J3.

Le TP est **facultatif** ; s'il est rendu, il est **noté sur 20** et compte au
bulletin. Son énoncé public est [`tp/TP-INTEGRATEUR.md`](https://github.com/DiginamicAcademy/cours-securite-vulnerabilites-attaques/blob/v1.0.8/tp/TP-INTEGRATEUR.md).
La grille détaillée et le barème sont conservés dans
[`evaluations/TP-INTEGRATEUR.md`](evaluations/TP-INTEGRATEUR.md).

## 5. Modalités pédagogiques

- **Autoformation guidée.** Les supports sont livrés d'un coup ; la personne
  avance à son rythme, en une journée ou en deux demi-journées par journée de
  contenu.
- **Cours et pratique intégrés.** Chaque chapitre associe une notion et un
  exercice. La correction se déplie sous l'énoncé, dans un bloc « Voir la
  correction ».
- **Lab Docker local.** Les manipulations se font sur les conteneurs du
  parcours, avec des données fictives. Le lab n'est pas livré dans le dépôt de
  cours : il est distribué avec le parcours et se démarre par
  `cd lab && docker compose up --build -d`.
- **Progression contrôlée.** Chaque chapitre propose un QCM (questionnaire à choix multiples) « Vérifiez vos
  acquis » avec réponses repliées. Chaque journée se termine par un checkpoint
  à cocher avant de passer à la suivante.
- **Approfondissements facultatifs.** Les sections « Aller plus loin » ne sont
  jamais exigées pour terminer une journée.

## 6. Évaluation

### 6.1 Évaluation formative

Les exercices intégrés aux chapitres, leurs corrections publiques, les QCM
« Vérifiez vos acquis » et les checkpoints de fin de journée servent
l'auto-évaluation. Ils ne sont pas notés au bulletin. Un QCM formatif
d'auto-évaluation est prévu à la fin de chaque journée, lorsqu'il est
disponible.

### 6.2 Évaluation de séquence

Un **QCM évaluatif socle J1-J3** de 24 questions est organisé en fin de J3 :
30 minutes, tentative unique, seuil de réussite à 0,7. Il porte sur le noyau
enseigné de la séquence J1-J3. Ses fichiers source et Moodle sont conservés
dans [`evaluations/qcm/`](evaluations/qcm/).

### 6.3 TP intégrateur noté

Le TP intégrateur de J3 est le seul élément noté au bulletin de ce cours. Il est
facultatif ; s'il est rendu, il est évalué sur 20 selon la grille conservée dans
[`evaluations/TP-INTEGRATEUR.md`](evaluations/TP-INTEGRATEUR.md). Le livrable
est un dossier unique, lisible sans son auteur, qui couvre les six parties du
TP et leurs annexes.

## 7. Cadre légal et éthique

Toutes les manipulations se pratiquent sur ses **propres conteneurs** et sur des
données fictives. Accéder ou se maintenir sans droit dans un système d'autrui
est un délit, prévu par les articles 323-1 et suivants du Code pénal, même
« pour tester ». Les tests d'intrusion réels se font sous contrat, dans un
périmètre défini. En cas de découverte d'une faille sur un système qui ne nous
appartient pas, la démarche attendue est la **divulgation responsable** :
signaler la faille à son propriétaire sans l'exploiter.

## 8. Ressources

- **Glossaire et ressources du cours** :
  [`A-Glossaire-et-ressources.md`](https://github.com/DiginamicAcademy/cours-securite-vulnerabilites-attaques/blob/v1.0.8/A-Glossaire-et-ressources.md) —
  définitions des acronymes et termes techniques, ressources de référence.
- **Top 10 de l'OWASP** : [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten/).
- **NVD** (National Vulnerability Database) : [nvd.nist.gov](https://nvd.nist.gov/).
- **ANSSI** (Agence nationale de la sécurité des systèmes d'information) :
  [cyber.gouv.fr](https://cyber.gouv.fr/).
- **CERT-EU** (Computer Emergency Response Team de l'Union européenne) :
  [cert.europa.eu](https://cert.europa.eu/).
- **Lab sécurité du parcours** :
  [DiginamicAcademy/lab-securite](https://github.com/DiginamicAcademy/lab-securite).

## 9. Accessibilité et adaptations

Les supports sont des pages Markdown consultables à distance et hors ligne. Les
ateliers pratiques nécessitent un environnement Docker fonctionnel. La formation
peut se suivre en présentiel ou à distance, au rythme de la personne formée.
