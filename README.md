# CivicConnect AI

CivicConnect AI is a citizen-facing web application for discovering Indian government welfare schemes. Citizens can browse and filter schemes, save schemes, and ask an AI guide questions about possible benefits. An administration area provides sample management workflows for schemes, categories, and policy documents.

This repository contains a runnable React and Express demonstration app, plus separate DBMS coursework materials for a Flask backend, MySQL schema, ChromaDB, and project reports. The quick-start application runs on the React/Express implementation described below.

## Features

- Browse and search sample government schemes by category and citizen profile.
- Ask the AI guide questions about scheme eligibility and benefits.
- View suggested schemes and the sample document excerpts used to ground responses.
- Save and remove bookmarked schemes.
- Use administration screens for sample scheme, category, and document workflows.
- Run the web app with or without a Gemini API key; without a key, the server uses its built-in response fallback.

## Technology

| Area | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Styling and UI | Tailwind CSS, custom CSS, Lucide icons, Motion |
| Runnable API server | Node.js, Express, TypeScript via `tsx` |
| Optional AI generation | Google Gemini API (`@google/genai`) |
| Supporting coursework backend | Python, Flask, Flask-CORS |
| Database coursework | MySQL-compatible SQL scripts |
| Vector search coursework | ChromaDB and Sentence Transformers |

## Getting Started

### Requirements

- Node.js compatible with Vite 8 (Node.js 20.19+ or 22.12+ recommended).
- npm.
- A Gemini API key is optional. Without one, the app uses a built-in fallback response.

### Install and run

From the repository root:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To enable Gemini responses, create a local `.env` file based on `.env.example` and set `GEMINI_API_KEY` to your own key. Keep secrets out of commits. The app can also run without this key.

### Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Express server with Vite development middleware on port 3000. |
| `npm run lint` | Run the TypeScript compiler without emitting files. |
| `npm run build` | Build the frontend and bundle the production Express server into `dist/`. |
| `npm run start` | Start the built production server. Run `npm run build` first. |
| `npm run preview` | Start Vite's static preview server for the built frontend. |

## How the Runnable App Works

The React frontend is under `src/`. During development, `server.ts` serves the frontend through Vite and implements the app's `/api` endpoints. Sample schemes, categories, document metadata, and text chunks are initialized from `src/data/schemes.ts`.

The Express implementation currently stores application data in memory. Changes made through the app are not persisted across server restarts, and this server does not connect to the MySQL or ChromaDB coursework components. The chat endpoint ranks its bundled sample chunks using simple text matching and can optionally pass the selected context to Gemini; it is a demonstration flow, not a production semantic-search pipeline.

### Main API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Report server status. |
| `GET` | `/api/schemes` | List and filter schemes. |
| `GET`, `POST`, `PUT`, `DELETE` | `/api/schemes` and `/api/schemes/:id` | Read and manage sample schemes. |
| `GET`, `POST` | `/api/categories` | Read and add sample categories. |
| `GET` | `/api/documents` | List sample policy document metadata. |
| `POST` | `/api/documents/upload` | Add a document to the sample dataset. |
| `GET`, `POST`, `DELETE` | `/api/bookmarks` and `/api/bookmarks/:id` | Read and manage saved schemes. |
| `GET`, `POST` | `/api/feedback` | Read and submit feedback. |
| `POST` | `/api/chat` | Get a scheme recommendation and response. |
| `POST` | `/api/dataset/reset` | Restore the in-memory sample dataset. |

## Supporting Coursework Components

The `CivicConnectAI/` directory contains the separate DBMS and vector-database project materials:

- `database/` contains SQL scripts to create the database and tables, load sample data, and run example queries. **The first script drops and recreates `civicconnect_db`; do not run it against a database whose contents you need to keep.**
- `backend/` contains a Flask application, configuration, PDF processing, and ChromaDB service code. Its `app.py` imports `backend/routes/` modules that are not present in this checkout, so the Flask service is not independently runnable as committed.
- `chromadb/vector_store.py` is a standalone vector-store initialization and sample-ingestion script. The Python requirements are listed in `backend/requirements.txt`.
- `reports/` contains the design, implementation, vector database/RAG reports, and viva questions and answers.

These coursework components are separate from the Express server used by `npm run dev`.

## Repository Structure

```text
CivicConnect-AI/
├── .env.example
├── .gitignore
├── index.html
├── metadata.json
├── package.json
├── package-lock.json
├── server.ts
├── tsconfig.json
├── vite.config.ts
├── src/
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   ├── types.ts
│   ├── components/
│   │   ├── AdminPortal.tsx
│   │   ├── AIChatRAG.tsx
│   │   ├── CitizenPortal.tsx
│   │   ├── Navbar.tsx
│   │   └── SignInModal.tsx
│   ├── data/
│   │   ├── prompts.ts
│   │   └── schemes.ts
│   └── services/
│       └── api.ts
└── CivicConnectAI/
    ├── README.md
    ├── backend/
    │   ├── app.py
    │   ├── config.py
    │   ├── requirements.txt
    │   ├── services/
    │   │   └── chromadb_service.py
    │   └── utils/
    │       └── pdf_processor.py
    ├── chromadb/
    │   └── vector_store.py
    ├── database/
    │   ├── 01_create_database.sql
    │   ├── 02_create_tables.sql
    │   ├── 03_sample_dataset.sql
    │   └── 04_queries.sql
    └── reports/
        ├── DA1_Design_Report.md
        ├── DA2_Implementation_Report.md
        ├── DA3_VectorDB_RAG_Report.md
        └── Viva_Questions_Answers.md
```

Generated output such as `dist/` and installed dependencies such as `node_modules/` are excluded from the repository.

## Database Coursework Setup

To create the sample MySQL database, run the scripts from the `CivicConnectAI/` directory in order:

```bash
mysql -u root -p < database/01_create_database.sql
mysql -u root -p civicconnect_db < database/02_create_tables.sql
mysql -u root -p civicconnect_db < database/03_sample_dataset.sql
```

The runnable Express app does not require MySQL. The SQL scripts are provided for the database coursework and are not wired into the app's API.

## Python Coursework Dependencies

The Python dependency list is in `CivicConnectAI/backend/requirements.txt`. To create an isolated environment and install those dependencies:

```bash
python -m venv .venv
```

Activate the virtual environment, then run:

```bash
python -m pip install -r CivicConnectAI/backend/requirements.txt
```

The Flask entry point needs the missing route modules noted above before it can be launched. Keep database passwords and API keys in local environment variables; do not commit secrets.

## Reports

- [DA1 Design Report](CivicConnectAI/reports/DA1_Design_Report.md)
- [DA2 Implementation Report](CivicConnectAI/reports/DA2_Implementation_Report.md)
- [DA3 VectorDB and RAG Report](CivicConnectAI/reports/DA3_VectorDB_RAG_Report.md)
- [Viva Questions and Answers](CivicConnectAI/reports/Viva_Questions_Answers.md)
