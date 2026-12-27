---
layout: default
title: "Syntoralis Field Monitoring - Token Reference"
lang: en
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/tokens.html
---

# Token Reference

## Purpose

Tokens replace values with data from the current change. They can be used in the subject, body and recipient of the template.

Replacement order: subject, body, recipient.

- In the subject and recipient, values are not HTML-encoded.
- In the body, values are HTML-encoded (`&`, `<`, `>`, `"`).

## Change identification

| Token | Value |
|---|---|
| `%CompanyName%` | Company name. |
| `%ServerName%` | Business Central server name. |
| `%TableCaption%` | Caption of the table of the monitored field. |
| `%FieldCaption%` | Caption of the monitored field. |
| `%OriginalValue%` | Old value of the field. |
| `%NewValue%` | New value of the field. |
| `%ChangedBy%` | ID of the user who changed the field. |
| `%ChangedByEmail%` | Email address of this user. |
| `%ChangedDateTime%` | Date and time of the change. |

## Record

| Token | Value |
|---|---|
| `%RecordNo%` | Value of the first primary key of the changed record. |
| `%RecordKey%` | Primary key of the changed record. |
| `%RecordName%` | Readable name of the changed record (table page). |
| `%RecordLink%` | Link to the changed record. |
| `%ParentRecordName%` | Readable name of the parent record. |
| `%ParentRecordLink%` | Link to the parent record. |
| `%LogLink%` | Link to the change log entries of the monitored field. |
| `%PermissionsLink%` | Link to the effective permissions of the user. |

## Related emails

The tokens below are looked up on the changed record, then on the parent record chain, up to 3 levels.

| Token | Value |
|---|---|
| `%SalespersonEmail%` | Salesperson email (`Salesperson/Purchaser`). |
| `%PurchaserEmail%` | Purchaser email (`Salesperson/Purchaser`). |
| `%SalespersonPurchaserEmail%` | Salesperson email, otherwise purchaser email. |
| `%ApproverEmail%` | Approver email. |
| `%AssignedUserID%` | Assigned user ID. |
| `%AssignedUserIDEmail%` | Assigned user email. |

### `%ApproverEmail%` resolution order

1. Approver email field on the record.
2. Approver ID on the record.
3. Open approval entry linked to the record.

The same rules apply on the parent chain (3 levels maximum).

### Parent record

The parent record is found from the first foreign-key relation of the primary key of the changed record. The parent chain stops after 3 levels.

## Standard values

| Token | Value |
|---|---|
| `%StandardSubject%` | Standard Extended Security subject. |
| `%StandardBody%` | Standard Extended Security body (HTML). |

## Example

Subject:

```text
Alert - %TableCaption% / %FieldCaption% (%CompanyName%)
```

Body:

```text
<p>Field <b>%FieldCaption%</b> changed on record <b>%RecordName%</b>.</p>
<p>Old value: %OriginalValue%</p>
<p>New value: %NewValue%</p>
<p><a href="%RecordLink%">Open record</a></p>
```

Recipient:

```text
%SalespersonEmail%
```

## Rules

- An unknown token is kept as is.
- A value that cannot be found gives an empty string.
- Parent chain tokens are resolved only when they appear in the template.
- `%AssignedUserID%` and email tokens are captured only when the change is not suppressed by a filter or a condition.

---

[Index](./index-en.html)
