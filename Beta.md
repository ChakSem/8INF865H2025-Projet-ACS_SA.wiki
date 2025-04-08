# **1. Rapport d'avancement**

*Ce qui a été réalisé :*

- Création de l’écran principal avec navigation entre les différentes phases du jeu.
- Intégration des fonctionnalités de musique (intro, salon, jeu, victoire).
- Développement du MusicPlayerManager pour centraliser la gestion de la musique.
- Système de sélection et d’affichage du mot secret par joueur.
- Création de la configuration de la partie (nombre de joueurs, rôle aléatoire, etc.).
- Création des joueurs avec saisie du nom, ajout de l'avatar, et attribution automatique des mots secrets.
- Mise en place d’un système de vote pour éliminer les joueurs.
- Page d’annonce des gagnants selon le résultat de la partie.
- Implémentation d’une logique de reset partiel du jeu avec DataStore.
- Composants UI (Dialogues, boutons, transitions, icônes...).
- Implémentation du thème sombre dans toutes les pages du jeu.
- Implémentation des paramètre de changement de thème (sombre/clair), et de coupure du son.

*Ce qu’il reste à faire :*

- Corriger quelques transitions visuelles.
- Utilisation de Firebase Firestore.
- Ajouter des tests.
- Faire une passe finale sur l’UX/UI et la cohérence visuelle.
- Déploiement de l'application.
- Régler quelques détails concernant la logique du jeu : 

  - Quand on relance l'appli et que la partie et terminée, on ne demande pas de continuer la partie.
  - Si dans la partie il reste 1 titulaire et 1 remplaçant/footix -> les titulaires perdent et le remplaçant/footix gagne.
  - Faire l'ordre de passage des joueurs.

# **2. Changements de direction apportés**

À ce stade du projet, nous sommes restés fidèles à notre concept initial. Aucune modification majeure ou mineure n'a été apportée.

