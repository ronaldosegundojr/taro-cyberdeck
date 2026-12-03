# COLMEIA OS: Cyberdeck Tarot & OS Suite

A retro-futuristic "operating system" and tarot app designed for the small, low-resolution screens of a DIY **cyberdeck**. It runs as a web app, as a desktop app with **Electron**, or on a **Raspberry Pi / Orange Pi** through a lightweight Node server.

## Highlights

- Terminal/TUI look: box-drawing borders, monospace fonts, CRT scanlines and neon glow
- OS-style root menu with a status bar (Wi-Fi, IP, temperature, uptime) and keyboard navigation
- Tarot module with its own neon magenta/purple palette
- Plain HTML, CSS and JavaScript, so it stays fast on limited hardware

## Running

```bash
npm install
npm start      # desktop (Electron)
npm run serve  # web / Raspberry Pi (Node server)
npm run build  # desktop package (electron-builder)
```

## Author

Ronaldo Segundo Jr · [GitHub](https://github.com/ronaldosegundojr)
