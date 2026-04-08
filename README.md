# Conception et mise en œuvre de Linux Boot Inspector, un outil d’analyse du démarrage d’un distribution Linux: cas de Manjaro

# Objectifs:

1. Comprendre les étapes du boot 

2. Analyser les évènements du boot

3. Détecter les problèmes de démarrage (services lents, erreurs).

4. Étudier le temps de boot global et par service


# Fonctionnalités attendues
Développer un outil avec interface graphique qui visualise de façon détaillée chaque phase du boot.



# Dossier de Réalisation : Boot Inspector

Ce document explique la conception et la réalisation de l'application **Boot Inspector**, un outil de diagnostic visuel pour le démarrage des systèmes Linux.

## 1. Contexte du Projet
Lorsqu'un ordinateur sous Linux démarre, des centaines de processus s'activent en arrière-plan via un gestionnaire appelé `systemd`. Pour un utilisateur classique ou même un amateur éclairé, comprendre pourquoi un démarrage est lent est difficile car les informations sont cachées dans des lignes de texte complexes dans le terminal (via des commandes comme `journalctl`).

**Le problème :** Les outils de diagnostic natifs sont textuels, austères et difficiles à interpréter rapidement.

## 2. La Solution Proposée
**Boot Inspector** transforme ces données textuelles brutes en un tableau de bord visuel et interactif. L'application permet de :
1. **Visualiser les phases** : Voir combien de temps prend le "Cœur" (Kernel) du système par rapport aux applications (Userspace).
2. **Identifier les coupables** : Lister les services qui ralentissent le plus le démarrage (Analyse "Blame").
3. **Consulter les logs** : Lire les messages d'erreur du système avec des codes couleurs clairs.

## 3. Outils Utilisés

### Matériel (Hardware)
*   **Un ordinateur sous Linux** : L'application est conçue pour les distributions utilisant `systemd` (Ubuntu, Debian, Fedora, Arch, Manjaro, etc.).
*   **Processeur & Mémoire** : N'importe quel ordinateur moderne capable de faire tourner Node.js.

### Logiciel (Software Stack)
*   **Next.js (Framework)** : La structure principale de l'application. Il permet de créer à la fois l'interface (ce que vous voyez) et le serveur (ce qui parle à Linux).
*   **React (Bibliothèque UI)** : Utilisé pour créer les composants interactifs (boutons, graphiques, tableaux).
*   **Tailwind CSS (Style)** : Permet de créer un design moderne et "propre" sans écrire de fichiers CSS complexes.
*   **ShadCN UI** : Une collection de composants de haute qualité (cartes, dialogues, boutons) pour une apparence professionnelle.
*   **Lucide React** : Pour les icônes illustrant les différentes fonctions.

## 4. Fonctionnement Technique (Le "Pont")

L'application fonctionne comme un traducteur entre vous et votre système Linux.

### Le mécanisme "Server Action"
Dans le fichier `src/app/actions/system.ts`, nous utilisons une fonctionnalité de Next.js appelée **Server Actions**. Voici ce qui se passe quand vous cliquez sur "Démarrer l'analyse" :

1.  **Requête** : Le navigateur envoie une demande au serveur local de l'application.
2.  **Exécution** : Le serveur utilise une commande Node.js nommée `exec`. C'est comme si l'application ouvrait un terminal invisible et tapait `systemd-analyze`.
3.  **Capture** : Le serveur récupère le texte renvoyé par le terminal.
4.  **Traduction** : Le texte brut est envoyé à l'interface React.
5.  **Affichage** : L'interface transforme ce texte en graphiques et en badges colorés.

## 5. Guide pour l'Amateur (Exécution en local)

### Préparation
1.  Ouvrez votre terminal Linux.
2.  Vérifiez que vous avez Node.js installé : `node -v`.
3.  Téléchargez le code de l'application dans un dossier.

### Installation
Tapez ces commandes dans l'ordre :

bash
# Entrer dans le dossier
cd boot-inspector

# Installer les outils nécessaires pour l'éxécution de l'application
npm install

# Lancer l'application
npm run dev

### Utilisation
Ouvrez votre navigateur sur `http://localhost:3000`. 
*   **Accueil** : Cliquez sur "Commencer".
*   **Tableau de bord** : Explorez les graphiques.
*   **Export** : Utilisez le bouton PDF pour générer un rapport imprimable.

*Note : Cette application ne modifie jamais votre système, elle ne fait que lire les informations de démarrage pour vous aider à les comprendre.*
