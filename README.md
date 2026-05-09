# 🛡️ IA éthique et cyberprotection

> **Comment utiliser le NLP pour détecter, contrer les arnaques et sécuriser sa vie en ligne**

Atelier présenté au **Build with AI · Yamoussoukro 2026** — Université Internationale de Yamoussoukro, le 9 mai 2026.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/build-with-ai-yamoussoukro/blob/main/notebook/atelier_nlp_arnaques.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Built with Gemini](https://img.shields.io/badge/Built%20with-Gemini%202.5-06B6D4)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![GDG](https://img.shields.io/badge/GDG-Yamoussoukro-4285F4)

---

## 📖 De quoi ça parle ?

Cet atelier de 45 minutes montre comment utiliser les **Large Language Models** (Gemini) et les **APIs Google** (Safe Browsing) pour construire un détecteur d'arnaques par SMS, email ou message — avec un focus particulier sur les **fraudes Mobile Money** en Afrique de l'Ouest.

Trois démos progressives :

1. **🎯 Détecteur sémantique** — Gemini analyse un message et retourne un JSON structuré avec score d'arnaque, leviers psychologiques et conseils utilisateur.
2. **🌐 Vérification d'URL** — Google Safe Browsing API pour valider les liens contre une base de millions d'URLs malveillantes.
3. **⚖️ Gemini vs Gemini** — Le dilemme éthique : on demande à Gemini de générer une arnaque crédible, puis on lui demande de la détecter.

L'atelier insiste aussi sur le cadre **éthique** (faux positifs vs faux négatifs, biais culturels et linguistiques, course aux armements) et propose une **checklist actionnable** pour sécuriser sa vie en ligne dès ce soir.

---

## 🚀 Lancer la démo

### Option 1 — Google Colab (recommandé)

1. Cliquez sur le badge **Open In Colab** ci-dessus
2. Créez deux clés API gratuites :
   - **Gemini** : https://aistudio.google.com/apikey
   - **Safe Browsing** : https://console.cloud.google.com/apis/library/safebrowsing.googleapis.com
3. Dans Colab, ouvrez le panneau **Secrets** (icône clé 🔑 dans la barre latérale) et ajoutez :
   - `GEMINI_API_KEY` → votre clé Gemini
   - `SAFE_BROWSING_API_KEY` → votre clé Safe Browsing
4. Exécutez les cellules dans l'ordre

### Option 2 — En local

```bash
git clone https://github.com/USERNAME/build-with-ai-yamoussoukro.git
cd build-with-ai-yamoussoukro
pip install google-genai requests
jupyter notebook notebook/atelier_nlp_arnaques.ipynb
```

Vous devrez exporter vos clés en variables d'environnement et adapter le code (le notebook utilise `google.colab.userdata` par défaut).

---

## 📂 Structure du repo

```
.
├── README.md
├── LICENSE
├── .gitignore
├── notebook/
│   └── atelier_nlp_arnaques.ipynb
├── slides/
│   └── atelier_build_with_ai_yamoussoukro.pptx
└── assets/
```

---

## 🛠️ Stack technique

| Outil | Usage | Coût |
|---|---|---|
| [Gemini API](https://ai.google.dev) | Analyse sémantique + leviers psychologiques | Gratuit (tier free) |
| [Safe Browsing API](https://developers.google.com/safe-browsing) | Vérification d'URLs malveillantes | Gratuit |
| [Google Colab](https://colab.research.google.com) | Environnement d'exécution | Gratuit |
| Python 3.10+ | Langage | Gratuit |

---

## 🧠 Ce qu'on apprend

- Utiliser Gemini comme **classifieur zero-shot** sans entraîner de modèle
- Forcer une **sortie JSON structurée** pour intégrer un LLM dans une vraie app
- Combiner **NLP** (intention) + **APIs factuelles** (Safe Browsing) en défense en profondeur
- Détecter les **leviers de manipulation psychologique** dans un message (peur, urgence, autorité, appât du gain, culpabilité)
- Comprendre les **limites éthiques** : biais linguistiques, faux positifs, course aux armements

---

## ⚠️ Sécurité Mobile Money — règles essentielles

Valables pour Orange Money, MTN MoMo, Wave et tous les services similaires :

- ❌ **Ne JAMAIS partager son code secret** — aucun agent légitime ne le demandera
- ❌ **Ne jamais cliquer sur un lien reçu par SMS** prétendant venir de votre opérateur
- ✅ **Toujours vérifier votre solde** avant et après une opération
- ✅ **Signaler une arnaque** au **1010** (PLCC en Côte d'Ivoire)

---

## 📚 Ressources complémentaires

- **PLCC Côte d'Ivoire** — Plateforme de Lutte Contre la Cybercriminalité (composer le **1010**)
- [ARTCI](https://www.artci.ci) — Autorité de régulation des télécommunications
- [Have I Been Pwned](https://haveibeenpwned.com) — Vérifier si vos emails ont fuité
- [Google AI Studio](https://aistudio.google.com) — Prototyper avec Gemini sans installer

---

## 📜 Licence

Ce projet est distribué sous licence [MIT](LICENSE) — vous pouvez librement l'utiliser, le modifier, le partager, y compris pour des projets commerciaux. Une simple mention de l'auteur suffit.

---

## 👤 Auteur

**Elvis AMANI** — Developer Full Stack · Chef de Projet · Architect Solutions · Scrum Master

🔗 [LinkedIn](https://www.linkedin.com/in/georges-elvis-amani/)

---

## 🙏 Remerciements

Merci à **GDG Yamoussoukro** pour l'invitation et à l'**Université Internationale de Yamoussoukro** pour l'accueil.