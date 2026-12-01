<div align="center">

# Asset Track

**Open-source fleet telematics: Wialon and flespi tooling, tachograph files, dashcam protocols, self-hosted fleet software.**

[Website](https://theassettrack.com/) ·
[Wialon API guide](https://theassettrack.com/wialon-api/) ·
[Blog](https://theassettrack.com/blog/) ·
[Contact](mailto:info@theassettrack.com)

</div>

We build data infrastructure for Wialon partners, GPS tracking companies and fleet operators. The tools below come out of that work and are free to use.

## Projects

### Self-hosted platforms

| Project | What it is | Stack |
| --- | --- | --- |
| [**Routly**](https://github.com/assettrackhq/routly) | Fleet management and GPS vehicle tracking: live map, trips, fuel analytics, geofences, driver behaviour scoring and alerts. Takes telemetry from flespi, Traccar or any webhook. [Live demo](https://demo.routly.app) | TypeScript, Fastify, React, PostgreSQL, ClickHouse |
| [**fleet-telematics-engine**](https://github.com/assettrackhq/fleet-telematics-engine) | Headless telematics backend: GPS positions in; trips, idle, speeding, harsh driving, fuel refuels and drains, geofence visits and driver scores out, over REST, webhooks and a live event stream. Runs as one Docker image or embeds as a library; Routly runs on it. Typed client: `fleet-telematics-sdk`. | TypeScript, Fastify, PostgreSQL, ClickHouse |
| [**fleeterp**](https://github.com/assettrackhq/fleeterp) | ERP for GPS tracking companies: customers, installed trackers, SIM cards, installation jobs, invoices and subscription billing. | TypeScript, PostgreSQL |

### Libraries and developer tools

| Project | What it is | Stack |
| --- | --- | --- |
| [**dddparser**](https://github.com/assettrackhq/dddparser) | Parser for EU digital tachograph files (.ddd): driver cards and vehicle units, Gen1 to Gen2 v2, signature checks and the 561/2006 driving time check. Zero dependencies. [`npm i dddparser`](https://www.npmjs.com/package/dddparser) | TypeScript |
| [**jt808**](https://github.com/assettrackhq/jt808) | JT/T 808, JT/T 1078 and T/JSATL12 in Go: the Chinese vehicle-terminal protocol, its dashcam video extensions and the active-safety alarms of AI dashcams, with a TCP server. No dependencies. [`go get github.com/assettrackhq/jt808`](https://pkg.go.dev/github.com/assettrackhq/jt808) | Go |
| [**n9m**](https://github.com/assettrackhq/n9m) | N9M, the undocumented protocol of Streamax MDVRs and dashcams, in Go: JSON over TCP, events, telemetry and H.264 media, plus the protocol write-up it was built from. [`go get github.com/assettrackhq/n9m`](https://pkg.go.dev/github.com/assettrackhq/n9m) | Go |
| [**teltonika-codec**](https://github.com/assettrackhq/teltonika-codec) | Teltonika protocol decoder and encoder: Codec 8, 8 Extended and 16 AVL data over TCP and UDP, Codec 12/13/14 GPRS commands, ACKs, and the AVL ID list with names and units. Zero dependencies, with a CLI. [`npm i teltonika-codec`](https://www.npmjs.com/package/teltonika-codec) | TypeScript |
| [**wialon-sdk**](https://github.com/assettrackhq/wialon-sdk) | Typed client for the Wialon Remote API. Zero dependencies, runs in Node.js, edge runtimes and the browser. [`npm i wialon-sdk`](https://www.npmjs.com/package/wialon-sdk) | TypeScript |
| [**wialon-mcp**](https://github.com/assettrackhq/wialon-mcp) | MCP server and agent skill: ask questions about your Wialon fleet from Claude Code, Codex, Cursor or VS Code. Read-only. | MCP |

## Free tools

- [**DDD file viewer**](https://theassettrack.com/tools/ddd-file-viewer/): open a tachograph driver card or vehicle unit file in the browser, see the activity and 561/2006 infringements, export to Excel or CSV. Built on dddparser; the file never leaves your device.
- [**Teltonika decoder**](https://theassettrack.com/tools/teltonika-decoder/): paste a Codec 8, 8E, 16, 12 or 14 packet in hex and see the records, GPS and named IO values, or build a GPRS command. Built on teltonika-codec; runs in the browser.
- [**Teltonika AVL ID list**](https://theassettrack.com/tools/teltonika-avl-ids/): every AVL IO ID from the Teltonika data sending parameters tables, with name, size, units and multiplier, filterable by ID or device model.

## Wialon API guide

Independent, sourced notes on the Wialon Remote API, written for developers starting an integration:

[Where the docs live](https://theassettrack.com/wialon-api/) ·
[Tokens and login](https://theassettrack.com/wialon-api/token/) ·
[Error codes](https://theassettrack.com/wialon-api/errors/) ·
[Units](https://theassettrack.com/wialon-api/units/) ·
[Reports](https://theassettrack.com/wialon-api/reports/) ·
[Notifications](https://theassettrack.com/wialon-api/notifications/) ·
[TypeScript SDK](https://theassettrack.com/wialon-api/sdk/)

## Contributing

Issues and pull requests are welcome in each repository. For integration work or questions that don't fit an issue, write to [info@theassettrack.com](mailto:info@theassettrack.com).
