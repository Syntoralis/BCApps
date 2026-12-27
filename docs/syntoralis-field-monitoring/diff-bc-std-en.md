---
layout: default
title: "Differences from the standard Business Central notification"
lang: en
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
alt_url: /syntoralis-field-monitoring/diff-bc-std.html
---

# Differences from the standard Business Central notification

## Standard Business Central notification

Extended Security field monitoring relies on:

- `Change Log Setup (Field)` to select monitored fields;
- `Change Log Entry` to log changes;
- `Field Monitoring Setup` to define one global recipient;
- a standard email with fixed content.

The same subject, body and recipient apply to all monitored fields. Every change generates an email.

---

## Syntoralis Field Monitoring approach

The extension adds a per-field customization layer for the notification email.

For each field, the administrator defines:

- a subject and HTML body with tokens;
- a recipient with tokens;
- an old value filter and a new value filter;
- record conditions on the changed record or its parent.

---

## Main differences

### Email content

#### Standard Business Central

Fixed subject and body.

#### Syntoralis Field Monitoring

Custom subject and HTML body with tokens. Default templates are available through **Load Default Template**.

---

### Recipient

#### Standard Business Central

One global recipient in **Field Monitoring Setup**.

#### Syntoralis Field Monitoring

Per-field recipient with tokens (for example `%SalespersonEmail%`). The global recipient remains the fallback when the field is empty.

---

### Filtering

#### Standard Business Central

No filter: every change of the monitored field sends an email.

#### Syntoralis Field Monitoring

Filters on the old and new value. A non-matching change suppresses the email and its Email Outbox entry.

---

### Record conditions

#### Standard Business Central

No conditions: the record context is not tested.

#### Syntoralis Field Monitoring

AND conditions on fields of the changed record or its parent record.

---

### Parent context

#### Standard Business Central

Limited to the changed record.

#### Syntoralis Field Monitoring

Token resolution on the parent chain (3 levels maximum), including assigned user, salesperson, purchaser and approver.

---

### Job queue

#### Standard Business Central

The standard path may not create a message.

#### Syntoralis Field Monitoring

Direct-send fallback with the same templates, filters and conditions.

---

# Why use Syntoralis Field Monitoring?

The extension reduces notification noise and makes each alert actionable:

- one email per monitored field with the right recipient;
- readable content with old and new value;
- direct links to the record and the log;
- fewer emails thanks to filters and conditions.

---

[Index](./index-en.html)
