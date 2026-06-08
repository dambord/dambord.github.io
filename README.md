# Valuta rekenmachine

Kleine PWA voor GitHub Pages met:

- Euro
- Deense kroon
- Zweedse kroon
- Noorse kroon

## Installeren op GitHub Pages

1. Maak een nieuwe repository op GitHub, bijvoorbeeld `valuta`.
2. Upload deze bestanden naar de hoofdmap van de repository:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
3. Ga in GitHub naar **Settings → Pages**.
4. Kies bij **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Klik op **Save**.
6. Open daarna de GitHub Pages-link op je iPhone in Safari.
7. Kies **Deel → Zet op beginscherm**.

## Koersen aanpassen

Pas de waarden bovenin `index.html` aan:

```js
const rates = { EUR: 1, DKK: 7.4740, SEK: 10.8760, NOK: 10.9165 };
```
