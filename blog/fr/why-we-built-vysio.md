---
title: "Pourquoi nous avons créé Vysio : un navigateur pour développeurs sur iPad"
date: "2026-06-14"
description: "Pourquoi nous avons créé Vysio, un navigateur iPad avec inspection web, commandes et espaces de développement distants."
author: "Pierre Perrin"
readTime: "5 min de lecture"
---

> Lire cet article sur le site de Vysio : [vysio.app/fr/blog/why-we-built-vysio](https://vysio.app/fr/blog/why-we-built-vysio). Ceci en est une copie.

> **Mise à jour :** Vysio est désormais un navigateur pour développeurs sur iPhone et iPad, avec un inspecteur web intégré en plus de la prise en charge des IDE distants. Les favoris et l'historique se synchronisent entre vos appareils via iCloud. [Découvrez pourquoi Vysio devient un navigateur pour développeurs](https://vysio.app/fr/blog/why-vysio-is-becoming-a-developer-browser).

Il existe une frustration bien particulière que seuls les développeurs connaissent : quand le bon outil existe presque.

Depuis deux ans, j'essaie de faire de mon iPad mon principal outil de développement. Pas parce que c'est à la mode. Parce qu'un iPad Pro avec une puce M4, une connexion cellulaire et un Magic Keyboard est tout simplement le meilleur ordinateur portable que j'aie jamais eu. Il est léger, silencieux, son écran est excellent et sa batterie tient toute la journée.

Le matériel était prêt. Le logiciel ne l'était pas.

## La configuration qui aurait dû fonctionner

GitHub Codespaces aurait dû régler le problème. La puissance de l'environnement de développement n'était plus liée à l'appareil entre vos mains. Une instance VS Code dans le cloud, un accès terminal complet, du stockage persistant — tout cela accessible depuis n'importe quel navigateur, sur n'importe quel appareil.

"N'importe quel appareil" — y compris l'iPad.

J'ai donc essayé. J'ai ouvert `github.dev` dans Safari. La page s'est chargée. Tout avait l'air normal. Et puis j'ai commencé à vraiment écrire du code.

En cinq minutes, j'avais :
- Déclenché une boîte de dialogue d'impression Safari en essayant d'ouvrir un fichier avec `Cmd + P`
- Fermé accidentellement mon onglet de navigation en essayant de fermer un onglet d'éditeur avec `Cmd + W`
- Perdu ma connexion Codespace parce que l'écran de l'iPad s'était mis en veille pendant une longue compilation

Le troisième problème était le plus décourageant. La compilation était presque terminée. J'ai regardé ailleurs pendant trente secondes. Quand je suis revenu, la connexion WebSocket était morte et j'ai dû relancer la compilation.

## Ce qu'on a essayé en premier

La première étape évidente était de chercher une application existante. Quelque chose conçu spécifiquement pour coder dans Codespaces depuis l'iPad.

Il n'y avait rien. Pas vraiment.

Il y avait des clients SSH, qui résolvent un problème différent. Il y avait des éditeurs généralistes. Il y avait des bidouilles et des astuces partagées sur Reddit. Je n'ai pas trouvé d'outil qui traite l'iPad comme un vrai client pour les outils que j'utilisais déjà : Codespaces, VS Code, les raccourcis clavier matériels et l'authentification GitHub sécurisée.

On l'a donc construit.

## Les décisions qui ont façonné Vysio

**Vos jetons restent sur votre iPad.**

La première décision de conception était la plus importante : Vysio ne stockerait jamais vos jetons GitHub sur un serveur que nous contrôlons. Votre jeton OAuth est stocké dans le trousseau d’Apple sur votre appareil, et vous pouvez verrouiller un espace de travail par Face ID. Notre serveur se contente de finaliser la connexion à GitHub et vous renvoie aussitôt le jeton ; ensuite, toutes les requêtes GitHub partent directement de votre iPad. L’omnibar IA, optionnel et ajouté plus tard, s’appuie sur un petit service Vysio qui ne reçoit jamais votre code ni vos jetons.

Ce n'était pas une fonctionnalité. C'était une contrainte que nous nous sommes imposée avant d'écrire la moindre ligne de code.

**Un navigateur configuré pour les développeurs, pas seulement pour le grand public.**

La deuxième décision était technique. Nous ne voulions pas d'une simple coquille qui ouvre une URL. Nous avons construit un véritable navigateur avec onglets, navigation de bureau, omnibar pour les URL et les commandes, et inspecteur web intégré. Sa couche `WKWebView` reste configurée pour que les raccourcis atteignent les espaces distants au lieu d'être interceptés par Safari.

**Écran actif, connexion maintenue.**

Tant qu'un espace de travail est ouvert, Vysio empêche l'écran de l'iPad de se mettre en veille. Les compilations longues et les suites de tests ne dépendent plus d'un tapotement régulier sur l'écran.

**Les espaces distants au cœur de l'app.**

La gestion des Codespaces — lister vos espaces, voir leur état, les démarrer et les arrêter — se déroule dans une interface SwiftUI native. Mais Codespaces n'est qu'une partie de Vysio : documentation, tableaux de bord, serveurs de prévisualisation et pages en cours de création cohabitent dans le même navigateur pensé pour les développeurs.

## Ce que Vysio est devenu

Vysio est né d'une question précise : comment rendre les environnements de développement distants naturels sur iPad ? En y répondant, un besoin plus large est apparu. Les développeurs doivent aussi consulter de la documentation, ouvrir des outils locaux, inspecter des pages, modifier du CSS, surveiller le réseau et lancer des commandes sans jongler entre plusieurs applications.

Aujourd'hui, Vysio est d'abord un navigateur pour développeurs. Son inspecteur web et son omnibar intègrent la navigation au cycle de développement, tandis que la gestion native de Codespaces et les IDE distants restent de vrais éléments différenciateurs.

Nous n'essayons pas de reproduire un Mac. Nous essayons de faire fonctionner l'iPad correctement avec les outils que les développeurs utilisent déjà.

## Où nous en sommes

Pendant les tests, le retour le plus utile jusqu'ici est simple : quand le navigateur arrête de voler les raccourcis et de perdre la connexion, coder sur iPad devient enfin naturel.

Vysio est désormais disponible sur l’App Store. Si vous souhaitez l’essayer, [téléchargez gratuitement Vysio sur l’App Store](https://apps.apple.com/app/id6755116840).

Les développeurs sur iPad méritaient mieux. C'est précisément ce que Vysio veut leur offrir.
