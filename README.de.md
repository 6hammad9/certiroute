# CertiRoute

[English](README.md) · **Deutsch**

**[Zur Live-App](https://certiroute.streamlit.app)**, ohne Anmeldung und ohne Installation.

CertiRoute sagt einem Team, das im Freien arbeitet, **wann es heute anfangen soll**.

Auf einer Karte werden der Startpunkt des Teams und die Einsatzorte markiert. CertiRoute liest die heutige Hitze auf Straßenebene von FortyGuard, sagt mit einem trainierten Modell die restlichen Stunden voraus und vergleicht alle möglichen Startzeiten. Das Ergebnis ist eine Empfehlung: Fangt um diese Uhrzeit an.

**Warum die Startzeit und nicht die Reihenfolge der Orte?** Beides wurde mit echten Daten aus Phoenix, Houston und Miami gemessen. Zwischen den Orten unterscheidet sich die Temperatur um 0,32 bis 2,32 °C, im Tagesverlauf aber um 5,2 bis 9,3 °C. Die Uhrzeit ist also viel wichtiger.

## Funktioniert es?

Jedes Modell wurde an Tagen geprüft, die es im Training nicht gesehen hatte.

| Gebiet | Geprüfte Tage | Beste Startzeit gewählt | Vermiedene Belastung |
|---|---|---|---|
| Phoenix | 4 | 4 / 4 | 19,7–37,1 % |
| Houston | 2 | 2 / 2 | 47,7–58,6 % |
| Miami | 3 | 3 / 3 | 33,3–49,5 % |

Der mittlere absolute Fehler der Temperaturprognose beträgt **0,79 °C**, gemessen an 16 aufeinanderfolgenden Tagen in Phoenix. An gewöhnlichen Tagen liegt er bei 0,24 bis 0,60 °C, bei einem plötzlichen Kälteeinbruch stieg er auf 2,2 °C.

Neun geprüfte Tage sind eine kleine Stichprobe. Die Belege liegen in `data/evidence/`.

## Technik

- Python 3.11 bis 3.13, Streamlit
- `httpx` für die FortyGuard-API
- Folium und PyDeck für die Karten
- Pytest und Ruff für Tests und Codeprüfung

## Lokal starten

Unter Windows (PowerShell):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
Copy-Item .env.example .env
# FortyGuard-Schlüssel in .env eintragen, dann:
.\.venv\Scripts\python.exe -m streamlit run app\main.py
```

Vergangene Tage lassen sich ohne Schlüssel ansehen, weil die Messwerte im Repository liegen. Nur die Planung für den aktuellen Tag braucht eine Live-Abfrage. Die Datei `.env` nie veröffentlichen.

## Grenzen

- CertiRoute plant nur Gebiete, für die es ein trainiertes Modell gibt. Sonst lehnt die App ab, statt zu raten.
- Es ist kein Navigationssystem. Fahrzeiten werden über die Luftlinie mit 25 km/h geschätzt, für die Route gibt es einen Link zu Google Maps.
- Die Grenzen beim Arbeitsschutz stehen in [`docs/SAFETY_MODEL.md`](docs/SAFETY_MODEL.md) (Englisch).

Die ausführliche Beschreibung der Methode steht in der [englischen Fassung](README.md).
