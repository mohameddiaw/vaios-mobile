# VAIOS Mobile

**An accessible, private, open-source mobile OS — built with blind and low-vision users, not just for them.**

🇫🇷 [Lire en français](#français)

---

## The problem

Blind and low-vision users depend on accessibility features deeply embedded in proprietary ecosystems — Android/Google and iOS/Apple. This creates a structural injustice:

> **Those who need control over their tools the most are precisely those with the least freedom to leave.**

A sighted user can switch to GrapheneOS and lose convenience. A screen reader user loses independence.

Meanwhile, Google signed a $200M contract with the Pentagon in 2025, deploying Gemini — the same model powering TalkBack's image descriptions — to 3 million military personnel. Research from Trinity College Dublin (Douglas Leith) confirms that even with all settings minimized, a Pixel phone sends data to Google every 4.5 minutes on average.

**Accessibility and privacy should not be a trade-off.**

---

## What is VAIOS Mobile?

VAIOS Mobile is an open-source mobile operating system where accessibility is a **foundation**, not an afterthought.

- Screen reader built into the system core, not added on top
- All AI features (image descriptions, call translation, summaries) run **entirely on-device**
- Zero telemetry by default
- No Google Play Services, no Firebase, no Pentagon contracts
- Built on AOSP + GrapheneOS hardening layer

---

## Current status

**March 2026 — Vision phase.** No code yet. The immediate next step is acquiring a test Pixel device and beginning the base audit (installing GrapheneOS, compiling open-source TalkBack, documenting what works and what breaks).

This is a community project. It cannot exist as a solo effort.

---

## Architecture (target)

| Layer | Component |
|-------|-----------|
| Base OS | AOSP + GrapheneOS hardening |
| Screen reader | Open-source TalkBack fork (Apache 2.0), no Play Services |
| Image descriptions | llama.cpp + SmolVLM2 — fully on-device |
| Call translation | NLLB (Meta) or Opus-MT — on-device |
| Voice synthesis | Coqui TTS or equivalent |
| Messaging | Signal (default) |
| Browser | Firefox + uBlock Origin |
| Target hardware | Google Pixel 6, 7, 8 (GrapheneOS-supported) |

---

## Roadmap

**Phase 1 — Proof of concept**

1. **Base audit** — Install GrapheneOS on test Pixel, compile TalkBack without Play Services, document gaps
2. **Rebuild accessibility layer** — Remove hidden Google dependencies from TalkBack, validate full gesture navigation
3. **Local AI integration** — Integrate llama.cpp + SmolVLM2 as a system-level image description service
4. **Documentation & community** — Publish findings, open issues, reach out to accessibility communities

---

## How to contribute

You don't need to be a kernel developer. All skills are needed:

- **Android / AOSP developers** — system architecture, TalkBack fork, llama.cpp integration
- **ML engineers** — VLM model optimization for mobile, quantization, benchmarks
- **Screen reader users** — testing, feedback, identifying real-world gaps
- **Technical writers** — accessible installation guides
- **Translators** — Arabic, Spanish, Portuguese, other languages
- **Accessibility researchers** — audit, standards, evaluation

👉 See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## Why "VAIOS"?

VAIOS is a long-term vision of an accessible operating system built on open hardware (RISC-V architecture). VAIOS Mobile is the first practical step — starting where people actually are: their smartphones.

---

## License

This project is open source. Code will be released under **Apache 2.0**. Documentation under **CC BY 4.0**.

---

---

## Français

# VAIOS Mobile

**Un OS mobile accessible, privé et open source — construit avec les utilisateurs aveugles et malvoyants, pas seulement pour eux.**

---

## Le problème

Les personnes aveugles et malvoyantes dépendent de fonctions d'accessibilité profondément intégrées à des écosystèmes propriétaires. Cela crée une injustice structurelle :

> **Ceux qui ont le plus besoin de contrôle sur leurs outils sont précisément ceux qui ont le moins de liberté pour en changer.**

Un utilisateur voyant peut basculer vers GrapheneOS et perdre du confort. Un utilisateur de lecteur d'écran perd son autonomie.

En 2025, Google a signé un contrat de 200 millions de dollars avec le Pentagone, déployant Gemini — le même modèle qui alimente les descriptions d'images de TalkBack — à 3 millions de personnels militaires. Des recherches du Trinity College Dublin confirment qu'un Pixel envoie des données à Google toutes les 4,5 minutes en moyenne, même avec tous les paramètres minimisés.

**L'accessibilité et la vie privée ne devraient pas être un compromis.**

---

## Architecture cible

| Couche | Composant |
|--------|-----------|
| OS de base | AOSP + durcissement GrapheneOS |
| Lecteur d'écran | Fork TalkBack open source (Apache 2.0), sans Play Services |
| Descriptions d'images | llama.cpp + SmolVLM2 — entièrement on-device |
| Traduction d'appels | NLLB (Meta) ou Opus-MT — on-device |
| Synthèse vocale | Coqui TTS ou équivalent |
| Messagerie | Signal (par défaut) |
| Navigateur | Firefox + uBlock Origin |
| Matériel cible | Google Pixel 6, 7, 8 |

---

## Statut

**Mars 2026 — Phase de vision.** Pas encore de code. La prochaine étape concrète est l'acquisition d'un Pixel de test et le début de l'audit de base.

---

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour les détails.
