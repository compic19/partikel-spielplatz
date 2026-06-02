# Partikel-Spielplatz

Interaktive Canvas-Animation mit bis zu 2500 Partikeln, fünf Bewegungsmodi und sechs Farbpaletten. Reines HTML5 + Vanilla JS, keine Build-Tools, keine Dependencies.

## Starten

`index.html` einfach im Browser öffnen. Alternativ ein lokaler Webserver:

```bash
python -m http.server 8000
```

Dann `http://localhost:8000` aufrufen.

## Steuerung

### Maus / Touch

| Aktion | Effekt |
|--------|--------|
| Bewegen | Partikel reagieren je nach Modus auf den Cursor |
| Linksklick / Tap | Nächste Farbpalette |
| Rechtsklick | Vorherige Farbpalette |
| Maustaste halten | Verstärkt den Effekt des aktuellen Modus |

### Tastatur

| Taste | Aktion |
|-------|--------|
| `1`–`5` | Modus wechseln |
| `C` | Nächste Farbpalette |
| `Space` | Pause / Weiter |
| `R` | Reset |
| `+` / `-` | Mehr / weniger Partikel (100 – 2500) |

## Bewegungsmodi

1. **Anziehen** – Partikel werden zum Cursor gezogen
2. **Abstoßen** – Partikel weichen vor dem Cursor zurück
3. **Wirbel** – Partikel kreisen tangential um den Cursor
4. **Schwerkraft** – Partikel fallen, prallen am Rand ab; der Cursor schiebt sie nach oben
5. **Ruhig** – sanfte Sinusbewegungen mit dezenter Cursor-Anziehung

## Farbpaletten

Neon · Ozean · Sonnenuntergang · Aurora · Glut · Monochrom

## Technik

- HTML5 Canvas mit additiver Farbmischung (`globalCompositeOperation = 'lighter'`)
- Geschwindigkeitskappung verhindert Ausreißer bei starker Beschleunigung
- Auflösungsbewusst (`devicePixelRatio`) für scharfe Darstellung auf HiDPI-Displays
- Touch-Events für mobile Geräte
