# MotorizeMyID – Motorsound

Web-App, die Motorgeräusche in Echtzeit synthetisiert und über die Sensoren des Handys gesteuert wird. Eine einzige HTML-Datei, kein Build, keine Abhängigkeiten. Läuft im Browser auf Android und iOS.

## Funktionen

- **Klangsynthese mit der Web Audio API.** Grundton ist das Arbeitsspiel (Drehzahl / 120), dazu Zündharmonische je nach Zylinderzahl, Unregelmäßigkeit (V8-Blubbern), lastabhängige Verzerrung und Tiefpass, Ansauggeräusch, Drehzahlbegrenzer und Fehlzündungen im Schiebebetrieb.
- **Motoren:** Reihen-4, Reihen-6, V8, Einzylinder.
- **Steuerung**
  - *Pedal:* Touch-Fläche; Leertaste / Pfeil hoch am Rechner.
  - *Neigung:* `deviceorientation` – Oberkante nach vorn = Gas, zu sich = Bremse.
  - *Im Auto:* Sensorfusion aus GPS (`geolocation`) und Beschleunigungssensor (`devicemotion`). Die App lernt die Fahrtrichtung in der Halterung selbst (Ausrichtung beliebig), wertet die Längsbeschleunigung mit Vorzeichen aus (Gas/Bremse, Kurven zählen nicht als Last) und rechnet die Geschwindigkeit zwischen den GPS-Werten per Komplementärfilter hoch, inkl. Ausgleich der GPS-Verzögerung und des Sensor-Offsets. Ohne schwerkraftbereinigte Beschleunigung fällt sie auf die einfache Methode zurück.
- **6-Gang-Automatik** mit lastabhängigem Schaltkennfeld, Hysterese, Kickdown und Zwischengas; alternativ Leerlauf zum Hochdrehen.
- Hält den Bildschirm wach (Screen Wake Lock) und lässt sich als App auf dem Home-Bildschirm installieren.

## Veröffentlichen mit GitHub Pages

Sensoren und Standort liefern nur über **HTTPS** Daten. GitHub Pages erfüllt das.

1. Repository anlegen und alle Dateien dieses Ordners in den Branch `main` pushen.
2. *Settings → Pages → Build and deployment:* Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die App unter `https://<benutzer>.github.io/<repo>/` erreichbar.

```bash
git init
git add .
git commit -m "Motorsound: erste Version"
git branch -M main
git remote add origin https://github.com/<benutzer>/MotorizeMyID.git
git push -u origin main
```

Lokal testen: `python -m http.server 8000` und `http://localhost:8000` öffnen (Sensoren gehen dort nur am Rechner bzw. per Pedal).

## Hinweise zu den Plattformen

| | Android (Chrome) | iOS (Safari) |
|---|---|---|
| Bewegungssensoren | ohne Nachfrage | Freigabe beim Tippen auf „Motor starten“ |
| GPS | Standortfreigabe | Standortfreigabe |
| Ton | sofort | Stummschalter muss aus sein |
| Als App installieren | Menü → „App installieren“ | Teilen → „Zum Home-Bildschirm“ |

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | komplette App (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | Web-App-Manifest für die Installation |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Icons |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |
| `LICENSE` | MIT-Lizenz |
| `THIRD_PARTY_NOTICES.md` | Lizenzhinweise zu Fremdkomponenten (Schriftarten) |

## Lizenz

MIT – siehe [`LICENSE`](LICENSE). Hinweise zu Fremdkomponenten in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Sicherheit

Die Betriebsart „Im Auto“ nur als Beifahrer bedienen.
