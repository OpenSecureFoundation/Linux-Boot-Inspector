Réalisation Complet : Boot Inspector


1. Vision et Contexte
L'administration système sous Linux est souvent intimidante car elle repose sur des commandes textuelles complexes. Boot Inspector  agit comme une couche visuelle intelligente au-dessus de `systemd` pour permettre à quiconque de comprendre pourquoi son ordinateur est lent à démarrer.


2. Structure Logique de l'Application (Architecture)

L'application est organisée en trois couches principales :

A. Le Frontend (L'Interface)
   Technologies : React 19, Tailwind CSS.
   Rôle: C'est ce que vous voyez à l'écran. Il transforme les données brutes en graphiques et tableaux.
   Fichiers clés : `src/app/page.tsx` (structure), `src/components/` (morceaux d'interface).

B. Le Backend (Le Pont)
   Technologie : Next.js Server Actions.
   Rôle : Il fait le lien entre le navigateur et votre ordinateur. Il lance les commandes Linux (`systemd-analyze`) et renvoie le texte au Frontend.
   Fichier clé : `src/app/actions/system.ts`.

C. La Base de Données (La Mémoire)
   Technologie : Google Firestore.
   Rôle : Elle stocke l'historique de vos analyses pour comparer les temps de boot au fil du temps.



3. Préparation du Système Linux (Mode Live)

Pour que l'application lise vos données réelles, votre utilisateur doit avoir le droit de lire les logs système :

1.  Ouvrez un terminal Linux.
2.  Exécutez : `sudo usermod -aG systemd-journal $USER`.
3.  Déconnectez-vous et reconnectez-vous de votre session Linux.
4.  Relancez l'application avec `npm run dev`. Le badge passera au vert : **"Live System Active"**.

---

5. Le Mode Simulation
Si vous n'êtes pas sur Linux, l'application bascule automatiquement en **Mode Simulation**. Elle utilise alors le fichier `src/lib/boot-data.ts` pour afficher des données de démonstration. Cela permet de tester l'ergonomie de l'outil n'importe où.