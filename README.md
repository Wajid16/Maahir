<div align="center">

<img src="flutter_app/assets/logo_premium.png" width="120" alt="Maahir logo" />

# Maahir ماہر

**A multi-agent AI service orchestrator for Pakistan's informal economy.**
Ask for a plumber, electrician, tutor or beautician in Urdu, Roman Urdu or English, and a team of AI agents finds, matches and books the right local provider.

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

*Google AI Seekho 2026 Hackathon, Challenge 2 submission*

</div>

---

## The problem

Plumbers, electricians and tutors in Pakistan mostly find work through scattered WhatsApp messages and phone calls. Customers struggle to find someone reliable nearby, and providers miss jobs.

## What Maahir does

| | |
|---|---|
| 🗣️ **Understands natural requests** | *"Mujhe kal subah G-13 mein AC technician chahiye"* becomes service, location, time and urgency |
| 🔎 **Finds and ranks providers** | Matches by sector, rating and availability, and gives each a match score |
| 📅 **Books and prices** | Simulates the booking slot and gives a price estimate |
| 🔔 **Follows up** | Plans a reminder and feedback message after the job |
| 🧠 **Shows its reasoning** | Streams each agent's steps live, so the user can watch how the request was handled |

## How it works

```mermaid
flowchart LR
    U[User request<br/>Urdu / Roman Urdu / English] --> API[FastAPI<br/>/api/chat_stream]
    API --> SUP[Supervisor agent]
    SUP --> PL[Planner agent]
    SUP --> DM[Discovery + match agent]
    SUP --> BK[Booking simulation agent]
    SUP --> FU[Follow-up agent]
    DM --> T1[(Provider data<br/>Firestore mock)]
    DM --> T2[Maps tools]
    BK --> T3[Pricing + scheduling tools]
    FU --> T4[Notification tools]
    SUP -.->|Server-Sent Events| UI[App shows live<br/>reasoning trace]
```

The backend is built with **Google ADK (Agent Development Kit)** on Gemini via Vertex AI. Each agent uses its own tools (pricing, scheduling, maps, notifications, disputes), and the API streams every step back to the app as Server-Sent Events.

## Repository layout

```
Maahir/
├── backend/
│   ├── main.py          # FastAPI server: chat, streaming chat, health, trace, dispute
│   ├── agents/          # supervisor, planner, discovery + match, booking, follow-up
│   ├── tools/           # pricing, scheduling, maps, notifications, disputes, data
│   ├── tests/           # intent, pipeline and streaming tests
│   └── Dockerfile       # container for Cloud Run
├── flutter_app/         # mobile client used for the hackathon demo
└── docs/
```

## Run the backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env   # set your GCP project, region and keys
python main.py            # serves the API locally
```

Check it with `GET /api/health`, then send a request to `POST /api/chat` or `POST /api/chat_stream`.

## Run the app

```bash
cd flutter_app
flutter pub get
flutter run
```

The app can run in a mock streaming mode that replays the agent pipeline without the backend, which was used for the hackathon demo. Ready-made Android builds are on this repo's Releases page.

## Limits of the prototype

- Provider data is a static set of Islamabad sectors (G-13, F-8 and others), not a live database.
- Payments are not integrated; the prototype assumes cash on delivery.
- Booking is simulated; a real version needs a provider-side app to accept jobs.
- Voice input uses the phone's built-in speech recognition, so Urdu accuracy depends on the device.

## Author

Built by **Wajid Javed**, AI Automation Engineer in Lahore. [LinkedIn](https://www.linkedin.com/in/wajid-javed160/) · [GitHub](https://github.com/Wajid16)

## License

MIT, see [LICENSE](LICENSE).
