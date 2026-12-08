<p align="center">
  <img src="docs/readme/banner.png" alt="Jarvis Copilot: one assistant across every device you own, running on your own server" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/server-Python%203.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python server">
  <img src="https://img.shields.io/badge/iPhone%20%C2%B7%20Watch%20%C2%B7%20CarPlay-SwiftUI-F05138?style=flat-square&logo=swift&logoColor=white" alt="iPhone, Watch and CarPlay in SwiftUI">
  <img src="https://img.shields.io/badge/Mac-notch%20island-000000?style=flat-square&logo=apple&logoColor=white" alt="Mac notch island">
  <img src="https://img.shields.io/badge/Windows-.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="Windows app on .NET 8">
  <img src="https://img.shields.io/badge/web-no%20build%20step-2DD4BF?style=flat-square" alt="Web UI with no build step">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#a-look-around">A look around</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-fits-together">How it fits together</a> ·
  <a href="#repo-map">Repo map</a> ·
  <a href="#development">Development</a>
</p>

Jarvis Copilot is a personal assistant you run yourself. You talk to it from your phone, your watch, your car, your desk or a pair of glasses, and it answers as one assistant that knows your calendar, your devices and what you asked it yesterday. One server holds the conversations, the memory and the tools, so a chat you start in one place is live in every other.

It is built for everyday things first: planning a trip, the morning briefing, a grocery list while you cook, unlocking the car, starting a workout, turning on the porch lights. It also happens to be very good at watching your coding agents, which is one section below, not the point of the page.

