# Sala

Aplicație web (PWA) pentru monitorizarea antrenamentului la sală: serii, repetări, valoarea din săptămâna anterioară și indicatori de progres.

## Fișiere

| Fișier | Rol |
|---|---|
| `index.html` | toată aplicația (HTML + CSS + JS) |
| `manifest.webmanifest` | configurarea PWA (nume, iconițe, mod standalone) |
| `sw.js` | service worker — funcționare offline |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | iconițele aplicației |

Nu există backend și nu se trimit date nicăieri.

## Datele utilizatorului

Fiecare utilizator are datele lui, salvate **local în browser** (`localStorage`, cheia `sala.v1`), pe dispozitivul și browserul lui.
În fișierele din repo nu există greutăți sau repetări — doar programul implicit gol, deci nimeni nu vede datele altcuiva.

- ștergerea datelor site-ului din browser șterge și antrenamentele → folosește **Export backup** din Settings;
- pentru mutarea pe alt telefon: **Export backup** → **Import backup**.

## Publicare pe GitHub Pages

1. Creează un repository nou (poate fi public) și încarcă cele 5 fișiere din acest folder (butonul *Add file → Upload files*).
2. `Settings → Pages → Build and deployment → Source: Deploy from a branch`, alege branch-ul `main` și folderul `/ (root)`, apoi **Save**.
3. După ~1 minut aplicația e la `https://<utilizator>.github.io/<repo>/`.
4. Deschide linkul pe telefon în Chrome → apare opțiunea **Install app** / *Add to Home screen*.

Sau din terminal:

```bash
git init
git add .
git commit -m "Sala app"
git branch -M main
git remote add origin https://github.com/<utilizator>/<repo>.git
git push -u origin main
```

## Actualizări

După ce modifici `index.html`, urcă fișierul în repo (commit). Aplicația verifică întâi rețeaua când e deschisă, deci primești versiunea nouă la următoarea deschidere; dacă nu, închide-o complet și redeschide-o.

## Dezvoltare locală

Deschide `index.html` direct, sau rulează un server local (necesar pentru instalare/offline):

```bash
python -m http.server 8000
```

Apoi `http://localhost:8000/`.
