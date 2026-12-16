# Punktestand

Ein einfacher Punktezähler für 2–8 Spieler. Direkt als statische HTML-Datei nutzbar, ohne Build-Prozess und ohne Produktionsabhängigkeiten.

## GitHub Pages

Einmalig im Repository **Settings → Pages → Build and deployment** einstellen:

- **Source:** Deploy from a branch
- **Branch:** main
- **Folder:** /(root)
- **Save**

Danach veröffentlicht GitHub Änderungen auf `main` automatisch. Die vorgesehene Adresse ist **https://sl3ndrr.github.io/punktestand/**. Sie ist erst nach der Aktivierung und dem erfolgreichen Pages-Lauf erreichbar.

## Bedienung

- Spieler direkt umbenennen und mit **+ / −** um jeweils 1 zählen; steht ein Betrag im Feld zwischen den Tasten, wenden **+ / −** diesen Wert an und leeren das Feld danach wieder.
- Zahlenfelder öffnen auf Smartphones und Tablets den Ziffernblock; der Betrag besteht aus Ziffern, das Vorzeichen wird über **+ / −** gewählt.
- **Zurück** nimmt die letzte Punkteänderung bzw. das Hinzufügen/Entfernen eines Spielers zurück.
- **Neue Runde** zeigt Ergebnis und Punkteverlauf; erst **Neue Runde starten** setzt Punkte zurück.
- Niedrigste oder höchste Punktzahl gewinnt; Hell-/Dunkelmodus und Vollbild werden unterstützt, soweit der Browser dies anbietet.

Spielstände bleiben ausschließlich im `localStorage` des jeweiligen Browsers. Es gibt keine Synchronisierung zwischen Geräten. Bereits in der bisherigen lokalen HTML-Datei gespeicherte Spielstände werden nicht automatisch zur Pages-Adresse übertragen. Wenn Browser-Speicherung fehlschlägt, erscheint ein Hinweis.

## Tablets

Ab 700 CSS-Pixeln werden Karten und Bedienelemente an die Spielerzahl angepasst. Ab 1000 Pixeln passen drei Karten nebeneinander; ab 1100 Pixeln werden bei 7–8 Spielern vier Spalten verwendet. Die Fläche ist bis 1800 Pixel breit nutzbar. Punktzahlen skalieren mit ihrer Kartenbreite und Stellenzahl. Es wird nach dem tatsächlich verfügbaren Browserbereich entschieden, nicht nach Gerätebezeichnungen.

Die Auswertung nach **Neue Runde** nutzt ab 700 Pixeln die volle Browserbreite und -höhe. Endstand und Punkteverlauf stehen nebeneinander; das Diagramm passt sich auch beim Drehen oder Ändern der Fenstergröße an seine Fläche an. Die Rundenschaltflächen bleiben am unteren Rand erreichbar. Auf Smartphones bleibt die kompakte, scrollbar dargestellte Auswertung erhalten.

## Prüfung

Der GitHub-Actions-Workflow prüft Bedienung, Speicherung, fehlerhafte Daten, Tastaturfokus sowie Spielansicht und Auswertung in jeweils 63 Layout-Kombinationen einschließlich 820×1180, 834×1194, der jeweiligen Querformate und 1280×800. Auch die Diagrammanpassung bei geöffneter Auswertung wird geprüft. Screenshots und Messwerte liegen nach einem erfolgreichen Lauf im Actions-Artefakt `tablet-pruefung`. Die tatsächlich angezeigte Bildschirmtastatur muss ergänzend auf iOS/Android geprüft werden.

Lokal mit Node.js 26 LTS:

```sh
npm install --no-save --ignore-scripts playwright@1.66.0
npx playwright install --only-shell chromium
node tests/browser.cjs
```

Produktiv wird ausschließlich `index.html` benötigt. Weitere Prüfergebnisse und mögliche Folgeschritte stehen in [CODE_REVIEW.md](CODE_REVIEW.md).

## Mitwirkende

[<img src="https://avatars.githubusercontent.com/u/267193182?s=64&v=4" width="32" height="32" alt="Codex-Profilbild">](https://github.com/codex) [<img src="https://avatars.githubusercontent.com/u/200291788?s=64&v=4" width="32" height="32" alt="Gemini-Code-Assist-Profilbild">](https://github.com/gemini-code-assist)

[Codex](https://github.com/codex) und [Gemini Code Assist](https://github.com/gemini-code-assist) haben zu diesem Projekt beigetragen.
