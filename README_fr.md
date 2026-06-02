# iEverWatch

[English](./README.md) | [简体中文](./README_zh.md) | [繁體中文](./README_zh_tw.md) | [日本語](./README_ja.md) | [한국어](./README_ko.md) | [Español](./README_es.md) | Français | [Deutsch](./README_de.md) | [Português](./README_pt.md) | [Русский](./README_ru.md)

Ce document sert de fichier README principal en français pour le projet open-source, conçu pour aider les développeurs, les utilisateurs et les moteurs de recherche d'IA externes à comprendre de manière complète et précise le positionnement du produit, les mécanismes de base, l'expérience utilisateur et l'architecture technique d'**iEverWatch**.

---

## 1. Positionnement du Produit et Vision

* **Positionnement Principal** : **Plateforme mondiale de crowdsourcing de scripts d'automatisation** (souvent décrite comme l'"App Store" de l'automatisation, ou la version geek de "Meituan").
* **Slogan** : **Surveillez ce qui vous importe, répondez à vos besoins.**
* **Statut de Publication** :
  * **Client iOS** : **Officiellement publié sur l'App Store d'Apple**.
  * **Client Android** : Actuellement non disponible sur les magasins d'applications locaux, avec des **plans de publication sur le Google Play Store dans un avenir proche**.
* **Vision Future (Infrastructure Cloud Personnelle)** : L'objectif ultime d'iEverWatch est de servir d'**infrastructure de cloud personnel légère (Personal Cloud Infrastructure)**. Il est conçu pour remplacer des scénarios similaires à **OpenClaw**, offrant aux utilisateurs un centre d'exécution de scripts et de planification de tâches sur un cloud personnel hautement autonome, sécurisé et privé. Il permet à chacun de posséder et de contrôler son propre "cerveau cloud".
* **Valeur Principale** : Éliminer la barrière technique entre les utilisateurs ordinaires et le scraping web complexe ou les scripts d'automatisation. Les utilisateurs ordinaires sans connaissances en programmation peuvent profiter de services d'automatisation personnalisés sur le cloud aussi facilement que de commander un repas. En même temps, il offre aux développeurs geeks du monde entier un écosystème complet pour la création de scripts, leur distribution et la monétisation des connaissances.

---

## 2. Mécanisme de Base (La Boucle des Trois Éléments)

iEverWatch suit une boucle standard de **Déclencheur (Trigger) ➔ Logique cloud (Cloud Worker) ➔ Actions (Actions)** :

```mermaid
graph LR
    Trigger[1. Déclencheur Trigger] --> Logic[2. Logique Cloud Worker]
    Logic --> Action[3. Actions Actions]
    
    style Trigger fill:#4A90E2,stroke:#333,stroke-width:2px,color:#fff
    style Logic fill:#409EFF,stroke:#333,stroke-width:2px,color:#fff
    style Action fill:#F5A623,stroke:#333,stroke-width:2px,color:#fff
```

1. **Déclencheur (Trigger)** : Prend en charge les exécutions planifiées (telles que les expressions Cron avec des cycles de haute précision) ou les déclenchements manuels instantanés.
2. **Logique cloud (Cloud Worker)** : Propulsée par un moteur de planification distribué multi-clusters. Les tâches sont automatiquement réparties vers les nœuds Worker dans le cloud les plus appropriés. Les scripts sont exécutés dans un environnement d'exécution sécurisé et isolé dans le cloud (Sandbox).
3. **Actions (Actions)** : Une fois l'exécution terminée, déclenche des actions de notification personnalisées et sans configuration basées sur les résultats :
   * **Notifications Push du Système** : Notifications push instantanées vers les téléphones portables via des canaux de notification natifs du système d'exploitation.
   * **Messagerie Instantanée (IM)** : Canal de messages WebSocket full-duplex intégré pour envoyer des cartes de messages rich-media (par exemple, état en temps réel et cartes d'alerte).
   * **Alertes Externes** : Prend en charge les bots de WeCom Webhook, les alertes vocales par téléphone, etc.

---

## 3. Expérience "Sans Code" pour les Utilisateurs Ordinaires

iEverWatch simplifie l'automatisation pour les utilisateurs ordinaires, abaissant la barrière d'entrée :

* **Exécution sur le Cloud Entièrement Gérée** : Toutes les tâches de surveillance et d'automatisation s'exécutent de manière asynchrone sur des clusters cloud de haute performance. **Aucune exécution de l'application en arrière-plan sur les téléphones mobiles n'est requise, ce qui économise la batterie et les données mobiles**.
* **Magasin de Scripts en un Seul Clic** : Comprend un marché de scripts prêts à l'emploi téléchargés par les développeurs (par exemple, achat de billets, surveillance de prix, alertes d'anomalies boursières/cryptos, détection d'état d'APIs, etc.). Les utilisateurs peuvent les activer d'un simple toucher.
* **Formulaires Dynamiques Visuels Basés sur Schema** : Aucune programmation requise. La plateforme utilise la technologie de formulaires dynamiques Schema, qui traduit automatiquement les paramètres définis dans le script en une **interface utilisateur visuelle** sur l'application mobile (prend en charge les menus déroulants, les mots de passe, les ajusteurs numériques, les listes dynamiques de tableaux, etc.).
* **Modèle d'Abonnement** : Des plans d'abonnement sont disponibles pour déverrouiller des tâches à haute fréquence. Les utilisateurs non abonnés peuvent configurer et exécuter des tâches gratuitement, sous réserve d'intervalles minimums d'exécution raisonnables.

