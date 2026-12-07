# Syllabus : Les vulnérabilités et techniques d'attaques

La fromagerie DIGICHEESE, entreprise d'étude du parcours, a mis sa boutique en
ligne. Son développeur a écrit la recherche produits en une ligne de Python :
cela fonctionne, c'est rapide, et c'est précisément le problème. Les failles les
plus graves tiennent souvent dans les lignes les plus simples à écrire.

Ce cours couvre les journées 2 et 3 du parcours de sécurité applicative :

- **Journée 2, vulnérabilités applicatives** : apprendre à voir une faille.
  Cause racine, exposition, exploitation, impact, puis les grandes familles du
  Top 10 de l'OWASP (Open Web Application Security Project).
- **Journée 3, techniques d'attaque** : suivre un attaquant de bout en bout.
  Profils, chaîne de compromission, course entre correctif et exploitation, puis
  les mesures qui coupent la chaîne.

L'enjeu n'est pas de devenir un attaquant, mais de savoir, devant un extrait de
code ou une configuration, dire où est la faille, pourquoi elle existe et ce
qu'elle coûterait, afin de décider quoi corriger en premier.

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | Les vulnérabilités et techniques d'attaques |
| Certification visée | RNCP40573, Expert en informatique et systèmes d'information |
| Niveau | 7 |
| Certificateur | 3W ACADEMY |
| Bloc de compétences | RNCP40573BC03, Concevoir et développer une application informatique |
| Position dans le parcours | Journées 2 et 3 du parcours de sécurité applicative |
| Durée | 2 jours (14 h) |
| Mode de déroulement | Présentiel, distanciel ou mixte |
| Encadrement | Formateur ou formatrice |
| Langue | Français |
| Dépôt du cours | https://github.com/DiginamicAcademy/cours-securite-vulnerabilites-attaques |

## 2. Public visé

Le cours est destiné aux personnes qui préparent le titre RNCP40573, Expert en
informatique et systèmes d'information, niveau 7, délivré par 3W ACADEMY, dans le
cadre du bloc de compétences RNCP40573BC03, Concevoir et développer une
application informatique. Il constitue les journées 2 et 3 du parcours de
sécurité applicative.

## 3. Prérequis

- Avoir suivi la journée 1 du parcours de sécurité applicative, ou maîtriser les
  notions du chapitre "Pourquoi sécuriser ?" : menace, vulnérabilité, surface
  d'attaque, confidentialité, intégrité et disponibilité.
- Disposer d'un environnement Docker fonctionnel pour les ateliers et le TP
  intégrateur.
- Aucun prérequis offensif. Les manipulations se font sur un lab Docker local,
  avec des données fictives, dans le cadre légal rappelé au § 6.

## 4. Objectifs pédagogiques et contribution au bloc

### 4.1 Objectifs pédagogiques

À l'issue de ce cours, la personne formée est capable de :

- **O1. Retracer** les quatre étapes de la vie d'une faille : cause racine,
  exposition, exploitation, impact.
- **O2. Distinguer** une cause racine d'un symptôme, et dire si un correctif
  ferme vraiment la faille.
- **O3. Identifier** les dix familles du Top 10 de l'OWASP dans un scénario
  concret.
- **O4. Relier** la gravité d'une faille à son exposition et à son contexte
  métier.
- **O5. Décrire** les étapes d'une attaque : reconnaissance, accès initial,
  escalade, mouvement, exfiltration.
- **O6. Relier** chaque mode opératoire à la mesure de prévention ou de détection
  qui le coupe.
- **O7. Lire** un avis de faille connue, identifiée par une CVE (Common
  Vulnerabilities and Exposures), et en tirer un avis d'exposition pour un
  système d'information.
- **O8. Repérer** les signes d'une vulnérabilité dans un extrait de code ou de
  configuration.
- **O9. Justifier** les priorités de défense d'une application selon les attaques
  les plus probables.

### 4.2 Contribution au bloc RNCP40573BC03

Le cours contribue au bloc RNCP40573BC03, Concevoir et développer une
application informatique, par deux compétences :

- **Développer des applications métiers en appliquant des pratiques de sécurité
  rigoureuses, afin de protéger les données et les systèmes.**
- **Rédiger les scénarios de tests et les exécuter afin de détecter les erreurs
  et de les corriger pour garantir la qualité de l'application.**

La première est travaillée pendant les deux journées : identification des
vulnérabilités et de leurs causes, lecture de code, choix des barrières,
journalisation et formulation de règles d'alerte. La seconde l'est dans
l'exercice d'exploitation, de documentation et de correction d'une faille connue
et dans le TP intégrateur, qui demandent d'écrire et d'exécuter un test de
non-régression après la correction.

## 5. Programme

