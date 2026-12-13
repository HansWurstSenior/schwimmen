# Die 10 Gebote · Kegelclub-Homepage

Statische Homepage für GitHub Pages mit getrennter Datenstruktur (`data/`).

## Ordnerstruktur

```text
├── index.html
├── impressum.html
├── README.md
└── data/
    ├── index.json                  # Liste aller Kegelabende + Standard-Punkteschlüssel
    ├── members.json                # Aktive & ehemalige Mitglieder
    ├── sprichwoerter.json          # Verdrehte Sprichwörter (Menü: Sonstiges)
    └── 20261212/
        ├── abend.json              # Datum, Abwesende & Reihenfolge der Spieldateien
        ├── 01_10-in-die-vollen.json
        ├── 02_hohe-hausnummer.json
        ├── 03_niedrige-hausnummer.json
        ├── 04_totenkiste-hoch.json
        ├── 05_schnapszahl.json
        ├── 06_vier-gewinnt.json
        ├── 07_vier-gewinnt-revanche.json
        └── 08_kegler-des-abends.json
```

## Neuen Kegelabend hinzufügen

1. Neuen Unterordner unter `data/` anlegen (z. B. `data/20270315/`).
2. Darin eine `abend.json` sowie pro Spiel eine JSON-Datei anlegen (einfach die Dateien aus `20261212/` als Vorlage kopieren).
3. Den Ordnernamen (`"20270315"`) in `data/index.json` im Array `"evenings"` ergänzen.
4. Auf GitHub pushen – die Homepage erkennt den neuen Abend automatisch.

## Lokal testen

Da Browser aus Sicherheitsgründen keine lokalen JSON-Dateien über `file://` laden, lokal einfach einen kleinen Webserver im Projektordner starten:

```bash
python -m http.server
```

Danach im Browser `http://localhost:8000` öffnen. Auf GitHub Pages funktioniert alles direkt ohne weitere Schritte.
