### Salut, je suis Olivier 👋

Électricien de métier, je construis **Abalassembly** sur mon temps libre — un jeu de stratégie Abalone complet, dans un seul fichier HTML, sans dépendance, sans serveur.

<p align="center">
  <img src="https://raw.githubusercontent.com/ocj94/Abalassembly/main/og-image.png" width="700" alt="Abalassembly">
</p>

### 🎮 [Jouer maintenant → ocj94.github.io/Abalassembly](https://ocj94.github.io/Abalassembly/)

**Ce que contient le jeu :**
- IA locale (moteur alpha-bêta + PVS, dans un Web Worker — l'interface ne gèle jamais)
- 80 puzzles minés dans de vraies parties, tournoi mensuel, académie
- Bibliothèque de **4 480 parties réelles** rejouables coup par coup
- Détection de plateau physique par photo + enregistreur de parties réelles
- Labo d'auto-amélioration du moteur (tests SPRT/SPSA façon Fishtest), avec une variante **distribuée** entre plusieurs joueurs, vérifiée côté serveur contre la triche
- Vue 3D, tournoi avec pendule réelle, PWA installable

**Sous le capot :**
- 🕹️ [`Abalassembly`](https://github.com/ocj94/Abalassembly) — le jeu, un seul fichier `index.html`, compressé (~2,5 Mo), zéro dépendance
- 🔧 [`abalassembly-api`](https://github.com/ocj94/abalassembly-api) — backend RGPD-ready (Fastify · PostgreSQL · Redis), construit et testé (48/48, CI verte), volontairement **dormant** tant que je n'ai pas d'hébergeur choisi

Toujours preneur d'échanges avec d'autres développeurs qui travaillent sur Abalone — n'hésitez pas à ouvrir une issue ou une discussion.
