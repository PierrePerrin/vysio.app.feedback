---
title: "Découvrez Vysio : le navigateur des développeurs sur iPad"
date: "2026-06-21"
updated: "2026-12-27"
description: "Découvrez le navigateur conçu pour les développeurs sur iPad, avec navigation de bureau, omnibar, inspecteur web et espaces de travail distants."
author: "Pierre Perrin"
readTime: "4 min de lecture"
---

> Lire cet article sur le site de Vysio : [vysio.app/fr/blog/introducing-vysio](https://vysio.app/fr/blog/introducing-vysio). Ceci en est une copie.

> **Mise à jour :** Vysio fonctionne désormais aussi sur iPhone, et vos favoris et votre historique se synchronisent entre vos appareils via iCloud.

J'ai longtemps essayé d'utiliser l'iPad comme vraie machine de développement. Le matériel n'était pas le problème : une puce Apple Silicon, un bel écran, un Magic Keyboard et une bonne connexion suffisent largement quand le calcul tourne ailleurs.

Le web contient déjà une grande partie de l'environnement du développeur : documentation, tableaux de bord, outils locaux, serveurs de prévisualisation, GitHub Codespaces et instances `code-server`. Sur iPad, il manquait un navigateur pensé pour ce travail plutôt que pour la simple consultation.

C'est précisément là que **Vysio** intervient.

## Là où Safari bloque

Vous pouvez ouvrir `github.dev` ou l'URL de votre `code-server` dans Safari et retrouver une interface VS Code familière. Le sujet n'est pas le chargement de l'éditeur. Le sujet, c'est ce qui se passe quand vous commencez vraiment à travailler.

### 1. Conflits de raccourcis clavier
Le premier problème, ce sont les réflexes. Vous appuyez sur `Cmd + W` pour fermer un onglet dans VS Code, et Safari ferme l'onglet du navigateur. Vous appuyez sur `Cmd + P` pour ouvrir le sélecteur de fichiers, et Safari affiche la fenêtre d'impression.

Ce ne sont pas des raccourcis secondaires. Ce sont ceux qu'on utilise toute la journée.

### 2. Veille et déconnexions intempestives
Les environnements cloud ont besoin d'une connexion stable. Si l'écran de l'iPad se met en veille pendant une compilation ou une suite de tests, Safari peut perdre la connexion WebSocket. Au réveil, vous attendez la reconnexion au lieu de lire le résultat.

### 3. Stockage des identifiants
Pour piloter vos Codespaces proprement, une application doit conserver des identifiants OAuth GitHub. Le stockage navigateur n'est pas le meilleur endroit pour ça, et il peut être vidé dans certains cas par iOS. Résultat : vous repassez par une connexion GitHub au moment où vous vouliez juste ouvrir votre projet.

---

## Ce que Vysio fait autrement

Vysio est un navigateur natif pour développeurs sur iPad. Il réunit des onglets familiers, une navigation digne d'un ordinateur, une omnibar pour les URL et les commandes, ainsi qu'un inspecteur web intégré. VS Code distant et Codespaces restent au cœur de l'app, sans serveur supplémentaire entre votre appareil et GitHub.

### Naviguer, inspecter et lancer des commandes
Ouvrez documentation, tableaux de bord, serveurs de développement locaux ou n'importe quel site dans des onglets classiques. L'inspecteur web intégré permet d'examiner le DOM, de modifier le CSS en direct, d'utiliser la console et d'analyser le réseau sans quitter Vysio. L'omnibar rassemble navigation et commandes de développement.

### Raccourcis transmis à l'éditeur
Vysio configure sa couche WebKit pour que les raccourcis courants arrivent dans l'espace de travail distant. `Cmd + W`, `Cmd + N`, `Cmd + Shift + P` et `Cmd + P` sont transmis à VS Code au lieu d'être traités comme des commandes de navigateur. Cela vaut dans chaque onglet d'espace de travail : GitHub Codespaces, `code-server`, `vscode.dev` et `github.dev`.

### Pas de mise en veille
Lorsque vous travaillez dans un espace, Vysio empêche l'iPad de se mettre en veille. Vos compilations longues se terminent sans interruption et vos connexions WebSocket restent stables. L'écran toujours allumé fait partie de Vysio Pro.

### Identifiants dans le Trousseau Apple
Vos jetons GitHub sont stockés dans le Trousseau d’accès Apple, protégés par Face ID, Touch ID ou le code de l’iPad. Le serveur de Vysio se contente de finaliser la connexion à GitHub, sans jamais conserver votre jeton ; ensuite, Vysio communique directement avec les API de GitHub depuis votre appareil.

## Des espaces de travail distants quand vous en avez besoin
GitHub Codespaces, les instances `code-server` auto-hébergées, `vscode.dev` et `github.dev` côtoient vos onglets web habituels, sans accaparer toute l'application. Ouvrez un espace pour coder, inspectez la page produite, puis organisez vos onglets et fenêtres avec Stage Manager ou un écran externe.

---

## Essayer Vysio

Vysio est désormais disponible sur l’App Store. Si vous voulez essayer un navigateur pensé pour les développeurs sur iPad, [téléchargez Vysio](https://apps.apple.com/app/id6755116840) sur iPhone ou iPad.
