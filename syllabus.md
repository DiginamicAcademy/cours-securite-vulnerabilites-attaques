# Syllabus : Les vulnérabilités et techniques d'attaques

La fromagerie **DIGICHEESE**, entreprise d'étude du parcours, a mis sa boutique en
ligne. Son développeur a écrit une recherche produits en une ligne de Python :
cela fonctionne, c'est rapide, et c'est précisément le problème. Les failles les
plus graves tiennent souvent dans les lignes les plus simples à écrire.

Ce cours couvre les journées 2 et 3 du parcours de sécurité applicative :

- **J2, vulnérabilités applicatives** : apprendre à *voir* une faille. Cause
  racine, exposition, exploitation, impact, puis les grandes familles du Top 10
  de l'**OWASP** (Open Web Application Security Project).
- **J3, techniques d'attaque** : suivre un attaquant de bout en bout. Profils,
  chaîne de compromission, course entre correctif et exploitation, puis les
  mesures qui coupent la chaîne.

L'enjeu n'est pas de devenir un attaquant, mais de savoir, devant un extrait de
code ou une configuration, dire **où est la faille, pourquoi elle existe et ce
qu'elle coûterait**, afin de décider quoi corriger en premier.

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | Les vulnérabilités et techniques d'attaques |
| Certification visée | RNCP40573, Expert en informatique et systèmes d'information (EISI) |
| Niveau | 7 |
| Certificateur | 3W ACADEMY |
| Bloc de compétences | RNCP40573BC03, Concevoir et développer une application informatique |
| Compétence travaillée | Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses |
| Position dans le parcours | Journées 2 et 3 du parcours de sécurité applicative |
| Durée | 2 jours (14 h) |
| Modalité | Autoformation, à son rythme |
| Langue | Français |
| Dépôt du cours | [DiginamicAcademy/cours-securite-vulnerabilites-attaques](https://github.com/DiginamicAcademy/cours-securite-vulnerabilites-attaques) |

## 2. Public visé

Le cours est destiné aux personnes qui préparent le titre RNCP40573, Expert en
informatique et systèmes d'information (EISI), dans le cadre du bloc de
compétences RNCP40573BC03, Concevoir et développer une application informatique.
Il constitue les journées 2 et 3 du parcours de sécurité applicative.

## 3. Prérequis

- Avoir suivi la journée 1 du parcours de sécurité applicative, ou maîtriser les
  notions du chapitre "Pourquoi sécuriser ?" : menace, vulnérabilité, surface
  d'attaque, confidentialité, intégrité et disponibilité.
- Aucun prérequis offensif : les manipulations se font sur un lab Docker local,
  avec des données fictives.
- Disposer d'un environnement Docker fonctionnel pour les ateliers et le TP.

## 4. Objectifs pédagogiques et contribution au bloc

### 4.1 Objectifs pédagogiques

À l'issue de ce cours, la personne formée est capable de :

- **Retracer** les quatre étapes de la vie d'une faille : cause racine,
  exposition, exploitation, impact.
- **Distinguer** une cause racine d'un symptôme, et dire si un correctif ferme
  vraiment la faille.
- **Identifier** les dix familles du Top 10 de l'OWASP dans un scénario concret.
- **Relier** la gravité d'une faille à son exposition et à son contexte métier.
- **Décrire** les étapes d'une attaque : reconnaissance, accès initial,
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

### 4.2 Contribution au bloc RNCP40573BC03

Le cours contribue au bloc RNCP40573BC03, Concevoir et développer une
application informatique, par la compétence suivante :

- **Développer des applications métiers en appliquant des pratiques de sécurité
  rigoureuses**, afin de protéger les données et les systèmes et d'améliorer la
  visibilité et l'efficacité des développeurs.

Cette compétence est travaillée pendant les deux journées : identification des
vulnérabilités et de leurs causes, lecture de code, écriture d'un test de
non-régression, journalisation et formulation de règles d'alerte.

## 5. Programme

Le programme représente **7 h 15 de lecture guidée**, ateliers rapides compris,
hors exercices intégrés et TP intégrateur. Les chapitres se lisent dans l'ordre ;
chaque chapitre qui le prévoit propose un exercice intégré, corrigé sous
l'énoncé.

### 5.1 Journée 2, vulnérabilités applicatives (chapitres 01 à 06)

| # | Chapitre | Contenu | Lecture | Exercice intégré |
| --- | --- | --- | --- | --- |
| 01 | Anatomie d'une vulnérabilité : vie d'une faille | Cause racine, exposition, exploitation, impact ; cause racine ou symptôme ; gravité et exposition | 30 min | Exercice 1, classer des scénarios dans le Top 10 de l'OWASP (25 min, découverte) |
| 02 | Les injections : quand les données deviennent des instructions | Données et instructions ; injections SQL (Structured Query Language), NoSQL (bases non relationnelles) et de commandes ; causes racines et barrières | 40 min | Exercice 1, repérer une injection SQL dans un extrait Python/SQL (40 min, application) |
| 03 | Les failles web : quand le navigateur se retourne contre vous | XSS (Cross-Site Scripting) réfléchi, stocké et DOM (Document Object Model) ; CSRF (Cross-Site Request Forgery) ; Broken Access Control ; rangement dans la carte OWASP | 40 min | Aucun |
| 04 | Configuration, dépendances et failles connues | Mauvaise configuration, défaillances cryptographiques, composants vulnérables ; CVE, CVSS (Common Vulnerability Scoring System), advisory, SCA (Software Composition Analysis) | 35 min | Exercice 1, lire un advisory et rédiger un avis d'exposition (35 min, application) ; exercice 2, lister les vulnérabilités et leur gravité sur un extrait de code (55 min, intégration) |
| 05 | Autres familles de failles : le même raisonnement, d'autres portes | SSRF (Server-Side Request Forgery), XXE (XML External Entity), désérialisation non fiable, prototype pollution ; confiance et validation | 25 min | Exercice bonus, modéliser les vulnérabilités d'un pipeline de données (libre, facultatif) |
| 06 | Lire du code vulnérable : la méthode des trois passes | Entrées, sorties et appels système ; marqueurs à chercher ; checklist de dix points ; apports et limites des outils SAST (Static Application Security Testing) | 30 min | Aucun |
| | **Total J2** | | **3 h 20** | **2 h 35** |

### 5.2 Journée 3, techniques d'attaque (chapitres 07 à 13)

| # | Chapitre | Contenu | Lecture | Exercice intégré |
| --- | --- | --- | --- | --- |
| 07 | Modèles d'attaquant : qui attaque, et avec quoi | Profils, motivations, moyens ; menace la plus probable ; défense proportionnée | 35 min | Exercice 1, reconstituer les étapes d'une attaque (25 min, découverte) |
| 08 | La kill chain : une attaque en sept étapes | Étapes de la chaîne, points où la couper, enchaînement des échecs | 35 min | Exercice bonus, modéliser la kill chain d'une fuite de données (libre, facultatif) |
| 09 | Failles connues et course contre la montre : la vie d'une CVE | Anatomie d'une CVE, course patch / exploit, effet de l'IA (intelligence artificielle), organisation de la veille | 40 min | Exercice 1, reconstituer la course patch / exploit (40 min, application) ; exercice 2, exploiter, documenter, corriger une faille connue (70 min, intégration) |
| 10 | Attaques appliquées : trois scénarios, un même raisonnement | Injection SQL et vol de données ; XSS et vol de session ; chaîne API (Application Programming Interface) et base de données | 40 min | Aucun |
| 11 | Attaques d'authentification : le premier rempart, et ses failles | Credential stuffing, force brute, hameçonnage, détournement de session ; mesures de protection | 30 min | Aucun |
| 12 | Prévention et détection : prévenir, détecter, répondre | Mesures de prévention, journalisation, alertes exploitables, premiers gestes de réponse | 30 min | Exercice 1, écrire une analyse menace / prévention (55 min, intégration) |
| 13 | Tests d'intrusion : une preuve, pas un exercice de hacking | Périmètre, règles d'engagement, autorisations ; déroulé d'une mission ; limites ; qualité du rapport | 25 min | Aucun |
| | **Total J3** | | **3 h 55** | **3 h 10** |

Les niveaux suivent la progression découverte, application, intégration et défi
facultatif. Un défi facultatif ne bloque jamais la progression.

### 5.3 TP intégrateur

Le **TP intégrateur, Dossier d'analyse et de sécurisation**, porte sur
l'ensemble du programme. Il se déroule sur le lab Docker **DIGICHEESE** (services
`vulnerable`, `secure`, `db` et `cve`) et aboutit à un livrable unique, structuré
en six parties, suivi d'annexes : cadrage, cartographie des vulnérabilités,
modélisation de l'attaque, preuve d'exploitation, prévention, détection et
réponse. Durée : **3 h 10**, en fin de J3.

