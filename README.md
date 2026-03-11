# AI Companion

AI Companion is a privacy-first local companion concept that combines chat, voice, avatar rendering, and memory. The repo is split between a Rust backend and a lightweight frontend.

## Repo layout

- `backend/`: Rust service layer
- `frontend/`: Vite app for the companion UI

## Goals

- Local LLM-backed conversation
- Voice input and output
- Visual avatar presentation
- Persistent conversation and personality state

## Quick start

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Backend:

```bash
cd backend
cargo run
```