It is a fork of [Hermes Agent](https://github.com/NousResearch/hermes-agent), so everything Hermes does (skills, cron jobs, memory, the messaging gateway, the tool system) still works. This repo adds the voice assistant, the native apps, the device and wearable layer, and the agent tracking.

> **Note:** the code in this repository is an older snapshot from 2026-11-24. Some of what this page describes is newer and is not in it yet.

<p align="center">
  <img src="docs/readme/web-chat.png" alt="The web chat planning a Kyoto trip: calendar and web lookups, a four-day plan in a table, and an offer to text it that shows the message first" width="100%">
</p>

## What it does

| | |
| --- | --- |
| **Talk to it anywhere** | Realtime voice on the iPhone, Apple Watch, CarPlay, the Mac's notch, the PC and a small desk pod with its own wake word. Speaking over it interrupts it, and the reply is highlighted word by word as it is spoken. |
| **It asks before it sends** | A text, a call, an email or a message is shown to you first, on whatever device you are on. Unlocking a car or a computer goes through Face ID. |
| **One assistant, all your devices** | Paired phones and computers become its hands: open an app, read what's on screen, control music, wake or unlock the Mac or PC from your phone, fling a link or a photo from one device to another. |
| **Wearables and health** | Rings, a band, smart glasses and the watch feed one Health view: Body Battery, sleep, goals, workouts with live heart rate, strength sets, GPS routes, habits. Workouts and weigh-ins sync to Apple Health. |
| **Car and home** | Lock, start and climate for the car, a dashcam that uploads on its own, a door alarm, lights, and Home Assistant behind it. |
| **On your Lock Screen** | Live Activities and the Dynamic Island for a voice reply, a run, a rest timer or a job in progress; widgets and Control Center buttons you design yourself. |
| **Flows** | A request you repeat becomes saved steps that run with no model: tools, if/else, waits and speech, started by a phrase, a schedule or an event. |
| **It remembers** | Memory across chats, daily briefings, and recall of what you told it, on your server. |
| **Coding agents too** | Every Claude Code and Codex session on your computers in one list, with approvals from your phone. |

## A look around

### On the iPhone

<table>
  <tr>
    <td width="25%"><img src="docs/readme/ios-voice.png" alt="The voice screen: Jarvis reading out the morning, with the orb"></td>
    <td width="25%"><img src="docs/readme/ios-chat.png" alt="A chat planning a trip, with calendar, weather and web lookups"></td>
    <td width="25%"><img src="docs/readme/ios-health.png" alt="The Health tab with time awake and the Body Battery card"></td>
    <td width="25%"><img src="docs/readme/ios-car.png" alt="The car page: a 3D model, range, and Unlock, Climate, Start and Trunk"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Voice</b><br>ask out loud, hear it back</sub></td>
    <td align="center"><sub><b>Chat</b><br>the same conversation as the web</sub></td>
    <td align="center"><sub><b>Health</b><br>from your ring, band and watch</sub></td>
    <td align="center"><sub><b>Car</b><br>hold to unlock, start or cool it</sub></td>
  </tr>
</table>

### Without opening the app

A voice reply, a run, a rest timer between sets or "turn on the porch lights" show up as Live Activities and in the Dynamic Island. Your wearables, glasses and car sit together under Devices.

<table>
  <tr>
    <td width="33%"><img src="docs/readme/ios-widgets.png" alt="Live Activities: a run with heart rate and distance, a spoken reply, a rest timer for squats and a lights action"></td>
    <td width="33%"><img src="docs/readme/ios-devices.png" alt="Devices, Wearables: smart glasses and a car with their 3D models"></td>
    <td width="33%"><img src="docs/readme/web-mobile.png" alt="The web UI on a phone-sized screen"></td>
  </tr>
  <tr>
    <td align="center"><sub>Live Activities and the Dynamic Island</sub></td>
    <td align="center"><sub>Wearables, glasses and the car in one place</sub></td>
    <td align="center"><sub>The web UI works on any phone too</sub></td>
  </tr>
</table>

### The notch on the Mac

Jarvis lives in the notch. Hold the talk key and a small orb drops down to listen; let go and it answers. Click the orb for the full voice stage, or type in the chat. When something needs you, the notch opens by itself. (Recorded from `Jarvis --demo-reel`, which plays made-up sessions.)

<p align="center">
  <img src="docs/readme/mac-notch.gif" alt="The Mac notch island: sessions, an approval card, a question, the chat, the small hold-to-talk orb and the full voice stage" width="720">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/readme/mac-voice.png" alt="The voice stage in the notch with the orb"></td>
    <td width="50%"><img src="docs/readme/mac-approval.png" alt="An approval card in the notch with Allow, Always and Deny"></td>
  </tr>
  <tr>
    <td align="center"><sub>Click the orb, say "Hey Jarvis", or hold the talk key</sub></td>
    <td align="center"><sub>Say yes or no without leaving what you're doing</sub></td>
  </tr>
</table>

### Every device you've paired

Phones, computers and the desk pod pair with your server, each with the skills you grant it. That is what lets one request cross devices: "send what's on my Mac's screen to my phone", "wake the PC and start the game".

<p align="center">
  <img src="docs/readme/web-devices.png" alt="The Devices page: an iPhone, a Mac, a gaming PC, a kitchen pod and a second phone, each online with its granted skills" width="100%">
</p>

### Windows

The same island and voice on the PC, plus a stats dashboard for a side monitor (GPU, CPU, power, temperatures, fans, network, disk), lighting control and game streaming to your other devices.

<p align="center">
  <img src="docs/readme/windows-stats.png" alt="The Windows stats dashboard with GPU, CPU, graphics card, power, memory, temperature, cooling, network and disk tiles" width="100%">
</p>

### Flows

Things you ask for the same way every morning don't need a model. A flow is a list of steps Jarvis runs directly, and it hands over to the model only if a step fails.

<p align="center">
  <img src="docs/readme/web-flows.png" alt="The flow editor: phrases that start a flow, a schedule, and steps with a tool call, an if/else and speech" width="100%">
</p>

### Coding agents, from anywhere

One list for every Claude Code and Codex session on your Mac, PC and server, with your plan usage. Open one to read it as it happens, see its subagents, reply, attach files or approve a command, from the web, the phone or the notch.

<p align="center">
  <img src="docs/readme/web-agents.png" alt="The Agents tab: plan usage rings, a session waiting for approval, and a live session with a diff and a running subagent" width="100%">
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/readme/ios-agents.png" alt="Agents on the iPhone: plan usage, a session that needs you, and projects" width="320"></td>
    <td width="50%" align="center"><img src="docs/readme/ios-agent-session.png" alt="One agent session on the iPhone with a file edit, a running command and a subagents bar above the reply box" width="320"></td>
  </tr>
</table>

## Install

Clone the repository, then run the installer:

### Server (Linux, macOS or WSL2)

```bash
git clone https://github.com/Th3-H4xx0r/jarvis-copilot ~/JarvisCopilot
~/JarvisCopilot/scripts/install-jarviscopilot.sh
```

### Server (Windows PowerShell)

```powershell
git clone https://github.com/Th3-H4xx0r/jarvis-copilot $HOME\JarvisCopilot
& $HOME\JarvisCopilot\scripts\install-jarviscopilot.ps1
```

The installer creates `.venv/`, installs the core, the voice extras and the web UI's dependencies, and makes a self-signed TLS certificate in `~/.jarviscopilot/webui-tls/` so the microphone works over your LAN. Running it again updates the code and never touches your config, skills, sessions or credentials in `~/.jarviscopilot/`.

### First run

```bash
# 1. Sign in to a model provider (ChatGPT shown; any supported provider works)
~/JarvisCopilot/.venv/bin/jarviscopilot auth add openai-codex --type oauth --no-browser

# 2. Pick the model
~/JarvisCopilot/.venv/bin/jarviscopilot model openai-codex

# 3. Start the web UI (0.0.0.0:8787, TLS)
~/JarvisCopilot/scripts/launch-webui.sh        # Linux / macOS
~/JarvisCopilot/scripts/launch-webui.ps1       # Windows PowerShell
```

Open **https://localhost:8787**, or **https://&lt;your-LAN-ip&gt;:8787** from another device. The first visit warns that the certificate is self-signed; proceed once and the voice features work.

### Pair a computer (jc-client)

The desktop client lets the agent run skills on that computer, reports its coding sessions to the Agents tab, and powers the notch (Mac) and the island (Windows).

```bash
~/JarvisCopilot/desktop_client/installers/install-mac.sh      # macOS
~/JarvisCopilot/desktop_client/installers/install-linux.sh    # Linux
```

```powershell
& $HOME\JarvisCopilot\desktop_client\installers\install-windows.ps1
```

```bash
jarviscopilot pair      # on the server: prints a 6-character code
jc-client pair          # on the computer: enter the server URL and that code
```

`jc-client update` keeps it current. More in [`desktop_client/README.md`](desktop_client/README.md).

### The apps

| App | Where | Build |
| --- | --- | --- |
| iPhone, Watch, CarPlay, widgets | [`ios_app/`](ios_app) | `ios_app/scripts/build.sh`; `ios_app/scripts/release.sh` publishes an over-the-air update to your own server |
| Mac (notch island, voice) | [`mac_app/`](mac_app) | `mac_app/build-app.sh` |
| Windows (island, PC Stats) | [`windows_app/`](windows_app) | `windows_app/scripts/package.ps1` |

Each app updates itself from your server once a newer build is published with [`scripts/publish-app-update.sh`](scripts/publish-app-update.sh).

## How it fits together

```mermaid
flowchart LR
    subgraph You
        Web[Web UI]
        Phone[iPhone · Watch · CarPlay]
        Wear[Rings · band · glasses · pod]
        Mac[Mac notch]
        PC[Windows island]
    end
    subgraph Server["Your server"]
        UI[Web UI + API]
        Agent[Agent loop<br>tools · memory · skills · flows]
        Track[Agent tracking<br>sessions · approvals · usage]
    end
    subgraph Computers["Your computers"]
        JC[jc-client]
        CC[Claude Code · Codex]
    end
    Models[(Model providers)]
    Web & Phone --> UI
    Wear --> Phone
    Mac & PC --> JC
    JC <--> UI
    CC -- hooks --> JC
    UI --> Agent --> Models
    UI --> Track
    Agent -- device skills --> JC
```

- **The server** runs the agent loop and keeps every chat, so any device can pick one up mid-reply.
- **The iPhone** is the hub for wearables: rings, bands and glasses connect to it, and it reports what they measure and runs what Jarvis asks of them.
- **jc-client** is the link from a computer to the server: it relays the coding agents' hooks, runs device skills, and feeds the notch and the island.
- **Approvals** travel the other way: a command an agent wants to run shows on your phone, the notch and the web at once, and the first answer wins.

## Configuration

Everything lives under `~/.jarviscopilot/`:

- `config.yaml`: model provider, personality, voice engine, cron and the rest of the settings
- `.env`: API keys only
- `SOUL.md`: the assistant's identity
- `skills/`: skills the agent has written
- `logs/`: `agent.log`, `errors.log`, `gateway.log`

Most of it can be changed in Settings on any device. Voice engines (`edge`, `openai`, `elevenlabs`, `gemini`, `piper`, `fish-audio`) are picked under Settings → Voice.

## Repo map

| Path | What is there |
| --- | --- |
| [`run_agent.py`](run_agent.py), [`agent/`](agent), [`tools/`](tools) | The agent loop, its internals and the tools |
| [`webui/`](webui) | The web UI and the API every app uses |
| [`ios_app/`](ios_app) | iPhone, Watch, CarPlay, widgets, Live Activities |
| [`mac_app/`](mac_app) | The Mac app and the shared voice library |
| [`windows_app/`](windows_app) | The Windows app, PC Stats and its services |
| [`desktop_client/`](desktop_client) | jc-client: pairing, device skills, agent hooks |
| [`gateway/`](gateway), [`cron/`](cron), [`plugins/`](plugins), [`skills/`](skills) | Messaging platforms, scheduled jobs, plugins and bundled skills |
| [`jarvis_power/`](jarvis_power), [`jarvis_pod/`](jarvis_pod) | Built-in integrations you can switch off, and the ESP32 voice pod's firmware |
| [`docs/readme/`](docs/readme) | The images on this page, all made with invented data |

[`AGENTS.md`](AGENTS.md) is the development guide for people and coding agents working in this repo.

## Development

```bash
source .venv/bin/activate
scripts/run_tests.sh                      # the Python suite, the way CI runs it
scripts/run_tests.sh -j 1 webui/tests/    # web UI tests share one test server
node --test webui/static/*.test.js        # web front-end tests
mac_app/build-app.sh --test               # Mac app
cd ios_app && scripts/test.sh             # iPhone app (simulator)
cd windows_app && dotnet test Jarvis.Tests
```

## Credits

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) by [Nous Research](https://nousresearch.com): the agent core, tool system, memory, cron scheduler and gateway
- [hermes-webui](https://github.com/nesquena/hermes-webui) by [nesquena](https://github.com/nesquena): the web UI this one grew from
- [coucou](https://github.com/Louis-CFM/coucou): the idea of tracking coding agents through their hooks

## License

MIT, the same as upstream. See [LICENSE](LICENSE).
