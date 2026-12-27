---
layout: default
title: "Différences avec la notification standard de Business Central"
lang: fr
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/diff-bc-std-en.html
---

# Différences avec la notification standard de Business Central

## Notification standard de Business Central

La surveillance des champs d'Extended Security repose sur :

- `Change Log Setup (Field)` pour choisir les champs surveillés ;
- `Change Log Entry` pour journaliser les changements ;
- `Field Monitoring Setup` pour définir un destinataire global ;
- un e-mail standard au contenu fixe.

Le même objet, le même corps et le même destinataire s'appliquent à tous les champs surveillés. Chaque changement génère un e-mail.

---

## Approche Syntoralis Field Monitoring

L'extension ajoute une couche de personnalisation de l'e-mail par champ surveillé.

Pour chaque champ, l'administrateur définit :

- un objet et un corps HTML avec jetons ;
- un destinataire avec jetons ;
- un filtre sur l'ancienne valeur et un filtre sur la nouvelle valeur ;
- des conditions d'enregistrement sur l'enregistrement modifié ou son parent.

---

## Principales différences

### Contenu de l'e-mail

#### Business Central standard

Objet et corps fixes.

#### Syntoralis Field Monitoring

Objet et corps HTML personnalisés avec jetons. Modèles par défaut disponibles via **Load Default Template**.

---

### Destinataire

#### Business Central standard

Un destinataire global dans **Field Monitoring Setup**.

#### Syntoralis Field Monitoring

Destinataire par champ, avec jetons (par exemple `%SalespersonEmail%`). Le destinataire global reste le repli si le champ est vide.

---

### Filtrage

#### Business Central standard

Aucun filtre : chaque changement du champ surveillé déclenche un e-mail.

#### Syntoralis Field Monitoring

Filtres sur l'ancienne et la nouvelle valeur. Un changement non conforme supprime l'e-mail et son entrée dans l'Email Outbox.

---

### Conditions d'enregistrement

#### Business Central standard

Aucune condition : le contexte de l'enregistrement n'est pas testé.

#### Syntoralis Field Monitoring

Conditions en ET sur des champs de l'enregistrement modifié ou de son enregistrement parent.

---

### Contexte parent

#### Business Central standard

Limité à l'enregistrement modifié.

#### Syntoralis Field Monitoring

Résolution des jetons sur la chaîne parente (3 niveaux maximum), y compris l'utilisateur assigné, le vendeur, l'acheteur et l'approbateur.

---

### File d'attente de tâches

#### Business Central standard

Le chemin standard peut ne pas créer de message.

#### Syntoralis Field Monitoring

Envoi direct de secours avec les mêmes modèles, filtres et conditions.

---

# Pourquoi utiliser Syntoralis Field Monitoring ?

L'extension réduit le bruit des notifications et rend chaque alerte exploitable :

- un e-mail par champ surveillé avec le bon destinataire ;
- un contenu lisible avec ancienne et nouvelle valeur ;
- des liens directs vers l'enregistrement et le journal ;
- moins d'e-mails grâce aux filtres et aux conditions.

---

[Index](./index.html)
