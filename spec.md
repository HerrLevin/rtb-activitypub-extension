# Reisetagebuch ActivityPub extension (`rtbExtension`) — v1

Structured location and transport posts are federated as plain ActivityPub
`Note` objects, so any Mastodon-compatible server can display them. Servers
that implement this extension additionally understand an `rtbExtension` field
on the same `Note`. It carries the structured data (coordinates, stop times,
trip metadata, …) that the Note's `content` only summarizes in prose.

The key words MUST, SHOULD and MAY are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

- Namespace: `https://reisetagebu.ch/ns#`
- JSON-LD context: [`context.jsonld`](context.jsonld)
- JSON Schema: [`schema/rtb-extension.v1.schema.json`](schema/rtb-extension.v1.schema.json),
  also at `https://reisetagebu.ch/schema/rtb-extension.v1.schema.json`
- Examples: [`examples/`](examples)

## `@context`

A Note carrying the extension MUST declare the `rtb` namespace and mark
`rtbExtension` as an opaque JSON value (`@json`), so generic JSON-LD consumers
ignore it instead of trying to expand it:

```json
[
  "https://www.w3.org/ns/activitystreams",
  {
    "rtb": "https://reisetagebu.ch/ns#",
    "rtbExtension": { "@id": "rtb:extension", "@type": "@json" }
  }
]
```

A full Note is in [`examples/note.json`](examples/note.json).

## Envelope

<a id="extension"></a>`rtb:extension` (`https://reisetagebu.ch/ns#extension`) is the
term behind the `rtbExtension` property.

```json
{
  "rtbVersion": 1,
  "postType": "location",
  "body": "Coffee before the train.",
  "location": { "...": "..." }
}
```

- **`rtbVersion`** — currently always `1`. A receiver that doesn't recognize
  the version MUST ignore the whole envelope and treat the post as a plain Note.
- **`postType`** — `location` or `transport`. Selects which sibling key
  (`location` or `transport`) carries the body.
- **`body`** — the raw, unformatted post text (or `null`), distinct from the
  Note's `content`, which is an HTML rendering of this text plus a generated
  location/trip summary.

Senders MUST omit `rtbExtension` entirely on posts without structured data
rather than sending `null`.

## Location posts (`postType: "location"`)

See [`examples/location.json`](examples/location.json).

| Field | Type | Notes |
|---|---|---|
| `id` | string | Sender-local identifier |
| `name` | string | |
| `latitude` | number | −90…90 |
| `longitude` | number | −180…180 |
| `emoji` | string | |
| `tags` | `{key, value}[]` | e.g. OpenStreetMap tags |
| `identifiers` | `{type, origin, identifier}[]` | e.g. a stop id in a routing backend |
| `travelReason` | TravelReason \| null | |
| `visitedAt` | date-time \| null | |

`travelReason` and `visitedAt` describe the *visit*, not the place. They sit
next to the location's own fields because the envelope has no separate place
for post-level attributes.

## Transport posts (`postType: "transport"`)

See [`examples/transport.json`](examples/transport.json).

| Field | Type |
|---|---|
| `originStop`, `destinationStop` | Stop |
| `trip` | Trip |
| `manualDepartureTime`, `manualArrivalTime` | date-time \| null |
| `travelReason` | TravelReason \| null |
| `distance` | integer ≥ 0, metres |
| `duration` | integer ≥ 0, seconds |
| `userGeometry` | GeoJSON geometry \| null |

### Stop

A named point in time and space:

| Field | Type |
|---|---|
| `id`, `name` | string |
| `location` | a location **without** `travelReason`/`visitedAt` |
| `arrivalTime`, `departureTime` | date-time \| null |
| `arrivalDelay`, `departureDelay` | integer \| null, seconds |

### Trip

| Field | Type |
|---|---|
| `id` | string |
| `foreignId`, `foreignIdSourceUrl`, `foreignIdSourceFormat` | string \| null |
| `mode` | TransportMode |
| `lineName`, `routeLongName`, `tripShortName`, `displayName` | string \| null |
| `routeColor`, `routeTextColor` | string \| null |
| `licenseName`, `licenseHumanName`, `licenseUrl`, `licenseAttribution` | string \| null |

`foreignId` is an opaque trip identifier from the sender's routing backend.
`foreignIdSourceUrl` is the base URL of the routing API it can be resolved
against (e.g. `https://api.transitous.org/api`), and `foreignIdSourceFormat`
names the protocol spoken there (currently only `"motis"`). A receiver MAY use
them to fetch the full stop sequence and route geometry from the same backend.
Both MUST be `null` when `foreignId` is `null`. Receivers MUST ignore
`foreignIdSourceFormat` values they don't recognize.

The `license*` fields describe the license of the trip's source data. If
`licenseAttribution` is set, receivers that display the trip SHOULD show it.

## Enumerations

**TravelReason:** `commute`, `business`, `leisure`, `crew`, `errand`, `other`

**TransportMode:** `WALK`, `BIKE`, `RENTAL`, `CAR`, `CAR_PARKING`,
`CAR_DROPOFF`, `ODM`, `FLEX`, `TRANSIT`, `TRAM`, `SUBWAY`, `FERRY`,
`AIRPLANE`, `SUBURBAN`, `BUS`, `COACH`, `RAIL`, `HIGHSPEED_RAIL`,
`LONG_DISTANCE`, `NIGHT_RAIL`, `REGIONAL_FAST_RAIL`, `REGIONAL_RAIL`,
`CABLE_CAR`, `FUNICULAR`, `AERIAL_LIFT`, `OTHER`, `AREAL_LIFT`, `METRO`

## Processing untrusted input

Receivers MUST ignore properties they don't recognize, at any level of the
envelope. This lets new optional fields be added without a version bump.

The envelope arrives from arbitrary remote servers. Receivers SHOULD degrade
field by field: an invalid optional field falls back to `null`/empty instead of
rejecting the post. A location without valid coordinates, or a transport post
without both stops and a trip, SHOULD be treated as a plain Note.

## Validating

```bash
npx -p ajv-cli@5.0.0 -p ajv-formats@3.0.1 ajv validate --spec=draft2020 -c ajv-formats \
  -s schema/rtb-extension.v1.schema.json -d payload.json
```

## Implementations

- [reisetagebu.ch](https://github.com/HerrLevin/reisetagebuch) (reference
  implementation) — `app/Dto/ActivityPub/Extensions/`
