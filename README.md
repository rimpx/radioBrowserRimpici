# RimpiciRadio

Esplora le radio italiane, ascolta i tuoi stream preferiti e scopri emittenti da tutto il mondo navigando un globo interattivo. 📻🌍

## ✨ Funzionalità

- **Radio italiane** — cerca tra le stazioni e avvia la riproduzione direttamente dall’app.
- **Preferiti** — salva le tue emittenti sul dispositivo e ritrovale quando vuoi.
- **Globo interattivo** — esplora le stazioni con coordinate geografiche sulla Terra 3D.
- **Stream HLS** — riproduci i flussi compatibili anche nei browser senza supporto HLS nativo.

Le stazioni vengono caricate da [Radio Browser](https://www.radio-browser.info/); non serve configurare una chiave API.

## 🚀 Avvio rapido

Requisiti: [Node.js](https://nodejs.org/) e npm.

```bash
git clone https://github.com/rimpx/radioBrowserRimpici.git
cd radioBrowserRimpici
npm install
npm run serve
```

Apri nel browser l’indirizzo indicato dal server, normalmente `http://localhost:8080/`.

## 🧰 Comandi disponibili

| Comando | Descrizione |
| --- | --- |
| `npm run serve` | Avvia il server di sviluppo con aggiornamento automatico |
| `npm run build` | Crea la build ottimizzata in `dist/` |
| `npm run lint` | Controlla il codice con ESLint |

## 🛠️ Tecnologie

Vue 3 · Vue Router · Vuetify · Three.js · Hls.js

---

Creato con passione per chi ama scoprire nuove frequenze. 💙
