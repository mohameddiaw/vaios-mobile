# Roadmap — VAIOS Mobile

*Dernière mise à jour : Mars 2026*

---

## Phase 1 — Preuve de concept

**Objectif** : prouver que les fonctions essentielles d'accessibilité peuvent fonctionner sur un Pixel sans aucune dépendance Google, avec une IA de description d'images entièrement locale.

---

### ✳️ Étape 1 — Audit de base
**Durée estimée** : 1-2 mois  
**Statut** : 🔲 À démarrer

- [ ] Acquérir un Pixel 6 ou 7 de test
- [ ] Installer GrapheneOS
- [ ] Compiler TalkBack open source (GitHub) sans Play Services
- [ ] Documenter les fonctions qui marchent
- [ ] Documenter les fonctions manquantes ou cassées
- [ ] Identifier les dépendances cachées vers les services Google

---

### Étape 2 — Reconstruction de la couche accessibilité
**Durée estimée** : 2-4 mois  
**Statut** : 🔲 Non démarré

- [ ] Supprimer ou remplacer les appels Play Services dans TalkBack
- [ ] Valider la navigation gestuelle complète
- [ ] Valider les libellés de boutons personnalisés
- [ ] Valider la lecture d'interface dans les apps courantes (Signal, Firefox, F-Droid)
- [ ] Premier test utilisateur avec retour d'expérience réel

---

### Étape 3 — Intégration IA locale
**Durée estimée** : 3-6 mois  
**Statut** : 🔲 Non démarré

- [ ] Intégrer llama.cpp sur Android
- [ ] Intégrer SmolVLM2 pour la description d'images
- [ ] Brancher le service à l'AccessibilityService Android
- [ ] Mesurer les performances (latence cible : < 3 secondes sur Pixel 6)
- [ ] Intégrer un modèle de traduction (NLLB ou Opus-MT)
- [ ] Tests de qualité des descriptions vs Gemini Flash

---

### Étape 4 — Documentation et communauté
**Statut** : 🟡 En cours (ce dépôt)

- [x] Document de vision initial
- [x] README bilingue (FR/EN)
- [x] CONTRIBUTING.md
- [ ] Premier rapport d'avancement
- [ ] Contact avec communautés AccessibleAndroid, AVH, NFB
- [ ] Page wiki avec guides d'installation

---

## Phase 2 — Distribution (à définir)

La phase 2 sera définie à l'issue de la phase 1. Elle portera sur la distribution d'une image installable, la compatibilité élargie avec d'autres appareils, et l'intégration de contributions communautaires.

---

## Versions matérielles cibles

| Appareil | Support GrapheneOS | Priorité |
|----------|--------------------|----------|
| Pixel 6 | ✅ Oui | 🟡 Phase 1 |
| Pixel 7 | ✅ Oui | 🟡 Phase 1 |
| Pixel 8 | ✅ Oui | 🔵 Phase 2 |
| Pixel 9 / 10 | ✅ Oui | 🔵 Phase 2 |
