# Source Event Attendance

Every published event is **in person**, **online** or **hybrid**. The mode
decides whether the event gets a map pin:

- **In person:** the location is geocoded and the event appears on the map.
- **Online:** the location is never geocoded; the event shows `Online` with no
  venue or pin.
- **Hybrid:** the location is geocoded and the event is offered both ways.

## Inferred mode (Auto)

Without configuration, ingestion infers the mode from the location text:

- text with an online word (`online`, `virtual`, `remote`, `webinar`,
  `livestream`) is **online**, unless the location also geocodes to a venue,
  which makes it **hybrid**;
- text with a hybrid phrase (`hybrid`, `in-person and online`, ...) is
  **hybrid**;
- anything else is **in person**.

Inference can go wrong when a location template adds place names. For
example, `Online, Multnomah County, Oregon` geocodes to a company called
"Transfer Online", which turns an online program into a hybrid one with a
wrong pin. Once an inferred event has coordinates it is not reclassified.
Use an `attendance` block whenever the publisher states the mode.

## Mapping the mode

Map a field that already names the mode to `attendanceMode`. Its value is read
as `Online`, `InPerson` (also `in-person` or `in person`) or `Hybrid`, case
insensitive. Any other value leaves the event to inference.

```json
"mappings": {
  "attendanceMode": "$.format"
}
```

## The `attendance` block

Use an `attendance` block when the signal needs translating. It sits in the
calendar `parser`, next to `cancellation`.

```json
"parser": {
  "mappings": {
    "venueName": "$.location",
    "location": "$.branchLocation"
  },
  "attendance": {
    "field": "venueName",
    "values": { "Online": "Online" },
    "default": "Auto"
  }
}
```

| Property | Meaning |
|---|---|
| `field` | Mapped field to read, including computed response-transform fields. Defaults to `attendanceMode`. |
| `values` | Exact source values (case-insensitive, trimmed) mapped to `Online`, `InPerson` or `Hybrid`. |
| `patterns` | Array of `{ "pattern", "mode" }`, tried in order after `values`. Each `pattern` is a .NET regular expression. |
| `default` | Mode for events nothing matches, including an empty field: `Auto` (the default) keeps the inferred mode, or force `Online`, `InPerson` or `Hybrid`. |

Rules are checked in order: `values`, then `patterns`, then `default`.

```json
"attendance": {
  "field": "format",
  "patterns": [
    { "pattern": "(?i)zoom|webinar|virtual", "mode": "Online" },
    { "pattern": "(?i)stream", "mode": "Hybrid" }
  ],
  "default": "InPerson"
}
```

A configured mode is **authoritative** and reapplied on every run:

- `Online` skips geocoding and clears any venue or pin the event had;
- `InPerson` still geocodes, and never treats the event as online because its
  location mentions an online word; if the venue does not geocode the event
  stays in person without a pin;
- `Hybrid` geocodes and keeps the online option.

Changing a block therefore also corrects events that were published earlier.
An invalid block (not an object, empty, an unknown mode, a non-object `values`,
an invalid `pattern`) is rejected when the schema is parsed.

## Source-type notes

- **JSON, RSS, HTML (v3 and HtmlLite):** the field is read like any other
  mapping. For v3 HTML, card-level fields outside the standard set are read
  only when routing, cancellation or attendance names them.
- **ICS:** there is no standard attendance property, so events are inferred
  unless an `attendance` block names a property, such as an `X-` property, or
  sets a `default`.
- **Code-owned adapters:** Journey, Tockify, Ticketmaster and the other
  adapters do not read the block; their events are inferred.
