---
layout: default
title: "Bienvenue sur l'aide BC Syntoralis Field Monitoring"
lang: fr
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
description: "Documentation de l'extension Syntoralis Field Monitoring pour Business Central — notifications par e-mail des changements de champs surveillés."
alt_url: /syntoralis-field-monitoring/index-en.html
---

# Périmètre couvert

L'extension **Syntoralis Field Monitoring** complète la fonctionnalité standard **Extended Security** de Business Central (surveillance des champs et journal des modifications).

Elle permet de définir, pour chaque champ surveillé (`Change Log Setup (Field)`), un modèle d'e-mail personnalisé : objet, corps HTML, destinataire, filtres sur l'ancienne et la nouvelle valeur, et conditions d'enregistrement. L'extension remplace le contenu de l'e-mail standard de notification quand un champ surveillé change.

L'extension ne modifie pas la détection des changements, la création des entrées de journal, ni la page standard **Field Monitoring Setup**. Elle agit uniquement sur l'e-mail de notification.

## Processus couverts

La fonctionnalité couvre les processus suivants :

### Champs surveillés

Le champ doit être déclaré dans `Change Log Setup (Field)`. Un champ sans enregistrement de configuration est ignoré par l'extension.

### Modèles d'e-mail personnalisés

Chaque champ surveillé peut définir :

- un objet personnalisé ;
- un corps HTML personnalisé (2 048 caractères maximum) ;
- un destinataire personnalisé (avec jetons).

### Jetons (tokens)

Les jetons sont remplacés dans l'objet, le corps et le destinataire : société, serveur, table, champ, ancienne et nouvelle valeur, utilisateur, e-mails associés, enregistrement, enregistrement parent, liens et valeurs standard.

Voir la [référence des jetons](./tokens.html).

### Filtres de valeur

Les filtres **Old Value Filter** et **New Value Filter** suppriment l'e-mail quand l'ancienne ou la nouvelle valeur ne correspond pas.

### Conditions d'enregistrement

Les conditions limitent l'envoi aux changements dont l'enregistrement modifié (ou son enregistrement parent) correspond à toutes les conditions configurées.

### Copie de modèle

L'action **Copy Notification Template** copie les cinq valeurs personnalisées et les conditions d'enregistrement d'un champ surveillé vers plusieurs champs sélectionnés.

### Envoi de secours (job queue)

Quand le chemin standard de notification ne crée pas de message (par exemple depuis une file d'attente de tâches), l'extension construit et envoie l'e-mail directement, avec les mêmes modèles, filtres et conditions.

### page Surveillé

La page **Monitored Fields Worksheet (Email Templates)** affiche les champs surveillés et indique si chacun est personnalisé (colonne **Notify Customized**).

---

## Processus exclus

Les fonctionnalités suivantes ne sont pas couvertes par l'extension :

### Détection des changements

La détection des modifications reste celle de Business Central (Extended Security / Change Log Management).

### Journal des modifications

Le journal, les types d'entrées et les pages standard de consultation ne sont pas modifiés.

### Destinataire global

Le destinataire défini dans **Field Monitoring Setup** reste la valeur par défaut quand le destinataire personnalisé est vide.

### Workflows d'approbation

L'extension ne modifie pas les workflows d'approbation standards. Elle lit les écritures d'approbation pour résoudre le jeton `%ApproverEmail%`.

### Traduction des données de configuration

Les modèles saisis par l'administrateur ne sont pas traduits.

---

## Objets fonctionnels concernés

L'extension intervient principalement sur les entités suivantes :

```text
Change Log Setup (Field)
Change Log Setup (Table)
Change Log Entry
Field Monitoring Setup
Email Outbox
Approval Entry
Salesperson/Purchaser
User
```

Objets ajoutés par l'extension :

```text
Table LIS-OPT-MFLD Notif Cond
Enum LIS-OPT-MFLD Cond Record Type
TableExtension LIS-OPT-MFLD ChgLog Field Ext
Page LIS-OPT-MFLD Monitored Fields
Page LIS-OPT-MFLD Notif Template
Page LIS-OPT-MFLD Notif Conditions
Codeunit LIS-OPT-MFLD Notif Handler
Codeunit LIS-OPT-MFLD Condition Copy
Permission sets LIS-OPT-MFLD Basic / LIS-OPT-MFLD Admin
```

---

## Résultat attendu

Pour chaque changement d'un champ surveillé, le système doit :

- Identifier le champ surveillé et charger sa configuration personnalisée.
- Vérifier les filtres d'ancienne et de nouvelle valeur.
- Vérifier les conditions d'enregistrement (enregistrement modifié ou parent).
- Supprimer l'e-mail si une vérification échoue (aucune entrée active dans l'Email Outbox).
- Remplacer les jetons dans l'objet, le corps et le destinataire.
- Valider le destinataire final avant l'envoi.
- Conserver le comportement standard quand un modèle est vide.

## Pour en savoir plus
- [Paramétrage Field Monitoring](./setup.html)
- [Référence des jetons](./tokens.html)
- [Différences avec la notification standard](./diff-bc-std.html)

## Zone de téléchargement

- [Page de vente](./sales.html)
- [Essai gratuit 30 jours](./trial.html)
