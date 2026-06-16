# EPU Honorar- & Steuer-Rechner (Österreich)

Ein schlanker, eigenständiger Rechner für Ein-Personen-Unternehmen (EPU) in Österreich:
SVS, Einkommensteuer, USt / Kleinunternehmer, Stundensatz und Job-Kalkulation – alles in **einer einzigen HTML-Datei**.

**→ Live: https://biemi-im-fokus.github.io/epu-rechner/**

## Funktionen

- **Profil** – gewünschtes Monats-Netto, optionaler Rücklagen-Aufbau, Betriebskosten (nach Kategorien), Auslastung & Risikopuffer → daraus der nötige Jahresumsatz und Stundensatz.
- **Steuer & SVS** – was bei einem Umsatz nach SVS (PV / KV / SV-Vorsorge / UV) und Einkommensteuer netto übrig bleibt, inkl. USt bzw. Kleinunternehmer-Regelung. Der Umsatz wird standardmäßig aus dem Profil übernommen.
- **Stundensatz** – kalkulatorischer Mindestsatz je *verrechenbarer* Stunde (nicht-fakturierbare Zeit ist eingerechnet) plus Risikopuffer.
- **Job-Kalkulator** – Angebote aus Zeitaufwänden, Fremdkosten und Puffer; Netto / Brutto je nach USt-Status.

## Datenschutz & Sicherheit

- Läuft komplett **lokal im Browser** – keine Server, kein Tracking, keine externen Verbindungen (per Content-Security-Policy abgesichert).
- Daten bleiben im `localStorage`; optionaler JSON-Export / -Import.
- Die ausgelieferte Datei enthält **keine** persönlichen Daten.

## Hinweise

- Steuerwerte Stand **2026** (SVS, BMF / WKO). Alle Sätze sind im Tool unter „⚙ Sätze" anpassbar – also jährlich nachziehen.
- **Schätzung – kein Ersatz für Steuerberatung.** Der echte SVS-Bescheid weicht durch Nachbemessung u. Ä. ab.

## Nutzung

Einfach [die Seite](https://biemi-im-fokus.github.io/epu-rechner/) öffnen – oder `index.html` herunterladen und lokal im Browser öffnen. Eine Datei, sonst nichts.

---

Made for EPU-Kolleg:innen · 2026
