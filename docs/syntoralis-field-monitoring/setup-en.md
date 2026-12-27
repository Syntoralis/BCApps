---
layout: default
title: "Syntoralis Field Monitoring - Field Monitoring Setup"
lang: en
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/setup.html
---

# Field Monitoring Setup

## Purpose

The **Syntoralis Field Monitoring** setup lets you define, for each monitored field, the content and recipient of the notification email sent by Extended Security.

The extension builds on the standard field monitoring feature. It does not replace the standard pages: it adds a worksheet page, a template card page and a conditions list.

---

# Prerequisites

- The standard **Extended Security** feature (change log) must be active.
- The fields must exist in `Change Log Setup (Field)`.
- An email account must be configured in Business Central (Email Outbox).
- The user who edits templates or conditions must have the **LIS-OPT-MFLD Admin** permission set.

---

# Permission sets

| Permission set | Role |
|---|---|
| **LIS-OPT-MFLD Basic** | Read conditions and open the monitored fields worksheet. Run the notification handler. |
| **LIS-OPT-MFLD Admin** | Includes Basic. Edit `Change Log Setup (Field)`, templates, recipients and conditions. Run the template copy. |

---

# Monitored Fields Worksheet (Email Templates)

## Purpose

The **Monitored Fields Worksheet (Email Templates)** page lists the monitored fields and gives access to the notification templates.

## Columns

```text
Table No.
Table Caption
Field No.
Field Caption
Notify
Notify Customized
```

The **Notify Customized** column is true when any of the five custom fields or a record condition exists for the field.

## Actions

### Add Fields

Opens the standard data sensitivity filter page to add fields to monitor.

### Set Notification / Clear Notification

Enables or disables the notification for the selected field.

### Setup Monitor

Opens the standard **Field Monitoring Setup** page.

### Changes Entries

Opens the change log entries for the monitored field.

### Notification Templates

Opens the **Notification Templates** card page for the selected field. A setup record is created if it does not exist.

### Copy Notification Template

Copies the five custom values and the record conditions from one source field to all selected target fields. Existing target conditions are replaced.

---

# Notification Templates card

## Field groups

### Monitored Field

Table No., Table Caption, Field No., Field Caption (read-only).

### Recipients

```text
LIS-OPT-MFLD Notify Email
```

Recipient of the email for this field. The field accepts tokens. Leave blank to use the recipient from **Field Monitoring Setup**.

The recipient is validated on save (each token is replaced by the placeholder address `recipient@example.com`) and validated again after token replacement on send.

### Filters

```text
LIS-OPT-MFLD Old Value Filter
LIS-OPT-MFLD New Value Filter
```

Each filter accepts:

- clauses separated by `,` or `|` (logical OR);
- wildcards `*`;
- ranges `..`;
- comparisons `<`, `<=`, `>`, `>=`, `<>`;
- values in single or double quotes.

Numeric values compare as numbers. Other values compare as text, ignoring case. An empty filter accepts all values. An invalid syntax (unbalanced quotes) is rejected on entry.

### Subject Template

```text
LIS-OPT-MFLD Subject Template
```

Email subject. Leave blank to use the standard subject.

### Body Template

```text
LIS-OPT-MFLD Body Template
```

HTML email body. Limit: 2,048 characters. Leave blank to use the standard body.

## Actions

### Load Default Template

Loads the default subject and body templates of the extension (text subject, HTML body).

### Token Help

Shows the list of available tokens. See the [token reference](./tokens-en.html).

### Record Conditions

Opens the record conditions list for the current field.

---

# Notification Record Conditions page

## Purpose

Limit the email to changes of records that match all conditions.

## Columns

```text
Line No.
Record Type
Filter Field No.
Filter
```

### Record Type

```text
Changed record  -> the condition checks the changed record
Parent record   -> the condition checks the parent record
```

The parent record is found from the first foreign key of the primary key of the changed record. The parent chain stops after 3 levels.

### Filter Field No.

Number of the field to check on the selected record. The lookup is filtered to the target table.

### Filter

Filter applied to the field. Same syntax as value filters. An empty filter accepts all records.

## Rules

- All conditions are combined with AND: all must match.
- Without conditions, all records are accepted.
- A condition with a filter but no field number fails.
- A parent-record condition fails when the parent record does not exist.
- The default line number increases by steps of 10.
- Primary key: Table No., Field No., Line No.

---

# Setup Procedure

## Step 1

Assign the **LIS-OPT-MFLD Admin** permission set to administrators and **LIS-OPT-MFLD Basic** to users who view monitored fields.

## Step 2

Search and open the **Monitored Fields Worksheet (Email Templates)** page.

## Step 3

Add the fields to monitor (**Add Fields**), then enable notification (**Set Notification**).

## Step 4

Select a field and run **Notification Templates**.

## Step 5

Optional: run **Load Default Template** to start from the default templates.

## Step 6

Enter the recipient, filters, subject and body. Use **Token Help** for the tokens.

## Step 7

Run **Record Conditions** to add the record conditions (changed record or parent record).

## Step 8

To reuse a template: select the source field and the target fields in the worksheet, then run **Copy Notification Template**.

## Step 9

Change a monitored field in Business Central and check the generated email (Email Outbox), or its absence when a filter or condition is not met.

---

# Configuration flow

```mermaid
flowchart TD
    A[Open Monitored Fields Worksheet]
    --> B[Add fields and enable notification]
    --> C[Open Notification Templates]
    --> D[Enter recipient, filters, subject, body]
    --> E[Configure Record Conditions]
    --> F[Change a monitored field]
    --> G{Filters and conditions met?}
    G -->|No| H[Email suppressed]
    G -->|Yes| I[Custom email sent]
```

---

# Key Concept

The extension layers on the standard notification process:

### 1. Standard

Business Central detects the change, creates the log entry and the standard email.

### 2. Custom

The extension applies the filters, conditions, tokens and recipient of the monitored field.

### 3. Fallback

When no standard message exists (job queue), the extension sends the email directly.

An empty template keeps the standard behavior.

---

[Index](./index-en.html)
