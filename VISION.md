# Document de Vision — VAIOS Mobile v0.1

*Mars 2026*

---

## 1. Contexte et problème

### 1.1 Une tension structurelle non résolue

Les personnes en situation de handicap visuel dépendent aujourd'hui de technologies d'accessibilité profondément intégrées à des écosystèmes propriétaires — principalement Android/Google et iOS/Apple. Cette dépendance crée une tension fondamentale : ceux qui ont le plus besoin de contrôle sur leurs outils sont précisément ceux qui ont le moins de marge de manœuvre pour s'en extraire.

Un utilisateur voyant peut basculer vers une ROM alternative (GrapheneOS, CalyxOS) et retrouver un environnement fonctionnel avec des apps open source. Un utilisateur de lecteur d'écran perd, dans la même manœuvre, des fonctions essentielles à son autonomie quotidienne : descriptions d'images, traduction d'appels, lecture de l'interface.

### 1.2 Le problème des contrats militaires

En décembre 2025, le Pentagone a lancé GenAI.mil, une plateforme IA déployée à 3 millions de personnels militaires, avec Google Gemini comme modèle inaugural. Google a supprimé son interdiction interne sur l'IA pour les armes et la surveillance en février 2025.

Ce contexte pose un problème éthique concret pour les utilisateurs de TalkBack : la fonction de description d'images détaillées ("Ask Gemini", "Describe image") envoie des captures d'écran aux serveurs de Google, dont le modèle est désormais intégré à une infrastructure militaire.

### 1.3 La télémétrie incompressible

La recherche académique (Douglas Leith, Trinity College Dublin) a établi que même configuré de façon minimale et inactif, un Pixel Android envoie des données à Google en moyenne toutes les 4,5 minutes — IMEI, numéro de série, identifiants SIM — sans possibilité de désactivation complète. Ces envois sont considérés par Google comme "essentiels" et persistent même après désactivation des options de diagnostic.

---

## 2. Vision du projet

VAIOS Mobile est un système d'exploitation mobile open source conçu avec l'accessibilité comme fondation architecturale, et non comme couche ajoutée. Il vise à offrir aux personnes aveugles et malvoyantes un environnement mobile qui respecte leur vie privée sans sacrifier leur autonomie.

### 2.1 Principes fondateurs

- **Accessibilité native** : le lecteur d'écran n'est pas une application tierce mais un composant du système.
- **Zéro télémétrie par défaut** : aucune donnée ne quitte l'appareil sans consentement explicite.
- **IA locale uniquement** : toutes les fonctions IA (descriptions d'images, synthèse vocale, traduction) tournent on-device.
- **Open source intégral** : chaque composant est auditable, modifiable et redistribuable.
- **Communauté inclusive** : le projet est développé avec et par des utilisateurs de lecteurs d'écran.

### 2.2 Ce que VAIOS Mobile n'est pas

- Ce n'est pas un produit commercial.
- Ce n'est pas une copie de GrapheneOS avec TalkBack rajouté par-dessus.
- Ce n'est pas un projet solo — il ne peut exister que comme contribution communautaire.

---

## 3. Architecture cible

### 3.1 Base système

- **AOSP** comme fondation — base éprouvée, compatible avec le matériel existant.
- **Couche de durcissement** inspirée de GrapheneOS : isolation des processus, absence de Play Services, suppression de la télémétrie système.
- **Cible matérielle initiale** : Google Pixel 6, 7, 8 — support GrapheneOS existant, bootloader déverrouillable.

### 3.2 Couche accessibilité

- **Lecteur d'écran open source** — fork de TalkBack (Apache 2.0) recompilé sans dépendances Google Play Services.
- **API d'accessibilité préservées** — compatibilité avec les applications Android existantes.
- **Navigation gestuelle intégrale** — gestes TalkBack, braille, commandes vocales.
- **Libellés de boutons personnalisés** — stockage local, exportables/importables.

### 3.3 Couche IA locale

- **Moteur d'inférence** : llama.cpp — framework open source optimisé ARM, support Android natif depuis décembre 2025.
- **Description d'images** : SmolVLM2 (HuggingFace) — modèle Vision-Language léger, open source.
- **Synthèse vocale** : Coqui TTS — voix naturelles sans cloud.
- **Traduction d'appels** : NLLB (Meta) ou Opus-MT — on-device, langues principales couvertes.
- **Résumés de contenu** : Phi-3 Mini ou Gemma 3 1B pour résumés de pages web et documents.

### 3.4 Applications de base

- **Téléphone** : fork open source sans Firebase Analytics.
- **Messages** : Signal comme application par défaut.
- **Navigateur** : Firefox avec uBlock Origin.
- **Clavier** : AnySoftKeyboard (open source, accessible).
- **Fichiers** : Material Files.

---

## 4. Roadmap — Phase 1 (Preuve de concept)

### Étape 1 — Audit de base (1-2 mois)

1. Installer GrapheneOS sur un Pixel de test (Pixel 6 ou 7).
2. Compiler et installer TalkBack open source depuis GitHub sans Play Services.
3. Documenter précisément les fonctions qui fonctionnent, celles qui manquent, les erreurs.
4. Identifier les dépendances cachées de TalkBack vers les services Google.

### Étape 2 — Reconstruction de la couche accessibilité (2-4 mois)

1. Supprimer ou remplacer les appels aux services Google dans TalkBack.
2. Valider la navigation gestuelle complète, les libellés personnalisés, la lecture d'interface.
3. Tests avec retour d'expérience communautaire.

### Étape 3 — Intégration IA locale (3-6 mois)

1. Intégrer llama.cpp + SmolVLM2 comme service système de description d'images.
2. Brancher ce service directement à l'API AccessibilityService d'Android.
3. Optimiser pour un délai inférieur à 3 secondes sur Pixel 6.
4. Intégrer un modèle de traduction léger pour les appels.

### Étape 4 — Documentation et communauté (continu)

1. Documenter chaque solution en français et en anglais.
2. Ouvrir un dépôt GitHub public avec roadmap et issues accessibles.
3. Contacter les communautés d'accessibilité existantes (AccessibleAndroid, AVH, NFB).
4. Rapport d'avancement mensuel.

---

## 5. Défis identifiés

### Défis techniques

- Les Play Services sont profondément intégrés à Android — certaines dépendances de TalkBack peuvent être difficiles à isoler.
- Les modèles VLM légers ont des performances encore inférieures à Gemini Flash pour les descriptions complexes.
- La traduction d'appels en temps réel requiert une faible latence — un défi pour les modèles on-device.

### Défis humains

- Le projet nécessite des contributeurs techniques ET des utilisateurs de lecteurs d'écran pour les tests.
- La maintenance à long terme d'un fork AOSP est un travail considérable.
- La documentation doit elle-même être accessible — un paradoxe à ne pas négliger.

---

## 6. Lien avec VAIOS

VAIOS est une vision à long terme d'un OS accessible construit sur architecture RISC-V open source. VAIOS Mobile en est la première étape pratique — en commençant là où se trouve la population aujourd'hui : sur smartphone.

---

*"La vie privée n'est pas un luxe — c'est un droit. L'accessibilité non plus."*
