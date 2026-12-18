# Inscriptions universitaires automatisées avec n8n et Gemini

Workflow n8n qui reçoit les dossiers d'inscription par e-mail, lit et classe les pièces jointes avec l'IA (Google Gemini), vérifie que le dossier est complet et cohérent, l'enregistre dans Google Sheets et répond automatiquement à l'étudiant.

**Auteur : may jomni · **Établissement :ENSTAB · **Année :2026

---

## Problématique

Le secrétariat reçoit chaque période d'inscription de nombreux e-mails avec des pièces jointes (CIN, relevé de notes, photo, attestation). Le traitement manuel pose plusieurs problèmes :

- il est long et répétitif ;
- des pièces manquantes ou hors sujet passent inaperçues ;
- les étudiants attendent plusieurs jours avant de savoir que leur dossier est incomplet ;
- les erreurs de saisie (nom différent d'un document à l'autre) sont difficiles à repérer.

## Solution

Un workflow n8n qui automatise tout le tri :

1. Détecte les nouveaux e-mails dont l'objet contient « Inscription ».
2. Sépare les pièces jointes et aiguille les images et les PDF vers le bon nœud Gemini.
3. Classe chaque pièce (`CIN`, `releve_notes`, `photo`, `attestation`, `autre`) et en extrait le nom.
4. Vérifie la présence des 4 pièces obligatoires et la cohérence des noms.
5. Enregistre le dossier dans Google Sheets.
6. Envoie un e-mail adapté : dossier complet, pièces manquantes, ou alerte au secrétariat.

## Architecture

```mermaid
flowchart LR
    A["Gmail Trigger"] --> B["Code : séparer les pièces jointes"]
    B --> C{"If : image ?"}
    C -- "true" --> D["Gemini : Analyze an image"]
    C -- "false" --> E["Gemini : Analyze document"]
    D --> F["Merge"]
    E --> F
    F --> G["Code : JSON propre"]
    G --> H["Code : contrôleur"]
    H --> I["Google Sheets : Append row"]
    I --> J["Basic LLM Chain : Rédiger réponse"]
    J --> K{"If1 : Complet ?"}
    K -- "true" --> L["Mail dossier complet"]
    K -- "false" --> M{"If2 : À vérifier ?"}
    M -- "true" --> N["Mail à vérifier (secrétariat)"]
    M -- "false" --> O["Mail pièces manquantes"]
```

| Nœud | Rôle |
|---|---|
| Gmail Trigger | Surveille la boîte et récupère les e-mails dont l'objet contient « Inscription ». |
| Code in JavaScript | Crée un item par pièce jointe. |
| If | Aiguille les images (`image/`) et les PDF. |
| Analyze an image / Analyze document | Gemini classe la pièce et extrait nom, numéro et date. |
| Merge + Code in JavaScript1 | Réunit les branches et transforme la réponse en JSON propre. |
| Code in JavaScript2 | Contrôleur : pièces manquantes, cohérence des noms, statut. |
| Append row in sheet | Enregistre le dossier dans Google Sheets. |
| Rédiger réponse | Gemini rédige l'e-mail destiné à l'étudiant (français ou arabe). |
| If1 / If2 | Séparent Complet, À vérifier et Incomplet. |
| Gmail (3 nœuds) | Envoient la réponse à l'étudiant ou l'alerte au secrétariat. |

### Choix d'architecture

L'IA **lit** les documents et **rédige** les réponses, mais la décision métier (Complet, Incomplet, À vérifier) reste **déterministe**, dans le code JavaScript. Le résultat est donc prévisible et vérifiable.

## Règles métier

- **Pièces obligatoires :** `CIN`, `releve_notes`, `photo`, `attestation`.
- **Statut `Incomplet` :** au moins une pièce obligatoire manque.
- **Statut `À vérifier` :** les 4 pièces sont présentes, mais les noms lus sur la CIN, le relevé et l'attestation diffèrent (comparaison sans accents ni majuscules, ordre des mots ignoré).
- **Statut `Complet` :** les 4 pièces sont présentes et les noms sont cohérents.
- Un document hors sujet est classé `autre` et ne compte pas.

