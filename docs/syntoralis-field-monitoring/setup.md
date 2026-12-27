---
layout: default
title: "Syntoralis Field Monitoring - Paramétrage Field Monitoring"
lang: fr
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/setup-en.html
---

# Paramétrage Field Monitoring

## Objectif

Le paramétrage de **Syntoralis Field Monitoring** permet de définir, champ surveillé par champ surveillé, le contenu et le destinataire de l'e-mail de notification envoyé par Extended Security.

L'extension s'appuie sur la fonctionnalité standard de surveillance des champs. Elle ne remplace pas les pages standard : elle ajoute une page de travail, une fiche de modèle et une liste de conditions.

---

# Prérequis

- La fonctionnalité standard **Extended Security** (journal des modifications) doit être active.
- Les champs concernés doivent être déclarés dans `Change Log Setup (Field)`.
- Un compte e-mail doit être configuré dans Business Central (Email Outbox).
- L'utilisateur qui modifie les modèles ou les conditions doit avoir le jeu d'autorisations **LIS-OPT-MFLD Admin**.

---

# Jeux d'autorisations

| Jeu d'autorisations | Rôle |
|---|---|
| **LIS-OPT-MFLD Basic** | Lire les conditions et ouvrir la page de travail des champs surveillés. Exécuter le gestionnaire de notification. |
| **LIS-OPT-MFLD Admin** | Inclut Basic. Modifier `Change Log Setup (Field)`, les modèles, les destinataires et les conditions. Exécuter la copie de modèle. |

---

# Page Monitored Fields Worksheet (Email Templates)

## Objectif

La page **Monitored Fields Worksheet (Email Templates)** liste les champs surveillés et sert de point d'entrée vers les modèles de notification.

## Colonnes

```text
Table No.
Table Caption
Field No.
Field Caption
Notify
Notify Customized
```

La colonne **Notify Customized** est à vrai dès qu'un des cinq champs personnalisés ou une condition d'enregistrement existe pour ce champ.

## Actions

### Add Fields

Ouvre la page standard de filtre de sensibilité des données pour ajouter des champs à surveiller.

### Set Notification / Clear Notification

Active ou désactive la notification pour le champ sélectionné.

### Setup Monitor

Ouvre la page standard **Field Monitoring Setup**.

### Changes Entries

Ouvre les entrées de journal du champ surveillé.

### Notification Templates

Ouvre la fiche **Notification Templates** du champ sélectionné. Un enregistrement de configuration est créé s'il n'existe pas.

### Copy Notification Template

Copie les cinq valeurs personnalisées et les conditions d'enregistrement d'un champ source vers tous les champs cibles sélectionnés. Les conditions existantes des champs cibles sont remplacées.

---

# Fiche Notification Templates

## Groupes de champs

### Monitored Field

Table No., Table Caption, Field No., Field Caption (lecture seule).

### Recipients

```text
LIS-OPT-MFLD Notify Email
```

Destinataire de l'e-mail pour ce champ. Le champ accepte des jetons. Laissez vide pour utiliser le destinataire de **Field Monitoring Setup**.

Le destinataire est validé à l'enregistrement (chaque jeton est remplacé par l'adresse fictive `recipient@example.com`) puis validé de nouveau après remplacement des jetons à l'envoi.

### Filters

```text
LIS-OPT-MFLD Old Value Filter
LIS-OPT-MFLD New Value Filter
```

Chaque filtre accepte :

- des clauses séparées par `,` ou `|` (OU logique) ;
- des caractères génériques `*` ;
- des plages `..` ;
- des comparaisons `<`, `<=`, `>`, `>=`, `<>` ;
- des valeurs entre guillemets simples ou doubles.

Les valeurs numériques sont comparées comme des nombres. Les autres valeurs sont comparées comme du texte, sans tenir compte de la casse. Un filtre vide accepte toutes les valeurs. Une syntaxe invalide (guillemets non équilibrés) est refusée à la saisie.

### Subject Template

```text
LIS-OPT-MFLD Subject Template
```

Objet de l'e-mail. Laissez vide pour utiliser l'objet standard.

