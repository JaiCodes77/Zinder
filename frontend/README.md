# Zinder frontend

React 19, TypeScript, and Vite UI for Zinder. It talks only to the API gateway.

Setup, architecture, and the API are in the [repository README](../README.md).

```bash
npm install
cp .env.example .env
npm run dev    # http://localhost:5173
npm test
```

Open the app on the same host as `VITE_API_BASE` (`127.0.0.1` in `.env.example`) so the session cookie is sent.
