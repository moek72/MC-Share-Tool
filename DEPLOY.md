# GitHub Pages Deployment

## Stap 1: GitHub Repository maken

1. Ga naar https://github.com/new
2. Repository naam: `MC-Share-Tool`
3. Selecteer "Public"
4. Klik "Create repository"

## Stap 2: Bestanden uploaden

### Via GitHub Web Interface (Simpel):

1. Klik op "uploading an existing file"
2. Sleep alle bestanden naar de upload box:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md`
3. Klik "Commit changes"

### Via Git Command Line (Gevorderd):

```bash
git clone https://github.com/[jouw-username]/MC-Share-Tool.git
cd MC-Share-Tool
# Kopieer alle bestanden hierheen
git add .
git commit -m "Initial release v1.0"
git push
```

## Stap 3: GitHub Pages activeren

1. Ga naar je repository → Settings
2. Scroll naar "Pages" (links menu)
3. Bij "Source" kies "main" branch
4. Klik "Save"
5. Wacht 1-2 minuten

## Stap 4: Live URL

Je app is nu live op:
```
https://[jouw-username].github.io/MC-Share-Tool/
```

## Stap 5: Testen op mobiel

1. Open de URL op je telefoon
2. Chrome/Safari: Menu → "Toevoegen aan startscherm"
3. App verschijnt met M&C logo!

## Updates maken

1. Wijzig versienummer in `service-worker.js` (regel 1)
2. Update `CACHE_NAME` naar bijv. `mc-share-tool-v1.1`
3. Upload nieuwe bestanden naar GitHub
4. Gebruikers krijgen automatisch de update

## Troubleshooting

**App update niet zichtbaar?**
- Clear browser cache
- Herinstalleer de app

**Icons niet zichtbaar?**
- Check of `icon-192.png` en `icon-512.png` correct zijn geupload

**Offline werkt niet?**
- Controleer of service worker goed is geregistreerd
- Open DevTools → Application → Service Workers
