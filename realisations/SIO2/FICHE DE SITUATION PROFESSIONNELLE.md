# FICHE DE SITUATION PROFESSIONNELLE — BLOC 1 (ÉPREUVE E5)

## 1. IDENTIFICATION GÉNÉRALE
- **Titre de la réalisation :** Développement d'une application C# de gestion du parc matériel et des incidents (GSB Incidents)
- **Cadre de réalisation :** [ ] Stage 1  [ ] Stage 2  [ ] Atelier de professionnalisation  [x] Projet de cours
- **Période de réalisation :** Novembre 2026 *(du 03/11/2026 au 15/11/2026)*
- **Modalité :** [ ] Individuel  [x] En équipe (4 personnes : Benjamin Bastide, Emma, SFARKOUCH, Kimy)
- **Localisation / Organisation cliente :** Laboratoire pharmaceutique Galaxy Swiss Bourdin (GSB), contexte fictif du BTS SIO

## 2. CONTEXTE ET OBJECTIFS
- **Contexte organisationnel :** GSB est un laboratoire pharmaceutique dont les salariés utilisent un parc de postes informatiques. Le service informatique est composé de techniciens chargés du support et d'un responsable qui gère les équipes.
- **Problématique / Besoin exprimé :** Les pannes étaient signalées sans outil commun : impossible de savoir quel matériel était en panne, qui traitait l'incident et où en était sa résolution. Le responsable n'avait aucune donnée chiffrée sur l'activité du support.
- **Objectifs fixés :**
  - Développer une application de bureau qui centralise le parc matériel et les tickets d'incident dans une base de données MySQL.
  - Proposer une connexion par identifiant et mot de passe, avec un affichage adapté à chaque profil (Utilisateur, Technicien, Responsable).
  - Permettre à l'utilisateur de déclarer un incident sur un matériel et de suivre ses tickets.
  - Permettre au technicien de gérer le matériel (ajout, consultation, suppression) et de prendre en charge puis traiter les incidents.
  - Permettre au responsable de gérer le personnel (techniciens et utilisateurs) et de consulter des statistiques sur les incidents.

## 3. DÉMARCHE ET ENVIRONNEMENT TECHNIQUE
- **Environnement technologique mobilisé :**
  - *Système :* Windows (poste de développement)
  - *Développement :* Visual Studio, C# / Windows Forms sous .NET 8 (`net8.0-windows`)
  - *Base de données :* MySQL, base `projetgestion`, accessible via le connecteur NuGet `MySql.Data`
  - *Versionnement :* Git / GitHub, dépôt partagé entre les 4 membres de l'équipe
- **Démarche suivie étape par étape :**
  1. *Modélisation et classes métier (03/11) :* Création des classes `Personnel`, `Utilisateur`, `Technicien`, `Responsable`, `Materiel` et `Ticket`. Une première maquette de l'interface est réalisée.
  2. *Base de données et accès aux données (03 au 05/11) :* Création de la classe `BD` qui regroupe toutes les requêtes SQL (ajout, modification, suppression, lecture). Toutes les requêtes utilisent des paramètres (`@login`, `@mdp`…) pour éviter les injections SQL.
  3. *Connexion et gestion des profils (10 au 12/11) :* Écran de connexion avec identifiant, mot de passe et choix du poste. L'application vérifie le compte dans la table `Personnel`, contrôle que le poste choisi correspond au compte, puis n'affiche que l'onglet du profil concerné. Les autres onglets sont retirés et réaffichés à la déconnexion.
  4. *Héritage (12/11) :* Les classes `Utilisateur`, `Technicien` et `Responsable` héritent de `Personnel` pour ne pas répéter les informations communes (nom, prénom, login, poste…).
  5. *Fonctionnalités par profil (14 et 15/11) :*
     - *Utilisateur :* choix d'un matériel, description de l'incident, niveau d'urgence (Faible, Moyen, Critique), envoi du ticket et affichage de « Mes tickets ». À l'envoi, le matériel passe automatiquement à l'état « En panne ».
     - *Technicien :* ajout, consultation et suppression de matériel (avec confirmation, et suppression des tickets liés). Liste des incidents, prise en charge d'un ticket, modification de l'état, de l'urgence et du suivi (travail effectué). Quand un ticket est « Clôturé » et qu'aucun autre ticket n'est ouvert sur ce matériel, celui-ci repasse « En service ».
     - *Responsable :* ajout, modification et suppression de techniciens et d'utilisateurs. Onglet Statistiques : nombre et pourcentage d'incidents par état, durée moyenne de résolution, incidents pris en charge et résolus par technicien, incidents déclarés et résolus par utilisateur.
  6. *Tests et corrections (15/11) :* Vérification de chaque profil avec des comptes de test, contrôle des champs vides et messages d'erreur, correction des méthodes de la classe `BD`.
- **Gestion des imprévus / Incidents rencontrés :**
  - *Problèmes de connexion à la base :* l'application ne se connectait pas au serveur MySQL distant. Plusieurs corrections ont été nécessaires (« Fix Connection », « Correction de problème de connection ») pour régler la chaîne de connexion.
  - *Conflits Git :* à quatre sur le même formulaire `FormPrincipal`, les modifications simultanées du fichier `FormPrincipal.Designer.cs` ont créé des conflits et un retour arrière (*revert*) a dû être fait. Nous avons ensuite mieux réparti le travail par onglet.
  - *Suppression d'une personne liée à des incidents :* la base refusait la suppression à cause des clés étrangères. Un message clair est maintenant affiché à l'utilisateur au lieu d'un plantage.

