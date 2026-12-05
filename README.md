# Grok Search

Eine Google-ähnliche Suchmaschine – **powered by Grok** (xAI).

## Was ist das?

Ein vollständig funktionsfähiges, selbstständiges HTML-Demo, das die Google-Suchoberfläche sehr genau nachbildet – nur dass "Google" durch **Grok** ersetzt wurde.

### Highlights

- Pixel-genaue Nachbildung des Google-Layouts
- **Grok-Antwort-Box** (KI-Featured Snippet)
- Alle Tabs voll funktionsfähig:
  - **Bilder**: Interaktive Bildergalerie mit Lightbox
  - **News**: Aktuelle Nachrichten-Cards mit Detail-Modal + Grok-Zusammenfassung
  - **Videos**: Video-Karten mit Play-Demo
  - **Maps**: Voll interaktive Karte mit Leaflet + OpenStreetMap, Orts-Suche, Marker & Sidebar
- "Auf gut Glück", Autocomplete, Voice Search, Tools/Filter, People Also Ask, Related Searches, Knowledge Panel
- Deutsche Oberfläche + Live Grok API-Option
- Funktioniert komplett offline (außer Maps, die Internet für Kartenkacheln braucht)

## So startest du es

1. Die Datei `index.html` mit einem Doppelklick öffnen, **oder**
2. Im Terminal:

```powershell
cd ~/grok-search
start index.html
```

Oder mit einem lokalen Server (empfohlen für sauberes Laden):

```powershell
# mit Python
python -m http.server 8080

# oder mit Node (http-server)
npx http-server -p 8080
```

Dann im Browser zu `http://localhost:8080` gehen.

## So funktioniert die "Grok-Suche"

- Die **obere Box** ("Grok") ist die eigentliche KI-Komponente.
- Sie liefert smarte, humorvolle und informative Antworten (ähnlich wie ein echter Grok).
- Darunter folgen klassische "Web-Ergebnisse" (simuliert, aber sehr realistisch aussehend).
- Bei jedem Suchbegriff werden passende Antworten und Ergebnisse dynamisch erzeugt.

### Live Grok (mit xAI API)

Klicke auf der Ergebnisseite auf den Button **"Live Grok"**. 

- Du wirst einmalig nach deinem xAI API-Key gefragt (https://x.ai/api).
- Der Key wird **nur in deinem Browser** (localStorage) gespeichert.
- Ab dann werden echte Antworten von Grok geladen!
- Falls CORS Probleme auftreten, fällt es automatisch auf die Demo-Antwort zurück.

## Nächste Stufe: Echte Grok-Antworten (mit xAI API)

Möchtest du echte Antworten von Grok?

1. Hole dir einen kostenlosen / bezahlten API-Key unter https://x.ai/api
2. Erweitere die Datei einfach um einen kleinen Abschnitt, der die xAI API aufruft (OpenAI-kompatibel):

```js
// Beispiel-Erweiterung
async function getRealGrokAnswer(query) {
  const apiKey = localStorage.getItem('xai_api_key'); // oder prompt()
  const res = await fetch('https://api.x.ai/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'grok-2-latest', // oder grok-beta
      messages: [{ role: 'user', content: query }],
      max_tokens: 300
    })
  });
  // ... Ergebnis verarbeiten
}
```

> Hinweis: Browser-CORS kann bei manchen Setups Probleme machen. Am besten läuft das über einen kleinen Proxy (z.B. Vercel Edge Function oder Cloudflare Worker).

## Features die man leicht hinzufügen kann

- Echte Bildsuche (z.B. via Unsplash oder Serper)
- Pagination mit echten mehr Ergebnissen
- Persistente Suchhistorie
- Dark Mode (Google-Style)
- "Grok Chat" Side-Panel auf der Ergebnisseite
- Voice Search mit Web Speech API

## Technik

- Reine statische Datei (`index.html`)
- Tailwind via CDN
- Font Awesome Icons
- 100 % Vanilla JavaScript

Perfekt als Demo, Prototyp, Portfolio-Projekt oder Ausgangspunkt für eine echte Suchmaschine.

## Lizenz

Frei verwendbar. Viel Spaß beim Stöbern und Experimentieren!

Erstellt mit ❤️ und Grok.


---
## Hinweis zum GitHub-Backup (2026-12-05)

Privates Backup der Quelltexte von Florian Marx. Quelle: PC: C:\Users\flori\grok-search.

Nicht enthalten (Secrets/Binärdateien): –.
Die Werte wurden entfernt oder durch `REDACTED` ersetzt; bitte vor dem Einsatz aus der lokalen Konfiguration ergänzen (siehe `.env.example`/`config.example`, falls vorhanden).
