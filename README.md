# 📖 DysLire – Lecture facile pour tous

> Application web d'aide à la lecture pour les élèves dys (dyslexie, dysorthographie, etc.)

**Imaginé par Nicolas Maître · 2026 — Codé par Claude.ai**

---

## 🎯 Présentation

DysLire est une application web conçue pour faciliter la lecture des élèves présentant des troubles dys. Elle fonctionne directement dans le navigateur, sans installation, et est utilisable sur **PC, tablette et mobile**.

Elle permet d'importer un texte, de l'adapter visuellement (police, taille, contrastes, espacement), de colorier les syllabes et de le faire lire à voix haute.

---

## ✨ Fonctionnalités

### 🔤 Personnalisation de la police
- 5 polices disponibles : **Nunito** (défaut), **OpenDyslexic**, Georgia, Courier New, Arial
- La police **OpenDyslexic** est spécialement conçue pour les personnes dyslexiques

### 📏 Réglages typographiques
- Taille du texte (14px à 36px)
- Interligne (espacement entre les lignes)
- Espacement entre les lettres
- Espacement entre les mots

### 🎨 Thèmes de contraste
8 thèmes prédéfinis adaptés aux différentes sensibilités visuelles :
- Crème, Blanc, Vert doux, Jaune, Bleu clair, Nuit, Noir/Blanc fort, Contraste fort

### 🔵🔴 Coloriage des syllabes
- Découpage automatique des mots en syllabes (règles du français)
- Alternance de deux couleurs personnalisables (bleu/rouge par défaut)
- Activation et désactivation en un clic
- Les couleurs sont conservées à l'export

### 🔊 Lecture audio (synthèse vocale)
- Lecture du texte à voix haute en français
- Contrôles : Lecture ▶ · Pause ⏸ · Arrêt ⏹
- Vitesse de lecture ajustable (×0.5 à ×2.0)
- Surlignage en temps réel du mot prononcé
- Lecture de la sélection uniquement

### 👁️ Aides visuelles
- **Règle de lecture** : ligne guide qui suit le curseur de la souris pour ne pas perdre sa place
- **Surlignage du mot lu** : mise en évidence du mot en cours de lecture
- **Mode largeur réduite** : limite la largeur du texte pour réduire les sauts de ligne

### 🌙 Mode sombre
Bascule entre thème clair et thème sombre pour réduire la fatigue oculaire.

---

## 📂 Import de fichiers

| Format | Prise en charge |
|--------|----------------|
| `.txt` | ✅ Texte brut |
| `.docx` | ✅ Word (extraction du texte) |
| `.pdf` | ✅ PDF natif (avec texte sélectionnable) |

> ⚠️ Les PDF scannés (images) ne sont pas supportés car ils ne contiennent pas de texte extractible.

**Méthodes d'import disponibles :**
- Glisser-déposer le fichier dans la fenêtre d'import
- Bouton "Parcourir" pour sélectionner un fichier
- Copier-coller du texte directement

---

## 💾 Export de fichiers

| Format | Contenu exporté |
|--------|----------------|
| `.txt` | Texte brut |
| `.docx` | Texte Word avec couleurs de syllabes, police et interligne |
| `.pdf` | Document PDF avec couleurs de syllabes, prêt à imprimer |

---

## ⌨️ Raccourcis clavier

| Touche | Action |
|--------|--------|
| `Espace` | Lancer / Mettre en pause la lecture |
| `Échap` | Arrêter la lecture / Fermer les fenêtres |

---

## 🚀 Utilisation

L'application est un **fichier HTML unique** (`dys-reader.html`). Il suffit de :

1. Ouvrir le fichier `dys-reader.html` dans un navigateur web (Chrome, Firefox, Edge, Safari)
2. Aucune installation requise
3. Aucune connexion internet requise pour les fonctions de base

> 💡 Une connexion internet est nécessaire au premier chargement pour télécharger les polices et les bibliothèques externes (mammoth, jsPDF, PDF.js, docx).

---

## 🌐 Compatibilité

| Plateforme | Support |
|------------|---------|
| PC (Windows, Mac, Linux) | ✅ Complet |
| Tablette (iPad, Android) | ✅ Complet |
| Mobile (smartphone) | ✅ Interface adaptée |
| Chrome | ✅ Recommandé |
| Firefox | ✅ |
| Edge | ✅ |
| Safari | ✅ (synthèse vocale française selon la langue système) |

---

## 📦 Technologies utilisées

| Bibliothèque | Version | Rôle |
|---|---|---|
| [Mammoth.js](https://github.com/mwilliamson/mammoth.js) | 1.6.0 | Import fichiers `.docx` |
| [PDF.js](https://mozilla.github.io/pdf.js/) | 3.11 | Import fichiers `.pdf` |
| [docx](https://docx.js.org/) | 8.5.0 | Export `.docx` |
| [jsPDF](https://parall.ax/products/jspdf) | 2.5.1 | Export `.pdf` |
| [Nunito / Quicksand](https://fonts.google.com/) | — | Polices d'affichage |
| [OpenDyslexic](https://opendyslexic.org/) | 0.91 | Police pour dyslexiques |
| Web Speech API | — | Synthèse vocale (natif navigateur) |

Toutes les bibliothèques sont chargées depuis des CDN publics. Aucun serveur backend n'est nécessaire.

---

## 📁 Structure du projet

```
dyslire/
└── dys-reader.html     ← Application complète (fichier unique autonome)
└── README.md           ← Ce fichier
```

---

## 🔮 Améliorations possibles

- Support de l'OCR pour les PDF scannés
- Sauvegarde des préférences utilisateur (localStorage)
- Support de fichiers `.epub`
- Mode "karaoké" avec défilement automatique
- Ajout de la police Luciole (conçue pour les malvoyants)
- Traduction de l'interface (EN, ES…)

---

## 📄 Licence

Projet éducatif à but non lucratif.
Libre d'utilisation dans un cadre scolaire ou personnel.

---

*💡 Imaginé par **Nicolas Maître** · 2026 — Codé par **Claude.ai***