## 4. RÔLE ET CONTRIBUTION PERSONNELLE
- **Responsabilité précise :** Développeur, responsable du dépôt GitHub. J'ai pris en charge la connexion, la gestion des profils et la finalisation des onglets Utilisateur et Technicien.
- **Actions menées individuellement :**
  - Création et gestion du dépôt GitHub du projet.
  - Méthode de connexion `SeConnecter()` dans la classe `BD` et branchement à la base MySQL.
  - Écran de connexion : choix du poste dans une liste déroulante, vérification du poste, affichage ou masquage des onglets selon le profil, bouton de déconnexion.
  - Bouton « Admin » pour afficher tous les onglets pendant les tests.
  - Méthodes `GetMateriels()`, `GetTicket()` et `GetTicketsUtilisateur()`.
  - Envoi d'un ticket par l'utilisateur (`btnEnvoyer_Click`) et finalisation de l'onglet Utilisateur.
  - Finalisation de l'onglet Technicien (gestion du matériel, prise en charge et traitement des incidents).
  - Interface de l'onglet Statistiques.
- **Répartition dans l'équipe :**
  - Benjamin Bastide : connexion, profils, onglets Utilisateur et Technicien, gestion du dépôt Git.
  - Emma : classes métier, interface, classe `BD`, héritage, onglet Personnel et calcul des statistiques.
  - SFARKOUCH : requêtes d'ajout, de modification et de suppression dans la classe `BD`.
  - Kimy : classe `Ticket` et boutons de l'onglet Technicien.

## 5. LIVRABLES ET PREUVES ASSOCIÉES
- Code source versionné : https://github.com/spooltie/Projet-CSharp-Gestion
- Historique des commits (traçabilité de la contribution de chacun) : https://github.com/spooltie/Projet-CSharp-Gestion/commits/main
- README du projet (fonctionnalités par profil, technologies, lancement)
- Extraits de code commentés à mettre dans `preuves/Code` : méthode `SeConnecter()`, `AjouteTicket()` (passage du matériel « En panne »), `ModificationTicket()` (retour « En service »), `GetStatsIncidents()`
- Modèle de la base de données (tables `Personnel`, `Utilisateurs`, `Technicien`, `Responsable`, `Materiel`, `Ticket`) à mettre dans `preuves/BDD`
- Captures d'écran à mettre dans `preuves/Captures` : connexion, déclaration d'un ticket, « Mes tickets », gestion du matériel, traitement d'un incident, gestion du personnel, statistiques *(masquer les mots de passe)*

## 6. COMPÉTENCES DU BLOC 1 MOBILISÉES
- [x] **B1.1 — Gérer le patrimoine informatique :** L'application recense le matériel du parc (processeur, disque, logiciels, date d'ajout, état) et gère les comptes et habilitations du personnel selon leur poste (savoirs S1 et S2).
- [x] **B1.2 — Répondre aux incidents et demandes d'assistance :** Développement d'un outil de ticketing complet : déclaration, niveau d'urgence, prise en charge par un technicien, suivi du travail effectué et clôture, sur le modèle du cycle de vie d'un incident ITIL (savoir S6). Programmation orientée objet et requêtes SQL (savoir S10).
- [ ] **B1.3 — Développer la présence en ligne**
- [x] **B1.4 — Travailler en mode projet :** Projet mené à quatre sur deux semaines, avec une répartition du travail par fonctionnalité et un suivi de l'avancement par les commits Git (savoirs S14 et S15).
- [x] **B1.5 — Mettre à disposition des utilisateurs un service informatique :** Livraison d'une application utilisable par trois profils différents, testée avec des comptes de test pour chaque profil (savoir S17).
- [x] **B1.6 — Organiser son développement professionnel :** Projet publié sur GitHub et intégré au portfolio. Apprentissage autonome du connecteur MySQL pour C# et de l'héritage.

## 7. BILAN RÉFLEXIF ET AUTO-ÉVALUATION
- **Points forts :**
  - Application fonctionnelle pour les trois profils, avec un seul formulaire et des onglets qui s'affichent selon la personne connectée.
  - Requêtes SQL paramétrées partout, ce qui protège contre les injections SQL.
  - Mise à jour automatique de l'état du matériel (« En panne » à la déclaration, « En service » à la clôture).
  - Statistiques utiles au responsable pour piloter le support.
- **Axes d'amélioration :**
  - *Sécurité des mots de passe :* ils sont stockés et comparés en clair dans la table `Personnel`. Il faudrait les hacher (par exemple avec BCrypt) pour respecter le RGPD et les bonnes pratiques.
  - *Identifiants de la base dans le code :* l'adresse du serveur, le login et le mot de passe MySQL sont écrits directement dans `BD.cs` et donc visibles sur GitHub. Il faudrait les placer dans un fichier de configuration exclu du dépôt et utiliser un compte MySQL avec des droits limités.
  - *Bouton « Admin » :* il donne accès à tous les onglets sans authentification. Utile pour les tests, il doit être retiré avant une mise en production.
  - *Gestion des erreurs :* les connexions à la base ne sont pas protégées par des blocs `try/catch` ou `using`. Si le serveur est indisponible, l'application plante au lieu d'afficher un message.
  - *Code inachevé :* la méthode `GetTicketsNonClotures()` n'est pas encore implémentée.
  - *Organisation :* plusieurs personnes modifiaient le même formulaire en même temps. Travailler avec des branches Git par fonctionnalité aurait évité les conflits.
- **Compétences professionnelles consolidées :** Programmation orientée objet en C# (classes, constructeurs, héritage), accès à une base MySQL depuis une application, requêtes SQL avec jointures et agrégats (`COUNT`, `SUM`, `AVG`, `GROUP BY`), gestion des droits selon le profil, travail en équipe avec Git et GitHub.