Le programme se déroule sur deux journées de 7 heures, de 9h00 à 12h30 et de
13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les durées des
chapitres et des exercices sont celles des supports du cours.

### 5.1 Première journée, vulnérabilités applicatives (J2 du parcours)

| Horaire | Séquence | Durée |
| --- | --- | --- |
| 9h00 - 9h10 | Accueil : objectifs, cadre légal, présentation du lab | 10 min |
| 9h10 - 9h40 | Chapitre 01, Anatomie d'une vulnérabilité : vie d'une faille | 30 min |
| 9h40 - 10h05 | Exercice 1 du chapitre 01 : classer des scénarios dans le Top 10 de l'OWASP | 25 min |
| 10h05 - 10h20 | Pause | 15 min |
| 10h20 - 11h00 | Chapitre 02, Les injections : quand les données deviennent des instructions | 40 min |
| 11h00 - 11h40 | Exercice 1 du chapitre 02 : repérer une injection SQL dans un extrait Python/SQL | 40 min |
| 11h40 - 12h20 | Chapitre 03, Les failles web : quand le navigateur se retourne contre vous | 40 min |
| 12h20 - 12h30 | Échanges et questions | 10 min |
| 12h30 - 13h30 | Déjeuner | 1 h |
| 13h30 - 14h05 | Chapitre 04, Configuration, dépendances et failles connues | 35 min |
| 14h05 - 14h40 | Exercice 1 du chapitre 04 : lire un advisory et rédiger un avis d'exposition | 35 min |
| 14h40 - 14h55 | Pause | 15 min |
| 14h55 - 15h50 | Exercice 2 du chapitre 04 : lister les vulnérabilités et leur gravité sur un extrait de code | 55 min |
| 15h50 - 16h15 | Chapitre 05, Autres familles de failles : le même raisonnement, d'autres portes | 25 min |
| 16h15 - 16h45 | Chapitre 06, Lire du code vulnérable : la méthode des trois passes | 30 min |
| 16h45 - 17h00 | Bilan : QCM "Vérifiez vos acquis" et checkpoint de fin de journée | 15 min |

La journée couvre les chapitres 01 à 06. L'exercice bonus du chapitre 05 est
proposé hors séance, au § 5.3.

### 5.2 Deuxième journée, techniques d'attaque (J3 du parcours)

| Horaire | Séquence | Durée |
| --- | --- | --- |
| 9h00 - 9h10 | Accueil : rappel de la première journée et objectifs | 10 min |
| 9h10 - 9h45 | Chapitre 07, Modèles d'attaquant : qui attaque, et avec quoi | 35 min |
| 9h45 - 10h10 | Exercice 1 du chapitre 07 : reconstituer les étapes d'une attaque | 25 min |
| 10h10 - 10h25 | Pause | 15 min |
| 10h25 - 11h00 | Chapitre 08, La kill chain : une attaque en sept étapes | 35 min |
| 11h00 - 11h40 | Chapitre 09, Failles connues et course contre la montre : la vie d'une CVE | 40 min |
| 11h40 - 12h20 | Chapitre 10, Attaques appliquées : trois scénarios, un même raisonnement | 40 min |
| 12h20 - 12h30 | Échanges et questions | 10 min |
| 12h30 - 13h30 | Déjeuner | 1 h |
| 13h30 - 14h00 | Chapitre 11, Attaques d'authentification : le premier rempart, et ses failles | 30 min |
| 14h00 - 14h30 | Chapitre 12, Prévention et détection : prévenir, détecter, répondre | 30 min |
| 14h30 - 14h45 | Pause | 15 min |
| 14h45 - 15h40 | Exercice 1 du chapitre 12 : écrire une analyse menace / prévention | 55 min |
| 15h40 - 16h05 | Chapitre 13, Tests d'intrusion : une preuve, pas un exercice de hacking | 25 min |
| 16h05 - 16h30 | QCM évaluatif du cours | 25 min |
| 16h30 - 16h45 | Pause | 15 min |
| 16h45 - 17h00 | Bilan : checkpoint de fin de journée, synthèse et consignes pour le TP intégrateur | 15 min |

La journée couvre les chapitres 07 à 13. Les exercices 1 et 2 du chapitre 09,
ainsi que l'exercice bonus du chapitre 08, sont proposés hors séance, au § 5.3.

### 5.3 Travaux complémentaires

- **Exercices proposés hors séance** : l'exercice bonus du chapitre 05 (libre,
  facultatif), l'exercice bonus du chapitre 08 (libre, facultatif), l'exercice 1
  du chapitre 09 (40 min) et l'exercice 2 du chapitre 09 (70 min). Ils
  approfondissent le programme et préparent le TP intégrateur ; ils ne sont pas
  comptés dans les 14 heures.
