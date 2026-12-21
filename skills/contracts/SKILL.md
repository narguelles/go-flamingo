---
name: contracts
description: Keeping a provider and its consumer in step when one change spans both — API and client, backend and frontend, service and caller, SDK and server. Use when a feature touches both sides, when wiring a client to a new or changed endpoint, when writing or reading an API spec, when tempted to mock an endpoint, or when a call "succeeds" but the consumer shows nothing.
---

# Contracts

## Order

1. **Provider first.** Implement and build the provider side before any consumer code.
2. **Halt if it does not build.** Never generate a spec from non-compiling code.
3. **Generate the spec from the real code**, saved as `docs/contracts/<slug>.md` unless the
   project's Conventions name another place; build the consumer from it as the single
   authoritative input. Never hand-edit it — regenerate. Single-sided work skips the spec.
4. **Never mock a missing endpoint.** If the consumer needs something the provider lacks,
   the task has become both-sides: say so and re-plan. A mock ships a UI that works against
   nothing. Equally, do not assume an endpoint exists because its name is plausible — find
   the route.

## What the spec pins down

Read the real handler, router, serializer configuration and error middleware — or probe the
running service — for each of these. Do not write any from memory or from a neighbouring
endpoint.

- **Route and method**, path and query parameter names exactly as bound, and required auth
  (permission, role, tenant header).
- **Response envelope.** Is the payload wrapped (`{ data, … }`) or bare? One endpoint that
  skips the project's wrapper makes the consumer read `undefined` with no error.
- **Enum serialization.** Numbers or strings, and which casing? Check the global setting
  and per-module or per-type overrides — projects often have one exception. A client type
  declaring string unions over a numeric wire format is silently wrong in both directions.
- **Status codes.** Which code is validation failure, which is a business-rule refusal,
  which is not-found versus forbidden (and whether a tenant mismatch hides as not-found).
  Projects differ on 400 vs 422, and consumers branch on it. Where do field-level
  messages live in the error body, and how are they keyed?
- **Nullability and absence.** Per field: required, nullable, or omitted when empty? Is an
  empty collection `[]` or `null`?
- **Pagination.** Parameter names, zero- or one-based pages, where the total lives, default
  and maximum page size.
- **Dates, money, ids.** Time zone and format; date-only versus instant; money as minor
  units, decimal or string, and in which currency; id type.
- **Partial updates.** Does an omitted field mean "leave alone" or "reset to default"? A
  consumer sending a partial payload to a replace-style endpoint wipes the rest.

Record how each was established ("read from handler", "probed: returned 422 with …").
Mark anything unverified as unverified.

## After wiring

Diff the consumer against the spec, field by field:
- every field the consumer **sends** exists on the provider, with the same name, type and
  enum representation;
- every field the consumer **reads** is in the response, at the path it reads it from,
  through the envelope;
- every status code in the spec has a handled path — validation errors reach the form,
  refusals show their message, and no success state is shown when the server refused;
- optional and nullable fields are handled as such, not asserted present.

Report mismatches as a list; an empty list is stated, with what was compared.
