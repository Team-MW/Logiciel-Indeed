# 📄 MetaDX Recrutement - Manuel d'utilisation

Ce logiciel a été conçu pour pallier l'absence d'API Indeed en utilisant une approche de **"Client-Side Extraction"**. Il permet de transformer vos pages de candidatures en fichiers Excel structurés.

---

## 🚀 Fonctionnement en 3 étapes

### 1. Préparation sur Indeed
*   Connectez-vous à votre compte **Indeed Employer**.
*   Allez dans la section **Candidatures** (où vous voyez la liste des candidats).

### 2. Extraction des données
*   Dans l'application MetaDX, cliquez sur le bouton **"Copier Script"** en bas à gauche.
*   Sur votre page Indeed, ouvrez la console de votre navigateur (`F12` sur Windows, `Cmd + Opt + J` sur Mac).
*   Collez le script et appuyez sur **Entrée**.
*   Un message s'affichera confirmant que les données ont été copiées.

### 3. Import et Export Excel
*   Revenez sur MetaDX et cliquez sur **Importer**.
*   Collez le texte (JSON) récupéré et validez.
*   Cliquez sur **Exporter Excel** pour obtenir votre fichier final.

---

## 🛠️ Recommandations pour un fonctionnement optimal

Pour transformer ce prototype en un outil de production robuste, voici les améliorations conseillées :

### 1. Gestion du "Pagination & Scroll"
Actuellement, le script extrait ce qui est visible à l'écran. 
*   **Amélioration :** Ajouter une boucle dans le script qui fait défiler la page automatiquement (`window.scrollTo`) pour charger tous les candidats de la session avant de lancer l'extraction.

### 2. Persistance des données (Base de données)
L'application actuelle utilise la mémoire vive (si vous rafraîchissez, les données non exportées disparaissent).
*   **Recommandation :** Connecter l'application à une base de données comme **Supabase** ou **Firebase**. Cela permettrait de conserver l'historique de tous vos imports et de ne pas importer deux fois le même candidat.

### 3. Téléchargement Automatisé des CV (PDF)
Les CV dans l'Excel sont pour l'instant des liens vers Indeed.
*   **Amélioration :** Utiliser une extension Chrome plus avancée capable de lancer des téléchargements en arrière-plan pour enregistrer les fichiers PDF directement dans un dossier local avec le nom du candidat.

### 4. Automatisation "Sans les mains" (Headless)
Si vous souhaitez ne plus avoir à copier-coller de scripts :
*   **Solution :** Mettre en place un script **Playwright** ou **Puppeteer** sur un serveur avec un service de gestion des cookies/proxies (type *Bright Data* ou *ZenRows*) pour contourner Cloudflare. Cela permettrait une synchronisation automatique tous les matins.

### 5. Nettoyage des données (Data Cleaning)
Les données extraites d'Indeed peuvent être parfois "sales" (numéros au mauvais format, noms en majuscules).
*   **Amélioration :** Ajouter des filtres de nettoyage (regex) dans le code de `App.vue` pour normaliser les emails et les téléphones avant l'export.

---

## 📦 Dépendances Principales
- **Vite/Vue 3** : Moteur de l'interface.
- **XLSX (SheetJS)** : Conversion JSON -> Excel.
- **Lucide Vue** : Bibliothèque d'icônes premium.

---
*Développé avec ⚡ par Antigravity pour MetaDX.*