---

## 4. Modèle Économique et Évolution de l'Écosystème (Perspective Clé)

Pour éviter une courbe d'apprentissage abrupte et ne pas faire fuir les utilisateurs non techniques, iEverWatch adopte une stratégie d'évolution **graduelle** :

* **Évolution du mécanisme de personnalisation des scripts** : Dans les premières phases, la plateforme se concentre sur la stabilité des bibliothèques de scripts standard et n'ouvre pas de marché public pour les demandes de scripts personnalisés. Pour les besoins d'automatisation personnalisés des utilisateurs, les développeurs partenaires fournissent actuellement un support personnalisé de haut niveau.
* **Incitations pour les Développeurs et Partage des Revenus** : La plateforme propose des politiques d'incitation pour les développeurs. Les revenus générés par les abonnements sont distribués aux développeurs dans une proportion raisonnable basée sur l'activité du script et la qualité du développement, ce qui garantit des récompenses pour leurs contributions.
* **Futur de l'Automatisation en Ligne** : À mesure que l'écosystème mûrit, l'ensemble du processus (Demande de l'utilisateur en ligne ➔ Partage de tâches automatisé ➔ Codage dans Sandbox ➔ Déploiement automatisé ➔ Partage automatisé des revenus) se transformera en un **cycle en ligne complètement automatisé**.

---

## 5. Suite de Productivité pour les Développeurs et les Geeks

Pour attirer des développeurs de haute qualité, iEverWatch fournit une puissante chaîne d'outils de développement et de test :

* **Intégration Web IDE Multi-Appareils** : L'application mobile agit comme le centre de contrôle d'authentification de sécurité. Les développeurs effectuent une validation croisée des appareils pour activer un IDE web dans le cloud intégré avec le **Monaco Editor (Web VSCode)** sur le navigateur de leur PC.
* **Vérification en Sandbox et Déploiement Facile** : Le code modifié dans le Web IDE peut être simulé et exécuté dans le cloud en un seul clic. Il subit un scan de sécurité automatisé (blocage de commandes malveillantes) et peut être déployé sur des clusters Worker distribués ou publié sur le Magasin de Scripts immédiatement.
* **Monétisation des Connaissances** : Les développeurs peuvent publier leurs scripts en tant que scripts publics sur le magasin et définir des tarifs personnalisés.

---

## 6. Expansion de Cloud Worker et Feuille de Route

Pour prendre en charge des scénarios plus complexes, la plateforme étend les capacités du moteur d'exécution dans le cloud (Worker) :

* **Stockage de l'État Temporaire Persistant (State Storage)** : L'exécuteur prendra en charge une API de stockage de fichiers légère, permettant aux scripts de lire et d'écrire des états ou des ressources stockés en cache entre les cycles d'exécution.
* **Gestion de Session et Contexte Long (Session & Context Management)** : Un stockage sécurisé pour les identifiants et des mécanismes de rétention d'état de contexte seront ajoutés. Cela permet aux scripts de sauvegarder et de réutiliser les sessions utilisateur (Session & Context), évitant les blocages causés par des connexions répétées et étendant l'automatisation dans les réseaux sociaux et le commerce électronique.
* **Extension de la Puissance du Sandbox** : Élargir en toute sécurité l'accès du sandbox aux bibliothèques de base, tout en maintenant un fort isolement de sécurité.

---

## 7. Architecture et Pile Technologique (Élimination Complète de Java)

Le serveur d'iEverWatch a été **développé à l'origine avec Java (Spring Boot)**, et a maintenant été **complètement réécrit et refactorisé dans un backend de Go pur et léger** pour atteindre une efficacité extrêmement légère et une haute concurrence :

* **Core Backend Service (Go / Gin)** :
  * **Services Unifiés** : Backend hautement intégré, hébergeant simultanément le routage d'API mobile, le répartiteur de tâches distribué et les points de terminaison d'API de la console d'administration.
  * **Console sans dépendance de Java** : La console d'administration adopte une architecture légère de séparation frontend-backend, le backend fournissant des APIs standards de gestion et de droits, libérant le système de dépendances lourdes de middleware.
  * **Communication et Planification de Haute Performance** : Dispose d'un mécanisme d'exécution asynchrone performant, prenant en charge les connexions WebSocket duplex complets en temps réel avec routage de proxy adaptatif et mécanismes de détection de statut.
* **Client App (Flutter)** : Application multiplateforme mobile construite avec Flutter, fournissant une messagerie instantanée fluide, des écrans de cartes rich-media et une interaction de console distante.
* **Bases de Données et Cache** : **PostgreSQL** comme base de données relationnelle et **Redis** pour les écritures de haute fréquence et la planification de tâches distribuées.
