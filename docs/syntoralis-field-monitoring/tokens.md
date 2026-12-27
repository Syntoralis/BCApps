---
layout: default
title: "Syntoralis Field Monitoring - Référence des jetons"
lang: fr
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/tokens-en.html
---

# Référence des jetons

## Objectif

Les jetons remplacent des valeurs par les données du changement courant. Ils s'utilisent dans l'objet, le corps et le destinataire du modèle.

Le remplacement s'effectue dans cet ordre : objet, corps, destinataire.

- Dans l'objet et le destinataire, les valeurs ne sont pas encodées en HTML.
- Dans le corps, les valeurs sont encodées en HTML (`&`, `<`, `>`, `"`).

## Identification du changement

| Jeton | Valeur |
|---|---|
| `%CompanyName%` | Nom de la société. |
| `%ServerName%` | Nom du serveur Business Central. |
| `%TableCaption%` | Libellé de la table du champ surveillé. |
| `%FieldCaption%` | Libellé du champ surveillé. |
| `%OriginalValue%` | Ancienne valeur du champ. |
| `%NewValue%` | Nouvelle valeur du champ. |
| `%ChangedBy%` | Identifiant de l'utilisateur qui a modifié le champ. |
| `%ChangedByEmail%` | Adresse e-mail de cet utilisateur. |
| `%ChangedDateTime%` | Date et heure du changement. |

## Enregistrement

| Jeton | Valeur |
|---|---|
| `%RecordNo%` | Valeur de la première clé primaire de l'enregistrement modifié. |
| `%RecordKey%` | Clé primaire de l'enregistrement modifié. |
| `%RecordName%` | Nom lisible de l'enregistrement modifié (page de la table). |
| `%RecordLink%` | Lien vers l'enregistrement modifié. |
| `%ParentRecordName%` | Nom lisible de l'enregistrement parent. |
| `%ParentRecordLink%` | Lien vers l'enregistrement parent. |
| `%LogLink%` | Lien vers les entrées de journal du champ surveillé. |
| `%PermissionsLink%` | Lien vers les autorisations effectives de l'utilisateur. |

## E-mails associés

Les jetons ci-dessous sont cherchés sur l'enregistrement modifié, puis sur la chaîne des enregistrements parents, jusqu'à 3 niveaux.

| Jeton | Valeur |
|---|---|
| `%SalespersonEmail%` | E-mail du vendeur (`Salesperson/Purchaser`). |
| `%PurchaserEmail%` | E-mail de l'acheteur (`Salesperson/Purchaser`). |
| `%SalespersonPurchaserEmail%` | E-mail du vendeur, sinon de l'acheteur. |
| `%ApproverEmail%` | E-mail de l'approbateur. |
| `%AssignedUserID%` | Identifiant de l'utilisateur assigné (`Assigned User ID`). |
| `%AssignedUserIDEmail%` | E-mail de l'utilisateur assigné. |

### Ordre de résolution de `%ApproverEmail%`

1. Champ e-mail de l'approbateur sur l'enregistrement.
2. Identifiant de l'approbateur (`Approver ID`) sur l'enregistrement.
3. Écriture d'approbation ouverte liée à l'enregistrement.

Les mêmes règles s'appliquent sur la chaîne parente (3 niveaux maximum).

### Enregistrement parent

L'enregistrement parent est déterminé à partir de la première relation de clé étrangère de la clé primaire de l'enregistrement modifié. La chaîne parente s'arrête après 3 niveaux.

## Valeurs standard

| Jeton | Valeur |
|---|---|
| `%StandardSubject%` | Objet standard d'Extended Security. |
| `%StandardBody%` | Corps standard d'Extended Security (HTML). |

## Exemple

Objet :

```text
Alerte - %TableCaption% / %FieldCaption% (%CompanyName%)
```

Corps :

```text
<p>Le champ <b>%FieldCaption%</b> de l'enregistrement <b>%RecordName%</b> a changé.</p>
<p>Ancienne valeur : %OriginalValue%</p>
<p>Nouvelle valeur : %NewValue%</p>
<p><a href="%RecordLink%">Ouvrir l'enregistrement</a></p>
```

Destinataire :

```text
%SalespersonEmail%
```

## Règles

- Un jeton inconnu est conservé tel quel.
- Une valeur introuvable donne une chaîne vide.
- Les jetons de la chaîne parente ne sont résolus que s'ils sont présents dans le modèle.
- `%AssignedUserID%` et les jetons d'e-mail ne sont capturés que si le changement n'est pas supprimé par un filtre ou une condition.

---

[Index](./index.html)
