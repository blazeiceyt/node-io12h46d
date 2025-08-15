# Loot & Last — Quickstart (Local Play)

This project is a Vite + React + TypeScript web game. To play locally:

## Requirements
- Node.js 18+ (includes npm). Get it from https://nodejs.org/

## Start the game
- Windows (PowerShell): right–click `run-game.ps1` > Run with PowerShell
- Windows (CMD): double–click `run-game.bat`
- macOS / Linux: `chmod +x run-game.sh && ./run-game.sh`

The script will:
1) install dependencies (`npm install`)
2) launch the dev server on your network (`npx vite --host`)

Open the printed URL in your browser (usually http://localhost:5173).

## Build a static bundle (optional)
```bash
npm run build
npx vite preview --host
```

## Notes
- If the port is busy, Vite will choose another and print it in the terminal.
- If corporate proxies block installs, configure npm proxy or use a home network.
- To stop the server, press `Ctrl+C` in the terminal window.