Le TP est **facultatif** ; s'il est rendu, il est **noté sur 20**. Son énoncé
public est [`tp/TP-INTEGRATEUR.md`](tp/TP-INTEGRATEUR.md). La grille détaillée et
le barème sont conservés dans `evaluations/TP-INTEGRATEUR.md`.

## 6. Méthodes pédagogiques

- **Autoformation guidée.** Les supports sont consultables en autonomie ; la
  personne avance à son rythme.
- **Cours et pratique intégrés.** Chaque chapitre associe une notion et un
  exercice. La correction se déplie sous l'énoncé, dans un bloc "Voir la
  correction".
- **Lab Docker local.** Les manipulations se font sur les conteneurs du
  parcours, avec des données fictives. Le lab est distribué avec le parcours et
  se démarre par `docker compose up --build -d`.
- **Progression contrôlée.** Chaque chapitre propose un QCM (questionnaire à
  choix multiples) "Vérifiez vos acquis" avec réponses repliées. Chaque journée
  se termine par un checkpoint à cocher.
- **Approfondissements facultatifs.** Les sections "Aller plus loin" ne sont
  jamais exigées pour terminer une journée.
- **Cadre légal et éthique.** Toutes les manipulations se pratiquent sur ses
  propres conteneurs et sur des données fictives. Accéder ou se maintenir sans
  droit dans un système d'autrui est un délit, prévu par les articles 323-1 et
  suivants du Code pénal, même "pour tester". Les tests d'intrusion réels se font
  sous contrat, dans un périmètre défini. En cas de découverte d'une faille sur
  un système qui ne nous appartient pas, la démarche attendue est la
  **divulgation responsable** : signaler la faille à son propriétaire sans
  l'exploiter.

