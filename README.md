# Code-Review-AI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-Backend-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![Gemini AI](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google)](https://ai.google.dev/)

Full-stack **AI-powered Code Review Workspace** combining a **React + Vite + Prism.js** syntax-highlighted editor on the frontend with an **Express + Google Generative AI (Gemini)** code analysis API on the backend.

---

## Features

- **Interactive Code Editor**: Write or paste source snippets with syntax highlighting (`react-simple-code-editor` + `prismjs` Tomorrow theme).
- **Markdown + Code Highlighted Reviews**: Renders structured AI feedback, bug catches, complexity suggestions, and refactored patches via `react-markdown` + `rehype-highlight`.
- **Dedicated Gemini Review Service**: Express API (`Backend/src/routes/ai.routes.js`, `ai.controller.js`, `ai.service.js`) powered by `@google/generative-ai`.

---

## Repository Structure

```text
Code-Review/
├── Backend/
│   ├── server.js
│   ├── package.json
│   └── src/
│       ├── app.js
│       ├── controllers/ai.controller.js
│       ├── routes/ai.routes.js
│       └── services/ai.service.js
└── Frontend/
    ├── index.html
    ├── package.json
    └── src/App.jsx
```

---

## Setup & Usage

### 1. Backend
```bash
cd Backend
npm install
# Create Backend/.env with GOOGLE_GEMINI_KEY=your_api_key
node server.js
```

### 2. Frontend
```bash
cd Frontend
npm install
npm run dev
```

---

## License

MIT License — Copyright (c) 2026 Yogesh Kumar. See [LICENSE](LICENSE).
