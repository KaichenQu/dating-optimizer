# AI Dating Profile Optimizer

An AI-powered web app that helps people get more out of their dating profiles. Paste in your bio, upload your photos, and let the AI suggest better wording, rank your pictures, and generate personalized opening lines — all in seconds.

Built by CS 5500 Group 4: Yihan Wang, Kaichen Qu, Xujing Hui, Qianni Zhang

---

## What It Does

| Feature | Description |
|---|---|
| **Bio Rewrite** | Rewrites your bio in different tones (casual, professional, bold) |
| **Photo Ranking** | Analyzes and ranks your uploaded photos from most to least appealing |
| **Conversation Starters** | Generates 3–5 personalized opening lines based on your bio |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Spring Boot (Java 21) |
| Database | MongoDB |
| AI | Claude API (Anthropic) |
| Frontend Hosting | Netlify |
| Backend Hosting | Heroku |

---

## Project Structure

```
dating-optimizer/
├── backend/      # Spring Boot REST API (Git submodule)
└── frontend/     # React web app
```

> The backend lives in a separate repository and is included here as a Git submodule.

---

## Getting Started

### Prerequisites

- Java 21+
- Maven 3.9+
- Node.js 18+ and npm (or your preferred JS package manager)
- MongoDB (local install or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)
- A [Claude API key](https://console.anthropic.com/) from Anthropic

### 1. Clone the repo (with submodules)

```bash
git clone --recurse-submodules https://github.com/your-org/dating-optimizer.git
cd dating-optimizer
```

If you already cloned without `--recurse-submodules`, run:

```bash
git submodule update --init --recursive
```

### 2. Set up the backend

See [`backend/README.md`](./backend/README.md) for the full setup guide. The short version:

```bash
cd backend
cp .env.example .env
# Fill in your MONGODB_URI and CLAUDE_API_KEY in .env
mvn spring-boot:run
```

The API will be available at `http://localhost:8080`.

### 3. Set up the frontend

See [`frontend/README.md`](./frontend/README.md) for setup instructions.

```bash
cd frontend
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.

---

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/profile/rewrite-bio` | Rewrite a dating bio |
| `POST` | `/api/profile/generate-openers` | Generate conversation starters |
| `POST` | `/api/profile/rank-photos` | Rank uploaded photos |

Full API documentation is in [`backend/README.md`](./backend/README.md).

---

## Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Open a pull request against `main`

---

## License

This project was built for CS 5500 at Northeastern University. All rights reserved by the team members listed above.
