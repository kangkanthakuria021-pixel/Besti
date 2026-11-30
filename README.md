# My AI Assistant

## Files
- `server.js` — Express server and secure Gemini API connection
- `public/index.html` — website interface
- `package.json` — Node.js dependencies and start command

## Run locally
1. Install Node.js.
2. Run `npm install`.
3. Set the `GEMINI_API_KEY` environment variable.
4. Run `npm start`.
5. Open `http://localhost:3000`.

Never put your Gemini API key in `public/index.html` or commit it to GitHub.

## Deploy
Deploy this repository as a Node web service (for example, on Render).
Build command: `npm install`
Start command: `npm start`
Add `GEMINI_API_KEY` as a private environment variable in the hosting service.