- **TP intégrateur, Dossier d'analyse et de sécurisation** : facultatif,
  3 h 10, à réaliser à l'issue de la deuxième journée ; il ne compte pas dans
  les 14 heures du programme. Il porte sur l'ensemble du programme et sur le lab
  Docker DIGICHEESE (services vulnerable, secure, db et cve). Il est noté sur 20
  s'il est rendu.

## 6. Méthodes pédagogiques

- **Formation animée.** Un formateur ou une formatrice conduit la session, en
  présentiel, à distance ou en mode mixte selon le mode retenu.
- **Lecture guidée et pratique intégrée.** Chaque chapitre associe une notion à
  une pratique : un atelier rapide, un exercice intégré lorsque le chapitre en
  propose un, et un QCM de vérification. La correction se déplie sous l'énoncé,
  dans un bloc "Voir la correction".
- **Lab Docker local.** Les manipulations se font sur les conteneurs du parcours,
  avec des données fictives. Le lab se démarre par `docker compose up --build -d`.
- **Progression contrôlée.** Chaque chapitre propose un QCM "Vérifiez vos acquis"
  avec réponses repliées. Chaque journée se termine par un checkpoint à cocher.
- **Approfondissements facultatifs.** Les sections "Aller plus loin" et les
  exercices bonus ne sont jamais exigés pour terminer une journée.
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
- **Lab Docker DIGICHEESE** : quatre services (vulnerable, secure, db et cve),
  avec des données fictives, partagé avec le parcours.
- **Outil d'évaluation en ligne / LMS** pour les QCM évaluatifs.
- **Formateur ou formatrice**, sur place ou à distance selon le mode retenu.
- **QCM "Vérifiez vos acquis"** et checkpoints de fin de journée pour
  l'auto-évaluation.

## 8. Modalités d'évaluation

### 8.1 Évaluation formative

Les exercices intégrés aux chapitres, leurs corrections publiques, les QCM
"Vérifiez vos acquis" et les checkpoints de fin de journée servent à
l'auto-évaluation. Ils ne sont pas notés au bulletin.

### 8.2 QCM évaluatifs

Le QCM évaluatif propre au cours comporte 20 questions pour 25 minutes, en
tentative unique, avec un seuil de réussite de 0,7 et au moins un item pour
chacun des treize chapitres. Il est passé en fin de deuxième journée.

Le QCM évaluatif de séquence J1-J3 comporte 24 questions pour 30 minutes, en
tentative unique, avec un seuil de réussite de 0,7. Il porte sur le noyau
enseigné de la séquence J1-J3 et complète l'évaluation du parcours. Les deux QCM
se passent sur un outil d'évaluation en ligne / LMS.

### 8.3 TP intégrateur noté

Le TP intégrateur de la deuxième journée est noté sur 20 ; il est facultatif et
n'est évalué que s'il est rendu. Le livrable est un dossier unique, lisible sans
son auteur, qui couvre les six parties du TP et leurs annexes. La grille
détaillée et le barème sont conservés dans la partie pédagogique du cours.

## 9. Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Les
supports sont des pages Markdown consultables en ligne et hors ligne, structurées
en titres, tableaux et listes pour faciliter la navigation. Les ateliers et le TP
nécessitent un environnement Docker fonctionnel.

## 10. Ressources

### 10.1 Chapitres et TP

**01. Anatomie d'une vulnérabilité : vie d'une faille.** La vie d'une faille en
quatre étapes, la distinction entre cause racine et symptôme, et le lien entre
gravité, exposition et contexte métier ; l'exercice classe des scénarios dans le
Top 10 de l'OWASP. Portée : O1, O2, O3 et O4 ; il fournit le vocabulaire commun
des deux journées.

**02. Les injections : quand les données deviennent des instructions.** Le
mécanisme qui transforme une donnée en instruction, en SQL, en NoSQL et en ligne
de commande, puis les causes racines et les barrières qui les traitent
réellement ; l'exercice fait repérer une injection SQL dans un extrait
Python/SQL. Portée : O2, O3, O6 et O8 ; il apprend à remonter d'un symptôme à la
cause racine.

**03. Les failles web : quand le navigateur se retourne contre vous.** Les trois
formes de XSS (Cross-Site Scripting : réfléchi, stocké, côté DOM, Document Object
Model), le CSRF (Cross-Site Request Forgery) et le contrôle d'accès défaillant,
avec les protections qui coupent chaque chaîne. Portée : O3, O6 et O8 ; il montre
comment une sortie non échappée ou une vérification de rôle manquante devient une
attaque.

