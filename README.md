# SeaGuard

SeaGuard is a maritime operational technology (OT) security demo. It combines a browser-based network playground with a Flask backend that runs cyber-attack and defense simulations, streams results to the UI, and generates PDF reports.

The frontend lets you create a maritime network topology, choose a MAPPO or IPPO simulation, and review node state, attack events, MITRE ATT&CK techniques, the kill chain, and simulation statistics.

## Features

- Interactive network topology editor with maritime node types, vulnerabilities, and alert probabilities.
- MAPPO and IPPO simulation options.
- Live simulation updates over Socket.IO, including state, attack events, and kill-chain progress.
- Scenario save/load and PDF report generation.
- Landing, About, Contact, and user manual pages.

## Project layout

```text
SeaGuard/
├── server/                   Flask API and simulation engine
│   ├── app.py                API routes, Socket.IO events, and reports
│   ├── agents/               MAPPO and IPPO agents
│   ├── adapters/             Model, observation, and action adapters
│   ├── envs/                 CyberBattleSim environment wrappers
│   ├── models/               MAPPO model checkpoint
│   ├── scenarios/            Backend scenario and latest attack log
│   └── requirements.txt
├── src/                      React application built with Vite
│   ├── components/           Shared UI and simulation visualizations
│   └── pages/                Landing, Playground, About, Contact, Manual
├── scenarios/                Scenario data at the repository root
├── package.json              Frontend dependencies and scripts
└── vite.config.js
```

## Prerequisites

- Python 3.11 (recommended and required for the pinned CyberBattleSim dependencies).
- Git, for installing CyberBattleSim directly from its upstream repository.
- Node.js 18 or newer and npm.

Python 3.14 is not supported by the NumPy version pinned by CyberBattleSim. Use Python 3.11 for the backend virtual environment.

`server/requirements.txt` includes the backend dependencies and installs CyberBattleSim from `https://github.com/microsoft/CyberBattleSim.git`.

## Run locally

Open two terminals from the repository root.

### 1. Start the backend

```powershell
cd server
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -c "import cyberbattle; print(cyberbattle.__file__)"
python app.py
```

The server listens at `http://localhost:5000`. Start it from `server/` so model checkpoint and scenario paths resolve correctly.

To recreate an existing environment created with a different Python version:

```powershell
deactivate
Remove-Item -Recurse -Force .venv
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Start the frontend

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). The playground and contact form currently call the backend at `http://localhost:5000`.

To create a production frontend build:

```bash
npm run build
```

## Using the playground

1. Open **Playground** and add maritime nodes to the canvas.
2. Connect nodes to describe the topology. Adjust node properties in the interface as needed.
3. Choose **MAPPO** or **IPPO**, then start the demo.
4. Follow live node state, events, MITRE ATT&CK technique tags, and kill-chain progress.
5. Download a PDF report after the simulation.

The backend persists the current scenario and latest attack log under `server/scenarios/`. Running another simulation replaces the latest saved scenario/log.

## Backend API and live events

The frontend uses these backend HTTP endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/save_scenario` | Save the submitted scenario. |
| `GET` | `/load_scenario` | Load the last saved scenario. |
| `POST` | `/run_demo` | Start a simulation using the selected algorithm. |
| `GET` | `/download_report` | Generate and download a PDF report. |
| `POST` | `/contact` | Submit a message from the Contact page. |

The backend streams simulation events over Socket.IO. The playground listens for `state_update` and `demo_done`; the backend also emits `event_occurred`, `killchain_update`, `stats_update`, and simulation error events.

## Notes

- The MAPPO checkpoint is `server/models/final-torch.model` and is loaded by the backend.
- The simulation environment is backed by CyberBattleSim; the playground's maritime topology is presented in the UI and is not itself a separate CyberBattleSim installation.
- Contact form delivery depends on SMTP configuration in the backend.
