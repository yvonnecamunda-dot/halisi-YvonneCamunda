# 🚀 HALISI Finance - Prototype Mobile & Intégration API

Prototype d'application développé dans le cadre du **Hackathon Finance de Bukavu**. Ce projet met en œuvre un parcours utilisateur sécurisé combinant une authentification biométrique faciale et une évaluation indicative du risque de crédit pour le développement de petites entreprises[cite: 1].

---

## 📋 Table des matières
- [Aperçu du parcours](#-aperçu-du-parcours)
- [Architecture des API](#-architecture-des-api)
- [Spécifications techniques & Prérequis](#-spécifications-techniques--prérequis)
- [Gestion des erreurs](#-gestion-des-erreurs)
- [Tests et validation](#-tests-et-validation)
- [Sécurité et bonnes pratiques](#-sécurité-et-bonnes-pratiques)

---

## 📱 Aperçu du parcours

Le parcours utilisateur géré par l'application comprend trois étapes principales :
1. **Inscription biométrique :** Recueil du consentement, capture d'un visage de face et enregistrement. L'identifiant (`identifier`) et la signature (`signature`) retournés sont conservés de manière sécurisée[cite: 1, 2]. Ici dans ce cadre l'identification est faite à travers la selection d'une image dans les dossiers personnelles.
2. **Vérification biométrique :** Lors d'une demande ultérieure (ex. demande de prêt), une nouvelle capture faciale est effectuée et comparée aux références enregistrées (`match: true` requis pour poursuivre)[cite: 1, 3]. Une nouvelle photo est telechargée et comparée à la première pour confirmer l'accès.
3. **Évaluation du risque de crédit :** Collecte des données financières (revenu annuel, montant du prêt en USD) et des réponses au questionnaire standardisé (q001 à q010) pour obtenir un niveau de risque indicatif (`riskLevel`) et un taux d'intérêt estimé[cite: 1, 4, 6].

---

## 🔌 Architecture des API

L'application communique avec l'API de base : `https://api.halisi.ai/v1`

| Endpoint | Méthode | Description |
| :--- | :---: | :--- |
| `/biometric-enrollment` | `POST` | Crée une référence biométrique à partr d'une image telechargée sous format  JPEG encodée en Base64. |
| `/biometric-verification` | `POST` | Vérifie une nouvelle image par rapport à l'identifiant et à la signature enregistrés. |
| `/credit-risk-assessment` | `POST` | Évalue le risque de crédit pour une petite entreprise (produit *Small Business Growth*)[cite: 1, 4]. |

---

## ⚙️ Spécifications techniques & Prérequis

- **Format des images :** JPEG uniquement (`.jpg` ou `.jpeg`), encodage Base64 standard sans sauts de ligne (maximum 8 millions de caractères / ~6 Mo, et au plus 16 millions de pixels)[cite: 1]. Cadrage recommandé carré (~480x480 ou 640x640 pixels, < 1 Mo)[cite: 1].
- **Authentification :** Chaque requête HTTP nécessite les en-têtes suivants[cite: 1, 2] :
  ```json
  {
    "Content-Type": "application/json",
    "Ocp-Apim-Subscription-Key": "VOTRE_CLE_D_ABONNEMENT"
  }
