# Source Event Cancellation

Any generic source type can tell ingestion that an event is cancelled. When the
source marks an event cancelled:

- a published event is **cancelled in place**: it keeps its identity, stays on
  its calendar marked cancelled, and people who saved it receive an
  "Event cancelled" notification;
- if the source later clears the flag, the event is **reinstated** and savers
  receive an "Event reinstated" notification;
- a cancelled event that was **never published is skipped**, and one that
  already left the calendar stays removed until it returns live.

An event that disappears from the feed is still treated as removed, not
cancelled. Mark cancellations explicitly whenever the publisher exposes them.

## Mapping the flag

Map the publisher's cancellation signal to the `isCancelled` field. Without any
other configuration the field counts as cancelled when it reads as
`true`/`yes`/`1` or its text mentions a cancellation (`canceled`, `cancelled`).
`false`/`no`/`0` and any other text are not cancelled.

```json
"mappings": {
  "isCancelled": "$.definition.isCancelled"
}
```

An HTML label that only appears on cancelled cards works the same way:

```json
"mappings": {
  "isCancelled": ".event__modified"
}
```

## The `cancellation` block

Use a `cancellation` block when the signal is a status code or needs a specific
match. It sits in the calendar `parser`.

```json
"parser": {
  "mappings": { "changed": "$.changed" },
  "cancellation": { "field": "changed", "values": ["1", "3"] }
}
```

| Property | Meaning |
|---|---|
| `field` | Mapped field to read. Defaults to `isCancelled`. |
| `values` | Exact values (case-insensitive, trimmed) that mean cancelled. |
| `pattern` | .NET regular expression matched against the field text. |

With `values` and/or `pattern` set, only those matches cancel; the default
boolean/text rule no longer applies. An invalid block (empty `field`, a
non-array `values`, an invalid `pattern`) is rejected when the schema is parsed.

## Source-type notes

- **JSON, RSS, HTML (v3 and HtmlLite):** the field is read like any other
  mapping, including computed JSON response-transform fields. For v3 HTML,
  card-level fields outside the standard set are read only when routing or
  cancellation names them.
- **ICS:** `STATUS:CANCELLED` (RFC 5545) is honoured without configuration. A
  `cancellation` block can name another property, such as an `X-` property.
- **Code-owned adapters:** Journey and Tockify publish source cancellations as
  cancelled events (Tockify still drops `deleted` events). Ticketmaster
  publishes cancelled events as cancelled; postponed and TBA events remain
  excluded because they have no confirmed schedule.
