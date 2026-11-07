# tep-ihm

Web HMI for the [Tennessee Eastman lab](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman). It shows the simulated plant as a live process diagram and, next to it, the verdict of the Kubernetes supervisor. The screen design follows the principles of ANSI/ISA-101.01-2015, published internationally as IEC 63303:2024.

![Operating screen in normal operation](docs/images/dashboard-normal.png)

*Normal operation: vessels in neutral gray, streams and valves in shades of gray, no alarm on screen. Color is kept for what is abnormal.*

## What you see

| Screen | Where | What it is for |
|---|---|---|
| **Operating screen** | `/` | The plant as a live process diagram: every XMEAS next to its sensor, every XMV on its valve, five embedded control charts and alarm markers on the equipment |
| **Supervisor panel** | `⬡ K8s Supervisor` button | The verdict the [plant-supervisor](https://github.com/Green-Cinnamon-Labs/plant-supervisor) wrote in the `Plant` status: phase, cost J against the budget, targets and constraints of the active policy, and the quality of each control loop |
| **Analytics page** | `/analytics` | Capture sessions stored in SQLite, several ECharts charts with a variable picker, CSV export (see [Known gaps](#known-gaps)) |
| **Demo tours** | `▶ Demo` button | Guided tours that run without a plant: one visits every alarm point in the three severities, the other walks the seven flow groups from the feeds to the product |

![Operating screen under IDV(6), with the supervisor panel open](docs/images/dashboard-idv6.png)

*IDV(6), loss of the A feed, about 2 h after the onset: a warning (2) on the reactor pressure, an alarm (1) on the reactor level, at 95 %. The supervisor panel shows the cost at 216 $/h against a budget of 170.6, the product flow below its target and the three loops flagged for offset, so the phase is `NonCompliant`.*

## Design philosophy: ISA-101 / IEC 63303

### What the standard is

ANSI/ISA-101.01-2015 is the standard for human-machine interfaces in process automation. The IEC adopted it as the base of the international standard IEC 63303:2024, *Human machine interfaces for process automation systems*. It covers the whole life of an HMI (philosophy, style guide, design, implementation, operation), human factors, the hierarchy of displays, user interaction and performance. It does not deal with the plant model or the communication protocol: its question is how to present process information so the operator can perceive the state of the plant, diagnose a deviation and act.

The central idea is that a screen in normal operation should be calm. When everything on the screen is colorful, an alarm has to compete with the drawing. When the normal state is gray, an alarm stands out at once.

### How tep-ihm applies it

| Principle | In tep-ihm | Where |
|---|---|---|
| Normal is calm, color only for the abnormal | Vessels stay neutral gray at any temperature. The Draw.io colors are remapped to a blue-gray theme when the diagram loads | `colorizeVessel`, `_applyBlueGrayTheme` in `diagram-animator.js` |
| State shown without relying on color | Flow is the width and the shade of gray of the stream; valve opening is one of 11 gray tones, in steps of 10 % | `updateStreamGroup`, `updateActuator` |
| Alarms in graded severities, redundantly coded | Three severities, each with its own shape, number and color (square 1, triangle 2, inverted triangle 3), anchored on the equipment | `computeLocalAlarms`, `renderAlarmBadges` in `app.js`; `static/assets/sev-*.png` |
| Values with tag and unit | Each sensor shows `XMEAS(n) value unit` next to its symbol, each valve `XMV(n) value %` | `updateSensorValue` |
| Hierarchy of displays (levels 1 to 4) | The operating screen is level 2 (the process unit). Long trends and full tables moved out of it, to the analytics page (levels 3 and 4) | `/`, `/analytics` |
| Short trends embedded at level 2 | Five control charts inside the diagram, each one placed next to its unit | `SVGControlChart` in `diagram-adapter.js` |
| Semantic palette | A fixed set of CSS tokens (background, panel, line, text, data, warning, alarm...) | `:root` in `style.css` |
| Performance: display refresh is not the simulation step | The screen refreshes every 500 ms, independently of the plant step (1 simulated second per tick) and of its speed factor | `STREAM_INTERVAL_MS` |
| Training | The demo tours show the alarm points and the flow paths with no plant connected | `demo.js` |

The palette and the rules were written in a style guide for this project, based on ISA material presented at a symposium in 2016 ([plan](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/issue51_isa101_refactor/plano_mudanca_isa101.md)). The exact colors are a choice of this project, not values from the standard.

### Deviations

The HMI follows the principles of the standard; it does not claim conformance. The known deviations:

| Deviation | Why |
|---|---|
| No level 1 (plant-wide overview) | The lab has a single continuous process; level 2 already shows all of it |
| No alarm acknowledgement (ACK) or alarm list | Alarms are computed in the browser from the current values, with no state kept in the backend |
| Alarm limits are fixed in the JavaScript | They are not read from the `OperatingPolicy`, so the screen and the supervisor can disagree on what is abnormal |
| Equipment symbols are not ISA 5.1 | Draw.io has no ISA library; the symbols are custom |
| The supervisor panel marks the abnormal only with red text | `NonCompliant`, `OUT` and `degradada` lose their emphasis in grayscale (see the grayscale image below); they need a shape or symbol too |
| The supervisor panel has a dark theme | It came from an earlier version of the screen and was not moved to the gray palette |
| Alarm markers can cover the value they refer to | A marker is placed at the top right corner of its element, with no check for the label next to it |
| Some buttons use emoji icons | Kept for legibility in the lab; a production style guide would replace them |

## How the live diagram works

### From Draw.io to the browser

The diagram is not drawn in code. It is the Draw.io drawing itself, exported as SVG with a semantic id on every element (`sensor-xmeas-07`, `actuator-xmv-06`, `unit-reactor`, `stream-10-separator-out`). Changing the drawing means exporting it again; the code finds the elements by id.

```mermaid
flowchart LR
    D["Draw.io<br/>each element gets a<br/>semantic id"] -->|export SVG| S["plant-diagram.svg<br/>data-cell-id on every group"]
    S -->|"fetch, inline in the page"| A["diagram-adapter.js<br/>finds the drawable shape<br/>behind each id"]
    A --> N["diagram-animator.js<br/>applies the theme once,<br/>then the values every tick"]
    W["WebSocket<br/>xmeas[41], xmv[12]"] --> N
```

Draw.io does not export a uniform structure: a stream, a valve and a sensor are nested differently. `diagram-adapter.js` inspects each element and finds the shape to update, so the animation code only deals with ids and values. The full pipeline is described in [nota_svg_diagram_pipeline.md](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/notes/nota_svg_diagram_pipeline.md).

### Visual encoding

| Element | Signal | Encoding | Why |
|---|---|---|---|
| Stream | flow (XMEAS) | Line width from 1.5 to 4 px and gray from dark to light with the flow; faded when there is no flow | Direction and magnitude of flow are visible without color |
| Valve | opening (XMV, %) | 11 discrete gray tones, from dark (closed) to light (open) | Discrete steps are easy to tell apart and do not flicker with noise |
| Sensor | measurement (XMEAS) | Tag, value and unit next to the symbol | The operator reads the number where the measurement is |
| Vessel | — | Always neutral gray | A temperature gradient would be decorative color, which the standard avoids |
| Alarm | limit crossed | Marker with shape, number and color by severity, on the equipment | Abnormal stands out, and is still readable in grayscale |

### Embedded control charts

`SVGControlChart` is a small chart drawn inside the diagram, next to its unit. Each one shows a bar with the current value, a trail with the last 15 samples, markers for the minimum, mean and maximum, and a tooltip that explains the relation in TEP terms. Each chart pairs a measurement with the valve that controls it, so cause and effect are seen together:

| Chart | Measurement | Manipulated variable |
|---|---|---|
| Reactor temperature | XMEAS(9) | XMV(10), reactor cooling water |
| Reactor pressure | XMEAS(7) | XMV(6), purge valve |
| Separator level | XMEAS(12) | XMV(7), separator underflow |
| Stripper | XMEAS(15) level, XMEAS(18) temperature | XMV(8), stripper product |
| Purge balance | purge/recycle ratio, derived from XMEAS(10) / XMEAS(5) | XMV(6), purge valve |

### Alarms

`computeLocalAlarms` checks the current XMEAS against graded limits per variable and returns markers in three severities: advisory (3), warning (2) and alarm (1). For the reactor pressure, for example, the limits are 2780, 2870 and 2940 kPa, below the 3000 kPa emergency shutdown. Each marker is placed from the bounding box of its element in the SVG, so it follows zoom and pan. If the plant enters emergency shutdown, a red banner appears at the top of the screen.

![The same IDV(6) screen in grayscale](docs/images/dashboard-idv6-grayscale.png)

*The same screen in grayscale, one of the checks in the style guide. The alarm markers are still found by their shape and number. The supervisor panel fails the check: its abnormal states were only red (see [Deviations](#deviations)).*

## Architecture

```mermaid
flowchart LR
    P["tep-plant<br/>OPC UA :4840"] -->|"batched Read<br/>every 500 ms"| B
    K["Kubernetes API<br/>Plant status"] -->|watch| B
    subgraph B["tep-ihm backend (FastAPI)"]
        direction TB
        WS["WebSocket broadcast"]
        DB[("SQLite<br/>capture sessions")]
    end
    B -->|"ws://.../ws"| UI["Browser<br/>operating screen"]
    B -->|HTTP| AN["Browser<br/>/analytics"]
```

1. The backend browses the plant's `Signals` folder once, then reads the 41 XMEAS, the 12 XMV and the shutdown flag in a single batched `Read` every `STREAM_INTERVAL_MS`.
2. Each snapshot goes to every browser connected to the WebSocket. Both sides reconnect on their own, so the HMI can start before the plant.
3. In parallel, a watch on the Kubernetes API follows the `Plant` resource and pushes its status to the supervisor panel. The HMI never talks to the supervisor directly; it only reads the verdict the supervisor wrote.
4. When a capture session is active, the backend also stores the selected variables in SQLite for the analytics page.

| Layer | Technology |
|---|---|
| Backend | FastAPI + Uvicorn (Python 3.11+) |
| Plant client | asyncua (OPC UA) |
| Supervisor client | kubernetes (Python client, watch) |
| Storage | SQLite |
| Operating screen | Plain HTML, CSS and JavaScript; inline SVG |
| Analytics page | ECharts 5 |

## Running

### With the whole lab (Docker)

The [tep-lab](https://github.com/Green-Cinnamon-Labs/tep-lab) repository starts the plant, the historian and this HMI with Docker Compose, and the supervisor in Kind:

```bash
cd tep-lab/local
bash build-images.sh
docker compose up -d
bash setup.sh          # Kind cluster + supervisor, for the supervisor panel
```

Open `http://localhost:8080`.

### Native (for development)

```bash
poetry install
poetry run python src/server.py
```

The plant must be reachable at `OPCUA_ENDPOINT` (in `tep-plant`: `cargo run --features opcua`). Without a cluster, set `K8S_ENABLED=false`; the supervisor panel then shows `offline`.

### Replaying a CSV

With `CSV_REPLAY=<path>`, the backend reads a recorded run in a loop instead of connecting to the plant. Useful to work on the screen with no plant running.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `OPCUA_ENDPOINT` | `opc.tcp://127.0.0.1:4840/tep/server/` | Plant OPC UA endpoint |
| `STREAM_INTERVAL_MS` | `500` | Plant read and screen refresh interval |
| `PORT` | `8080` | HTTP port |
| `CSV_REPLAY` | empty | Path of a CSV to replay instead of the plant |
| `K8S_ENABLED` | `true` | Follow the `Plant` resource in Kubernetes |
| `K8S_SERVER` | empty | API server URL, e.g. `https://host.docker.internal:6443` from a container |
| `K8S_NAMESPACE` | `default` | Namespace of the `Plant` |
| `K8S_CR_NAME` | `tep` | Name of the `Plant` |
| `SQLITE_DB_PATH` | `data/sessions.db` in the repository | SQLite file for the capture sessions |
| `RECORD_CSV_PATH` | `/data/recording.csv` | CSV written by `/recording/*` |

## HTTP endpoints

| Method | Path | What it does |
|---|---|---|
| WS | `/ws` | Stream of plant snapshots |
| GET | `/supervisor` | Last supervisor state read from Kubernetes |
| POST | `/api/reconnect` | Retry the plant connection after the retries ran out |
| GET, POST, DELETE | `/api/sessions...`, `/api/capture/...`, `/api/history` | Capture sessions, their charts and their data (analytics page) |
| GET | `/api/sessions/{id}/export` | Session as CSV |
| POST, GET | `/recording/start`, `/recording/stop`, `/recording/reset`, `/recording.csv` | Raw CSV recording |
| POST | `/simulation/control`, `/simulation/speed`, `/disturbances/*` | Kept for the header buttons; not wired to the plant yet (see below) |

## Project structure

```
tep-ihm/
├── src/
│   ├── server.py              # FastAPI: OPC UA client, Kubernetes watch, WebSocket, HTTP API
│   └── persistence.py         # SQLite capture sessions
├── static/
│   ├── dashboard/             # operating screen
│   │   ├── index.html
│   │   ├── style.css          # ISA-101 palette (CSS tokens)
│   │   ├── diagram-adapter.js # finds the shapes behind each id; SVGControlChart
│   │   ├── diagram-animator.js# theme, streams, valves, sensors, vessels, chart instances
│   │   ├── app.js             # WebSocket, alarms, supervisor panel, header controls
│   │   └── demo.js            # demo tours
│   ├── analytics/             # /analytics (ECharts)
│   └── assets/                # plant-diagram.svg, severity icons
├── docs/images/               # screenshots used in this README
├── Dockerfile
└── pyproject.toml
```

## Known gaps

- **Simulated time is not read.** The plant publishes `clock.t_h`, but the HMI does not read it: the header shows `t = N/A`. Since capture sessions and the raw CSV are indexed by simulated time, both discard every sample when the source is the live plant; today they only work in CSV replay mode.
- **Header controls do not reach the plant.** The plant already exposes `control.pause`, `control.resume`, `control.reset`, `control.set_speed` and `disturbance.idvN` over OPC UA, but `/simulation/*` and `/disturbances/*` still only answer `unsupported`. Until they are wired, use an OPC UA client such as UaExpert.
- **The Solver panel shows a value nobody measured.** With the live plant there is no derivative norm, and the panel shows `0.00e+0 / Steady-state` anyway.
- **Alarm limits live in the JavaScript** (see [Deviations](#deviations)).
- **Leftovers of the previous screen.** Hidden Chart.js canvases and a temperature-colored `updateUnit` remain in the code but are not used.

## Further reading

- [ISA-101 change plan](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/issue51_isa101_refactor/plano_mudanca_isa101.md): how the previous screen was assessed against the standard, and the steps of the redesign (in Portuguese)
- [Alarm inventory](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/issue51_isa101_refactor/alarmes_tep.md) and [chart redesign](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/issue51_etapa4a_refactor/chart_redesign_proposal.md) (in Portuguese)
- [From Draw.io to the browser](https://github.com/Green-Cinnamon-Labs/spec-tennessee-eastman/blob/main/docs/notes/nota_svg_diagram_pipeline.md) (in Portuguese)
- ANSI/ISA-101.01-2015, *Human Machine Interfaces for Process Automation Systems*; IEC 63303:2024, *Human machine interfaces for process automation systems*
