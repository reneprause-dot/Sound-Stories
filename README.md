# 📚 Klang-Geschichten

Eine KI-gestützte Web-App, die auf Basis von Schlagworten und Altersgruppe
altersgerechte Kindergeschichten erfindet — mit echten Naturklängen, die
automatisch abgespielt werden, sobald das passende Wort im Text vorkommt
oder laut vorgelesen wird.

**[→ Live-Demo](https://DEINNAME.github.io/klang-geschichten/)**
*(Link nach dem Deployment anpassen)*

---

## ✨ Funktionen

- **KI-Geschichten erstellen** — Schlagworte + Altersgruppe (2–4, 5–7, 8–10, 11–14 Jahre) eingeben, die App generiert eine passende Geschichte via Claude AI
- **13 Naturklänge** — Gewitter, Regen, Wind, Vögel, Feuer, Wasser, Meer, Wald, Grillen, Glocke, Pferd, Wolf, Geist
- **Vorlesefunktion mit Sprachsynthese** — die App liest die Geschichte selbst laut vor (Text-to-Speech) und löst dabei automatisch die Klänge an den passenden Stellen im Text aus; der aktuell vorgelesene Abschnitt wird visuell hervorgehoben
- **Automatische Klangerkennung beim Vorlesen** — Mikrofon aktivieren, App hört mit und spielt beim genannten Schlagwort automatisch den passenden Klang ab (Web Speech API, Deutsch)
- **Klang-Marker im Text** — jedes Auftreten eines Schlagworts in der Geschichte ist antippbar und spielt den Klang manuell ab
- **Bibliothek** — alle erstellten Geschichten werden lokal im Browser gespeichert
- **Export** — als PDF (Druckfunktion) oder Word-Dokument (.doc)
- **Automatische Update-Erkennung** — bei jedem Start wird geprüft, ob es eine neuere Version auf GitHub gibt; falls ja, lädt die Seite automatisch mit Cache-Busting neu
- **Lautstärkeregler** für alle Klänge

---

## 🚀 Einrichtung (GitHub Pages)

1. Dieses Repository forken oder `index.html` in ein neues Repository hochladen
2. **Settings → Pages** → Branch `main`, Ordner `/ (root)` → Speichern
3. Nach 1–2 Minuten ist die App live unter `https://DEINNAME.github.io/REPO-NAME/`
4. In der App unter **⚙️ Einstellungen** deinen Anthropic API-Key hinterlegen (siehe unten)

Kein Build-Prozess nötig — die App ist eine einzelne `index.html`, die React,
Babel und Tone.js direkt über CDN lädt.

---

## 🔑 API-Key einrichten

Für die Geschichten-**Generierung** wird ein eigener Anthropic API-Key benötigt:

1. Account auf [console.anthropic.com](https://console.anthropic.com) erstellen
2. Unter **API Keys** einen neuen Key erzeugen
3. Etwas Guthaben aufladen (eine Geschichte kostet nur Bruchteile eines Cents)
4. In der App: **⚙️ Einstellungen** öffnen, Key einfügen, **Speichern**

Der Key wird ausschließlich lokal im Browser (`localStorage`) gespeichert und
nur direkt an die Anthropic API gesendet — nie an einen anderen Server.

> **Ohne API-Key** funktionieren die Naturklänge trotzdem vollständig — nur
> die Geschichten-Generierung benötigt den Key.

---

## 🔊 Klänge — Technische Umsetzung

Die App lädt alle 26 echten Naturaufnahmen (CC0, USC Cinema Sound Archive)
direkt beim Start **im Hintergrund vor** — so spielt beim ersten Antippen
garantiert die echte Aufnahme statt einer synthetischen Ersatzvariante.
Ein Fortschrittsbalken in der "Geschichte erfinden"-Ansicht zeigt den
Ladestatus (z.B. "18/26"). Jeder Klang-Button zeigt danach einen Status:

- **●** grün = echte Aufnahme erfolgreich vorgeladen
- **~** orange = Vorladen fehlgeschlagen, Synthese-Fallback wird verwendet

Sollte eine Aufnahme trotz Vorladen aus Netzwerkgründen nicht laden,
springt automatisch eine mehrschichtige Klangsynthese
([Tone.js](https://tonejs.github.io/)) als Ersatz ein — die App funktioniert
also auch offline oder bei eingeschränkter Konnektivität.

---

## 🗂️ Datenspeicherung

Alle Daten bleiben **lokal im Browser**:

| Daten | Speicherort |
|---|---|
| Geschichten | `localStorage` (`ks_stories`) |
| API-Key | `localStorage` (`ks_apikey`) |

Es gibt keinen Server, keine Datenbank, kein Tracking. Löschen des
Browser-Speichers entfernt alle Geschichten und den API-Key.

---

## 🛠️ Technologie

- [React 18](https://react.dev/) (via CDN, kein Build-Schritt)
- [Babel Standalone](https://babeljs.io/docs/babel-standalone) (JSX-Transpilierung im Browser)
- [Tone.js](https://tonejs.github.io/) (Klangsynthese-Fallback)
- [Anthropic Claude API](https://docs.claude.com/) (Geschichten-Generierung)
- Web Speech API (Spracherkennung, Chrome/Edge/Safari)

---

## ⚠️ Browser-Hinweise

- **Spracherkennung** funktioniert in Chrome, Edge und Safari (iOS 14.5+).
  Firefox unterstützt die Web Speech API derzeit nicht.
- **iOS/Safari**: Beim ersten Antippen eines Klangs muss der Ton einmalig
  durch eine Nutzer-Geste freigegeben werden (Browser-Sicherheitsrichtlinie).

---

## 📄 Lizenz

Naturaufnahmen: CC0 / Public Domain (USC Cinema Sound Archive via archive.org).
App-Code: frei nutzbar und anpassbar.
