# Telos Smart Measure

A mobile-first React + Vite prototype for tailors and fashion designers.

## Getting started

Requires Node.js 20 or later.

```bash
npm install
npm run dev
```

To generate a production build, run `npm run build`.

## Current features

- Dashboard and customer management
- Guided front and side photo capture preview
- Short-video capture preview
- Manual measurement entry and inches/centimetres conversion
- Editable simulated scan measurements and measurement history
- Local browser storage for demo customers and measurement records

## Important prototype limitations

**No real AI body measurement is implemented.** The mock scan uses illustrative numbers and does not analyze images or video. Never use simulated results to cut fabric or determine a garment size.

Media stays in the browser and is not uploaded. Customer records use browser localStorage only (no server database, sign-in, synchronization, encryption or backups). Do not enter actual sensitive customer information or body images into this demo.

Next steps: authentication, secure database, consent/deletion flows, validated camera calibration and AI accuracy testing.