### Body Template

```text
LIS-OPT-MFLD Body Template
```

Corps HTML de l'e-mail. Limite : 2 048 caractères. Laissez vide pour utiliser le corps standard.

## Actions

### Load Default Template

Charge dans l'objet et le corps les modèles par défaut de l'extension (objet texte, corps HTML).

### Token Help

Affiche la liste des jetons disponibles. Voir la [référence des jetons](./tokens.html).

### Record Conditions

Ouvre la liste des conditions d'enregistrement pour le champ courant.

---

# Page Notification Record Conditions

## Objectif

Limiter l'envoi de l'e-mail aux changements d'enregistrement qui correspondent à toutes les conditions.

## Colonnes

```text
Line No.
Record Type
Filter Field No.
Filter
```

### Record Type

```text
Changed record  -> la condition porte sur l'enregistrement modifié
Parent record   -> la condition porte sur l'enregistrement parent
```

L'enregistrement parent est déterminé à partir de la première clé étrangère de la clé primaire de l'enregistrement modifié. La chaîne parente s'arrête après 3 niveaux.

### Filter Field No.

Numéro du champ à tester sur l'enregistrement choisi. La recherche est filtrée sur la table cible.

### Filter

Filtre appliqué au champ. Même syntaxe que les filtres de valeur. Un filtre vide accepte tous les enregistrements.

## Règles

- Toutes les conditions sont combinées en ET (AND) : toutes doivent correspondre.
- Sans condition, tous les enregistrements sont acceptés.
- Une condition avec un filtre mais sans numéro de champ échoue.
- Une condition sur l'enregistrement parent échoue si l'enregistrement parent n'existe pas.
- Le numéro de ligne par défaut progresse par pas de 10.
- Clé primaire : Table No., Field No., Line No.

---

# Procédure de mise en œuvre

## Étape 1

Attribuer le jeu d'autorisations **LIS-OPT-MFLD Admin** aux administrateurs et **LIS-OPT-MFLD Basic** aux utilisateurs qui consultent les champs surveillés.

## Étape 2

Rechercher et ouvrir la page **Monitored Fields Worksheet (Email Templates)**.

## Étape 3

Ajouter les champs à surveiller (**Add Fields**), puis activer la notification (**Set Notification**).

## Étape 4

Sélectionner un champ et lancer **Notification Templates**.

## Étape 5

Facultatif : lancer **Load Default Template** pour partir des modèles par défaut.

## Étape 6

Renseigner le destinataire, les filtres, l'objet et le corps. Utiliser **Token Help** pour les jetons.

## Étape 7

Lancer **Record Conditions** pour ajouter les conditions d'enregistrement (enregistrement modifié ou parent).

## Étape 8

Pour réutiliser un modèle : sélectionner le champ source et les champs cibles dans la page de travail, puis lancer **Copy Notification Template**.

## Étape 9

Modifier un champ surveillé dans Business Central et contrôler l'e-mail généré (Email Outbox) ou son absence en cas de filtre ou condition non respecté.

---

# Flux de configuration

```mermaid
flowchart TD
    A[Ouvrir Monitored Fields Worksheet]
    --> B[Ajouter les champs et activer la notification]
    --> C[Ouvrir Notification Templates]
    --> D[Renseigner destinataire, filtres, objet, corps]
    --> E[Configurer les Record Conditions]
    --> F[Modifier un champ surveillé]
    --> G{Filtres et conditions respectés ?}
    G -->|Non| H[E-mail supprimé]
    G -->|Oui| I[E-mail personnalisé envoyé]
```

---

# Concept clé

L'extension se superpose au processus standard de notification :

### 1. Standard

Business Central détecte le changement, crée l'entrée de journal et l'e-mail standard.

### 2. Personnalisé

L'extension applique les filtres, les conditions, les jetons et le destinataire du champ surveillé.

### 3. Repli

S'il n'y a pas de message standard (file d'attente de tâches), l'extension envoie l'e-mail directement.

Un modèle vide laisse le comportement standard s'appliquer.

---

[Index](./index.html)
