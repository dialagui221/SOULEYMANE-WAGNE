# YELLITAARE Thidé — Guide de déploiement
## GitHub Pages + Google Sheets + Apps Script

---

## Structure Google Sheets

### Feuille 1 : "Adhérents" (créée automatiquement)

| # | Colonne | Type | Exemple |
|---|---------|------|---------|
| A | Référence | Texte | ADH-YELLITAARE-2026-4521 |
| B | Date soumission | Date | 7 avril 2026 |
| C | Timestamp ISO | Texte | 2026-04-07T14:32:00.000Z |
| D | Nom | Texte | WAGNE |
| E | Prénom | Texte | Souleymane |
| F | Nom complet | Texte | Souleymane WAGNE |
| G | Date naissance | Texte | 15/03/1985 |
| H | Sexe | Texte | Masculin |
| I | Téléphone | Texte | +222 46 47 88 70 |
| J | Email | Texte | s.wagne@email.com |
| K | Zone / Section | Texte | Nouakchott |
| L | Profession | Texte | Enseignant |
| M | Adresse | Texte | Nouakchott, Tevragh Zeina |
| N | Catégorie cotisation | Texte | Ressortissant – villes mauritaniennes |
| O | Montant (MRU) | Texte | 300 MRU |
| P | Mode paiement | Texte | Bankily (Chinguitel) |
| Q | Réf. transaction | Texte | BNK-2026-12345678 |
| R | Reçu Bankily | Texte | recu_bankily.jpg |
| S | Reçu Masrevi | Texte | |
| T | Reçu Seddad | Texte | |
| U | Reçu joint (O/N) | Texte | Oui |
| V | **Statut** | Texte | En attente de validation |
| W | Date validation | Date | 08/04/2026 |
| X | Validé par | Texte | Trésorier |
| Y | Notes | Texte | |

**Statuts possibles :** `En attente de validation` · `Validé` · `Rejeté`

---

### Feuille 2 : "Statistiques" (mise à jour automatique)

Générée automatiquement à chaque inscription. Contient :
- Total inscrits, validés, en attente, avec reçu
- Montant total collecté
- Répartition par catégorie
- Répartition par zone
- Répartition par mode de paiement

---

## Installation pas à pas

### Étape 1 — Créer le Google Sheets

1. Allez sur https://sheets.google.com
2. Créez un nouveau classeur
3. Nommez-le : **YELLITAARE Thidé — Adhérents**
4. *Les feuilles seront créées automatiquement au 1er envoi*

---

### Étape 2 — Configurer Apps Script

1. Dans Google Sheets : **Extensions → Apps Script**
2. Supprimez tout le code existant
3. Collez tout le contenu du fichier **`apps-script.js`**
4. Dans le fichier, modifiez la ligne :
   ```javascript
   EMAIL_TRESORIER: 'tresorier@yellitaare.org',
   ```
   → Mettez votre vraie adresse email
5. Sauvegardez avec **Ctrl + S**

---

### Étape 3 — Déployer comme Web App

1. Cliquez **Déployer → Nouveau déploiement**
2. Type de déploiement : **Application Web**
3. Paramètres :
   - Exécuter en tant que : **Moi**
   - Accès autorisé : **Tout le monde**
4. Cliquez **Déployer**
5. Autorisez les permissions demandées
6. **Copiez l'URL** — elle ressemble à :
   ```
   https://script.google.com/macros/s/AKfycb...XXXXX/exec
   ```

---

### Étape 4 — Brancher le formulaire

Dans `adhesion.html`, ligne ~25 :
```javascript
const APPS_SCRIPT_URL = 'COLLER_ICI';
```
→ Remplacez `COLLER_ICI` par votre URL Apps Script.

---

### Étape 5 — Déployer sur GitHub Pages

1. Créez un repository GitHub : `yellitaare-thide`
2. Uploadez tous les fichiers HTML
3. Settings → Pages → Branch: main → Save
4. Site disponible sur : `https://votre-compte.github.io/yellitaare-thide/`

---

## Flux complet

```
Adhérent remplit le formulaire
        ↓
adhesion.html → fetch(APPS_SCRIPT_URL) [JSON]
        ↓
Apps Script → écrit dans Google Sheets (feuille "Adhérents")
        ↓
Apps Script → envoie email au Trésorier (+222 46 47 88 70)
        ↓
Trésorier vérifie paiement → clique "Valider" dans Sheets
        ↓
Apps Script → met à jour statut → envoie email de confirmation à l'adhérent
```

---

## Variables d'environnement à configurer dans apps-script.js

| Variable | Valeur |
|----------|--------|
| `EMAIL_TRESORIER` | Votre email Gmail |
| `TEL_TRESORIER` | +22246478870 |
| `ENVOYER_EMAIL` | true / false |

---

## Export XLSX

Depuis Google Sheets → menu **🟢 YELLITAARE → Exporter liste (email)**
→ Génère et envoie un fichier `.xlsx` à l'adresse de votre choix.

Ou directement depuis le navigateur :
```
https://docs.google.com/spreadsheets/d/VOTRE_ID/export?format=xlsx
```
