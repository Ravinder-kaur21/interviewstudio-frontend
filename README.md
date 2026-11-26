# Interview Studio frontend

React and Vite frontend for Interview Studio.

## Development

Run `npm install` and `npm run dev`, then open the URL printed by Vite. The development server proxies `/api` requests to a backend at `http://localhost:3001`. Start a compatible Interview Studio backend separately to generate questions and feedback.

Run `npm run build` to build the frontend. A production deployment must route `/api` to the backend; Vite's development proxy does not apply to production. Never put a Gemini API key in frontend files.
