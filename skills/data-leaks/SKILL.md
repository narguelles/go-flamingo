---
name: data-leaks
description: A checklist for data reaching the wrong reader — over-wide rows and fields, shared caches, wrong notification recipients, leaky links and logs. Use when auditing or reviewing endpoints, lists, exports, reports, searches, notifications or emails; when a change touches roles, row-level access, multi-tenant data, caching or message recipients; and when briefing a review or security agent on data exposure.
---

# Data leaks

A leak is correct code handing data to the wrong reader: the caller is signed in and allowed
in, and still receives more than their role, relationship or tenant entitles them to. Missing
tenant filters and permission checks are in `hunt-checklists`; this list is about what comes
back and where it is sent. For every endpoint, export and notification in scope, write the
triple — **reader** (user type, permission, access level) × **rows** × **fields** — and answer
each item with a `file:line` or "checked, none". A finding names the reader, the data, and
the proof: the query, response type or recipient line.

- **Row-level return.** Lists, searches, lookups and dropdown sources filtered by tenant but
  not by the caller's access level (own records, own team, own department), so a team lead
  gets the whole company. Compare **every reader of the same record type** — list, detail,
  export, report, count, search, autocomplete, API or agent tool — one is scoped and a sibling
  is not. Bulk fetches by id list that check the first id or none. Each place a global query
  filter is bypassed: what does it re-expose (other tenants, soft-deleted, archived)?
- **Rows hidden from one party.** Statuses one side of a relationship must not see: drafts,
  blocked or under-review records, the other party's internal items. Check child collections
  and eager-loaded relations, not only the root row.
- **Counts and existence.** Totals, badges and pagination counts computed before the row
  filter; "not found" vs "forbidden", or "already exists", confirming a record or an email
  address the caller cannot see.
- **Field-level return.** Responses carrying more than the screen shows: pay, price, margin
  and fees, the other party's rate, bank and identity numbers, date of birth, address,
  internal notes, reviewer identities. A stored entity returned instead of a response type;
  automatic mapping picking up a newly added sensitive property; one response type shared by
  two kinds of reader. **Hidden in the UI is not withheld** — a field the client hides but
  the response still carries is a finding.
- **Caches.** Server and client cache keys missing the tenant, the user or the access level,
  so one reader's result is served to the next. Client state that survives an account or
  organisation switch, a role change or sign-out; data persisted to browser storage.
- **Recipients.** For each notification: what picks the recipients, and is that set no wider
  than who may open the record in-app? "Everyone in the tenant" is right for a company notice
  and a leak for a payslip or a contract. Then: a manager notified about someone outside
  their scope; suspended, removed or deactivated users; people matched by email address
  rather than user id; CC, BCC and shared mailboxes; a batch or digest that puts two
  tenants' or two people's rows in one message.
- **Message content.** Subject, body, push text and stored notification rows carrying fields
  the recipient cannot open in-app (an amount, a reason, another person's name). Content
  meant for one side of a relationship sent to the other. Attachments and exports sent to
  more than their owner; an internal ops channel receiving customer personal data.
- **Links and files.** Links and tokens that sign in or reveal on click, can be forwarded, or
  never expire; file URLs that are public, guessable or long-lived; download endpoints that
  check the file id but not its owner; exports written to a shared path or file name.
- **Side channels.** Personal data or money in logs, audit rows, error reports, analytics
  events and error bodies; data in URL query strings; prompts to an AI provider carrying
  another tenant's rows or fields the asking user cannot see, and answers quoting them;
  server data embedded in a page for a reader who should not have it.

**Prove it as the under-privileged reader**: sign in as the narrowest role that should not
see the data, call the endpoint and compare what returns with what that role's screen shows.
For a recipient fix, read the queued message's recipient list rather than sending it.
