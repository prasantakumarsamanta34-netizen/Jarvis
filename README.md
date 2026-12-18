# JARVIS

A futuristic AI assistant interface built with React, TypeScript, and Vite. The app combines a sci-fi HUD, voice/audio utilities, face-login UI, visualization components, and Gemini-powered assistant features.

## Requirements

- Node.js 18+
- A Gemini API key for AI-powered features

## Local development

```bash
npm install
cp .env.example .env.local
# Edit .env.local and set GEMINI_API_KEY
npm run dev
```

Then open the local URL printed by Vite (typically `http://localhost:3000`).

## Production build

```bash
npm run build
npm run preview
```

## Project structure

- `App.tsx` — main application shell and assistant experience
- `components/` — HUD, visualizer, login, and terminal UI components
- `services/` — assistant service integrations
- `utils/` — audio and supporting utilities

## Security

Never commit `.env`, `.env.local`, or real API keys. Use `.env.example` as the template for local configuration.