**04. Configuration, dépendances et failles connues.** Les mauvaises
configurations, les défaillances cryptographiques et les composants vulnérables,
puis le cycle de vie d'une CVE et la lecture d'un advisory ; deux exercices
portent sur un avis d'exposition et sur la liste des vulnérabilités d'un extrait
de code. Portée : O3, O4, O7 et O8 ; c'est le chapitre qui outille la lecture des
failles connues et la priorisation.

**05. Autres familles de failles : le même raisonnement, d'autres portes.** Le
SSRF (Server-Side Request Forgery), le XXE (XML External Entity), la
désérialisation non fiable et la prototype pollution, ramenés à leur cause
commune : trop de confiance, pas assez de validation. Portée : O3, O8 et O9 ; il
étend la méthode à des portes d'entrée moins évidentes.

**06. Lire du code vulnérable : la méthode des trois passes.** La méthode des
trois passes (entrées, sorties, appels système), les marqueurs à chercher, une
checklist de dix points et les limites des outils d'analyse automatique. Portée :
O8 et O9 ; il transforme la lecture de code en revue structurée.

**07. Modèles d'attaquant : qui attaque, et avec quoi.** Les profils, les
motivations et les moyens des attaquants, puis l'évaluation de la menace la plus
probable pour une application ; l'exercice fait reconstituer les étapes d'une
attaque. Portée : O5 et O9 ; il apprend à proportionner la défense au profil
réellement pertinent.

**08. La kill chain : une attaque en sept étapes.** Les sept étapes de la chaîne
de compromission, de la reconnaissance à l'exfiltration, et les points où la
défense peut la couper. Portée : O5 et O6 ; il donne la grille de lecture qui
relie une attaque aux mesures qui la neutralisent.

**09. Failles connues et course contre la montre : la vie d'une CVE.** L'anatomie
d'une CVE, la course entre correctif et exploitation, l'effet de l'intelligence
artificielle sur cette course et l'organisation d'une veille ; deux exercices
font reconstituer la course et exploiter, documenter puis corriger une faille
connue. Portée : O5, O6, O7 et O9 ; il relie la veille, la décision de corriger
et la priorisation.

**10. Attaques appliquées : trois scénarios, un même raisonnement.** Trois
scénarios complets : injection SQL et vol de données, XSS et vol de session,
chaîne entre une API (Application Programming Interface) et une base de données.
Ils enchaînent plusieurs failles de faible gravité. Portée : O5 et O6 ; il montre
comment des constats isolés se composent en attaque.

**11. Attaques d'authentification : le premier rempart, et ses failles.** La
force brute, le credential stuffing, l'hameçonnage et le détournement de session,
puis les mesures qui les limitent (limite de débit, authentification
multifacteur, expiration de session). Portée : O5 et O6 ; il applique le
raisonnement attaque / mesure au premier rempart d'une application.

**12. Prévention et détection : prévenir, détecter, répondre.** Les mesures de
prévention et de détection associées à chaque étape de la kill chain, les
événements à journaliser, la différence entre une alerte exploitable et un bruit
de journal, et les premiers gestes de réponse ; l'exercice fait rédiger une
analyse menace / prévention. Portée : O6 et O9 ; il prépare la partie détection
et réponse du TP.

**13. Tests d'intrusion : une preuve, pas un exercice de hacking.** Le périmètre,
les règles d'engagement et les autorisations d'un test d'intrusion, le déroulé
d'une mission, ses limites et la qualité d'un rapport. Portée : O6 et O9 ; il
situe le test d'intrusion parmi les mesures d'évaluation et rappelle le cadre
légal.

**A. Glossaire et ressources.** Les définitions des sigles et des termes
techniques du cours, avec les ressources de référence. Portée : il soutient tous
les objectifs en fixant le vocabulaire employé dans les chapitres.

**TP intégrateur, Dossier d'analyse et de sécurisation.** Un dossier unique en
six parties (cadrage, cartographie, modélisation, preuve, prévention, détection
et réponse) construit sur le lab DIGICHEESE, avec un test de non-régression à
l'appui. Portée : O2, O3, O4, O5, O6, O8 et O9 ; il fait mobiliser l'ensemble du
cours dans une analyse défendable.

### 10.2 Ressources externes

- Top 10 de l'OWASP : https://owasp.org/www-project-top-ten/
- NVD (National Vulnerability Database) : https://nvd.nist.gov/
- ANSSI (Agence nationale de la sécurité des systèmes d'information) :
  https://cyber.gouv.fr/
- CERT-EU (Computer Emergency Response Team de l'Union européenne) :
  https://cert.europa.eu/
- Lab sécurité du parcours : https://github.com/DiginamicAcademy/lab-securite

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.0.12.
- Référentiel RNCP consulté le 7 décembre 2026 : RNCP40573,
  https://www.francecompetences.fr/recherche/rncp/40573/