## Installation

1. **Prérequis :** une instance n8n, une clé API Google Gemini, un compte Gmail et un compte Google Sheets.
2. **Google Sheet :** crée un fichier `Inscriptions` avec un onglet `Dossiers` et ces colonnes en ligne 1 :
   `nom | email | date | statut | pieces_trouvees | pieces_manquantes`
3. **Import :** dans n8n, menu **...** → **Import from file**, puis choisis `workflow/inscriptions-universitaires.json`.
4. **Credentials :** reconnecte Gmail, Google Sheets et Google Gemini (Gemini 3.5 Flash Lite dans cette version).
5. **Remplace** `VOTRE_EMAIL` (adresse du secrétariat) et `VOTRE_ID_SHEET` (identifiant du Sheet) dans les nœuds concernés.
6. **Active** le workflow avec **Publish**.

> Attention aux boucles : les objets des e-mails de réponse ne doivent pas contenir le mot « Inscription », sinon le trigger les retraite.

## Tests

Les faux documents sont dans `tests/` (marqués « DOCUMENT FICTIF - TEST »).

| # | Objet du mail | Pièces jointes | Résultat attendu |
|---|---|---|---|
| 1 | Inscription test complet | CIN, photo, relevé, attestation | Complet, mail de confirmation |
| 2 | Inscription test incomplet | CIN, photo | Incomplet, manquent relevé et attestation |
| 3 | Inscription test hors sujet | recette_cuisine_test.pdf | Incomplet, 4 pièces manquantes |
| 4 | Inscription test incoherent | CIN, photo, relevé, attestation au nom « Karim Ben Salah » | À vérifier, alerte au secrétariat |
| 5 | Inscription test arabe | CIN, photo (message en arabe) | Incomplet, réponse en arabe |

**Résultats :** les tests 1 à 3 ont été validés, y compris le mélange d'images et de PDF. [Complète ici les résultats des tests 4 et 5.]

## Vidéos de démonstration

- [Vidéo 1 : démonstration du workflow](https://drive.google.com/file/d/1e7i0k61y8ZVECQr8HGIpJP_4SKKJPYHb/view?usp=sharing)
- [Vidéo 2 : améliorations (agent de cohérence et agent de rédaction)](https://drive.google.com/file/d/1EHUjfDW4fkl3WQSWEYpQ60meiEqaDSHw/view?usp=sharing)
- [Vidéo 3 : enregistrement complémentaire](https://drive.google.com/file/d/1VhUBhcejZgdDJ1qPCm357gIAcYVwM_3O/view?usp=sharing)
## Captures d'écran

![Workflow n8n](captures/01-workflow.png)
![Exécutions](captures/02-executions.png)
![Google Sheet](captures/03-google-sheet.png)
![Mail dossier complet](captures/04-email-complet.png)
![Mail pièces manquantes](captures/05-email-incomplet.png)

## Structure du dépôt

```
.
├── README.md
├── workflow/
│   └── inscriptions-universitaires.json
├── captures/
└── tests/
```

## Limites

- Le modèle Gemini Flash Lite peut parfois confondre deux types de documents.
- Le quota gratuit de l'API Gemini est limité.
- Un dossier correspond à un e-mail : les pièces envoyées en plusieurs fois ne sont pas cumulées.
- Les documents sont envoyés à l'API Google pour analyse : n'utilise que de faux documents pour les tests, et prévois le consentement des étudiants et le respect de la protection des données personnelles en production.
- L'essai gratuit de n8n Cloud dure 14 jours.

## Améliorations possibles

- Cumuler les pièces envoyées dans plusieurs e-mails (regroupement par adresse).
- Rappel automatique après quelques jours pour les dossiers incomplets.
- Tableau de bord Looker Studio branché sur le Sheet.
- Notification Telegram au secrétariat.
- Workflow d'erreur (Error Trigger) pour être prévenu en cas de panne.
- Hébergement local de n8n et d'un modèle pour mieux protéger les données.
