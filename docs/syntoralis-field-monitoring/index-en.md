---
layout: default
title: "Welcome to BC Syntoralis Field Monitoring Helper"
lang: en
app_name: "Syntoralis Field Monitoring"
marketplace_url: "https://marketplace.microsoft.com/en-us/search?terms=Syntoralis%20Field%20Monitoring"
description: "Documentation for the Syntoralis Field Monitoring extension for Business Central — email notifications for monitored field changes."
alt_url: /syntoralis-field-monitoring/index.html
---

# Scope

The **Syntoralis Field Monitoring** extension extends the standard Business Central **Extended Security** feature (field monitoring and change log).

For each monitored field (`Change Log Setup (Field)`), it lets you define a custom notification email: subject, HTML body, recipient, filters on the old and new value, and record conditions. The extension replaces the content of the standard notification email when a monitored field changes.

The extension does not change change detection, log entry creation or the standard **Field Monitoring Setup** page. It only acts on the notification email.

## Covered processes

The feature covers the following processes:

### Monitored fields

The field must exist in `Change Log Setup (Field)`. A field without a setup record is ignored by the extension.

### Custom email templates

Each monitored field can define:

- a custom subject;
- a custom HTML body (2,048 characters maximum);
- a custom recipient (with tokens).

### Tokens

Tokens are replaced in the subject, body and recipient: company, server, table, field, old and new value, user, related emails, record, parent record, links and standard values.

See the [token reference](./tokens-en.html).

### Value filters

The **Old Value Filter** and **New Value Filter** suppress the email when the old or new value does not match.

### Record conditions

Conditions limit the notification to changes whose changed record (or parent record) matches all configured conditions.

### Template copy

The **Copy Notification Template** action copies the five custom values and the record conditions from one monitored field to many selected fields.

### Direct-send fallback (job queue)

When the standard notification path does not create a message (for example from a job queue), the extension builds and sends the email directly, with the same templates, filters and conditions.

### Worksheet

The **Monitored Fields Worksheet (Email Templates)** page shows the monitored fields and indicates whether each one is customized (column **Notify Customized**).

---

## Excluded processes

The following features are not covered by the extension:

### Change detection

Change detection remains the standard Business Central behavior (Extended Security / Change Log Management).

### Change log

The log, entry types and standard view pages are not changed.

### Global recipient

The recipient defined in **Field Monitoring Setup** remains the default when the custom recipient is empty.

### Approval workflows

The extension does not change standard approval workflows. It reads approval entries to resolve the `%ApproverEmail%` token.

### Configuration data translation

Templates entered by the administrator are not translated.

---

## Affected functional objects

The extension mainly acts on the following entities:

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

Objects added by the extension:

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

## Expected outcome

For each change of a monitored field, the system must:

- Identify the monitored field and load its custom setup.
- Check the old value and new value filters.
- Check the record conditions (changed record or parent record).
- Suppress the email if a check fails (no active Email Outbox entry).
- Replace tokens in the subject, body and recipient.
- Validate the final recipient before sending.
- Keep the standard behavior when a template is empty.

## Detailed section
- [Field Monitoring Setup](./setup-en.html)
- [Token reference](./tokens-en.html)
- [Differences from the standard notification](./diff-bc-std-en.html)

## Download section

- [Sales page](./sales-en.html)
- [30-day free trial](./trial-en.html)