## 7. Moyens

- **Supports de cours** en Markdown, consultables en ligne et hors ligne.
- **Exercices intégrés et corrections publiques**, dépliées sous chaque énoncé.
- **Lab Docker DIGICHEESE** : quatre services (`vulnerable`, `secure`, `db` et
  `cve`), avec des données fictives, partagé avec le parcours.
- **QCM "Vérifiez vos acquis"** et checkpoints de fin de journée pour
  l'auto-évaluation.
- **QCM évaluatifs et TP intégrateur** pour l'évaluation.

## 8. Modalités d'évaluation

### 8.1 Évaluation formative

Les exercices intégrés aux chapitres, leurs corrections publiques, les QCM
"Vérifiez vos acquis" et les checkpoints de fin de journée servent à
l'auto-évaluation. Ils ne sont pas notés au bulletin.

### 8.2 Évaluations de séquence

Deux QCM évaluatifs sont prévus :

- Le **QCM évaluatif propre au cours**, 20 questions, 25 minutes, tentative
  unique, seuil de réussite 0,7. Il comporte au moins un item pour chacun des
  treize chapitres. Ses fichiers source et Moodle sont conservés dans
  `evaluations/qcm/` (`02-evaluatif-vulnerabilites`).
- Le **QCM évaluatif socle J1-J3**, 24 questions, 30 minutes, tentative unique,
  seuil de réussite 0,7. Il porte sur le noyau enseigné de la séquence J1-J3. Ses
  fichiers source et Moodle sont conservés dans `evaluations/qcm/`
  (`01-evaluatif-socle`).

### 8.3 TP intégrateur noté

Le TP intégrateur de J3 est noté sur 20 ; il est facultatif et n'est évalué que
s'il est rendu. Le livrable est un dossier unique, lisible sans son auteur, qui
couvre les six parties du TP et leurs annexes. La grille détaillée et le barème
sont conservés dans `evaluations/TP-INTEGRATEUR.md`.

## 9. Accessibilité

Les supports sont des pages Markdown consultables en ligne et hors ligne. Les
ateliers et le TP nécessitent un environnement Docker fonctionnel. La formation
se suit à son rythme.

## 10. Ressources

- **Glossaire et ressources du cours** :
  [`A-Glossaire-et-ressources.md`](A-Glossaire-et-ressources.md), définitions des
  acronymes et termes techniques, ressources de référence.
- **Top 10 de l'OWASP** : [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten/).
- **NVD** (National Vulnerability Database) : [nvd.nist.gov](https://nvd.nist.gov/).
- **ANSSI** (Agence nationale de la sécurité des systèmes d'information) :
  [cyber.gouv.fr](https://cyber.gouv.fr/).
- **CERT-EU** (Computer Emergency Response Team de l'Union européenne) :
  [cert.europa.eu](https://cert.europa.eu/).
- **Lab sécurité du parcours** :
  [DiginamicAcademy/lab-securite](https://github.com/DiginamicAcademy/lab-securite).

## 11. Mise à jour

- Dernière mise à jour du syllabus : 4 décembre 2026.
- Version du cours : v1.0.10.
- Référentiel RNCP consulté le 4 décembre 2026 : RNCP40573,
  [fiche France Compétences](https://www.francecompetences.fr/recherche/rncp/40573/).
