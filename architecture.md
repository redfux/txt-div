# Architektur

Technische Entscheidungen und Aufbau von txt-div.

---

## Überblick

txt-div ist eine **Single-File Web-App** — der gesamte Code (HTML, CSS, JavaScript) liegt in `index.html`. Es gibt kein Build-System, keine Abhängigkeiten, keinen Server. Die Datei kann direkt im Browser geöffnet werden.

Der Dateiname `index.html` ist bewusst gewählt: GitHub Pages sucht standardmäßig genau diese Datei, sodass die App ohne zusätzliche Konfiguration auch live läuft.

## Technologie-Entscheidungen

### Kein Framework
Bewusst kein React, Vue o. ä. — der Umfang rechtfertigt keinen Framework-Overhead. Vanilla JS reicht aus und hält die Datei schlank.

### Kein CDN, keine externen Ressourcen
Alle Ressourcen sind inline. Eine Content-Security-Policy (`connect-src 'none'`) verhindert externe Nachladungen technisch. Es gibt keinen `localStorage`, keine Cookies, kein Tracking — die App speichert nichts und sendet nichts.

### Versionsnummer an einer Stelle
Die Version steht ausschließlich in der Konstante `APP_VERSION` im Skript; der Footer wird daraus gefüllt. Vorher war sie im Markup hart kodiert und lief bei zwei Releases (0.3.4, 0.3.5) versehentlich hinterher.

### Diff-Algorithmus: LCS (Longest Common Subsequence)
- **Zeilenebene:** `lineLcs()` bestimmt die längste gemeinsame Teilfolge der Zeilen per **Myers-Diff** (seit 0.12.0, siehe unten).
- **Zeichenebene:** Für jede „geänderte" Zeile ein zweiter LCS über die Zeichen (`lcs()`, klassische DP-Matrix), um die exakten Unterschiede hervorzuheben.
- **Nicht symmetrisch:** Gibt es mehrere gleich lange gemeinsame Teilfolgen, wählt das Verfahren eine davon nach festen Regeln. `diffLines(B,A)` kann daher anders gruppieren als `diffLines(A,B)` — weshalb Merge-Entscheidungen beim Dateitausch verworfen und nicht per Index übertragen werden.

### Zeilenvergleich: Myers-Diff

Bis 0.11.3 lief auch der Zeilenvergleich über die DP-Matrix: O(m × n) an Zeit und Speicher, ab 64 Mio. Zellen (≈ 8.000 Zeilen) ersetzt durch die greedy Näherung `fastLcs`. WLC-Konfigurationen mit über 10.000 Zeilen fielen damit regelmäßig in die Näherung — und die verliert bei gelöschten und verschobenen Blöcken die Zuordnung.

Der Myers-Algorithmus (wie in `git` und GNU `diff`) braucht O((m+n)·d) Zeit, wobei d die Zahl der Unterschiede ist, und in der verwendeten **linearen Variante** (Middle Snake, Teile-und-herrsche) nur O(m+n) Speicher. Bei zwei ähnlichen Konfigurationen ist d klein — die Rechenzeit hängt praktisch nicht mehr von der Dateilänge ab. Die Teilbereiche werden über einen expliziten Stapel abgearbeitet statt rekursiv, damit tiefe Aufteilungen den Call-Stack nicht sprengen.

Drei Vorstufen, die das Ergebnis nicht verändern:

1. **Zeilen → Ganzzahlen:** jeder Zeileninhalt bekommt eine ID, verglichen wird per `Int32Array`
2. **Gemeinsamer Anfang und gemeinsames Ende** werden direkt zugeordnet
3. **Zeilen ohne Gegenstück** (kommen nur in einer Datei vor) können nie Teil der gemeinsamen Teilfolge sein und werden vorab entfernt, wie bei GNU `diff`. Zwei völlig verschiedene Dateien schrumpfen dadurch auf nichts, statt den ungünstigsten Fall O(n²) auszulösen

Gemessen (Node, nur Vergleich), Ergebnis jeweils identisch mit GNU `diff` bzw. `diff --minimal`:

| Paar | Zeilen | abweichende Zeilen | Zeit |
|---|---|---|---|
| `switch1` / `switch2` | 4.628 | 356 | 1,7 ms |
| `sw_8x48` (früher Näherung: 423 statt 84 Blöcke) | 9.206 | 186 | 3,2 ms |
| synthetisch, 500 Änderungen + gelöschter + verschobener Block | 20.000 | 1.964 | 17 ms |
| völlig verschiedene Dateien | 20.000 | 40.000 | 16 ms |
| 4 Zeilentypen, zufällig gemischt (Extremfall) | 20.000 | 13.918 | 2,0 s |

**Rechenbudget:** Der verbleibende ungünstige Fall sind weitgehend dieselben Zeilen in völlig durchmischter Reihenfolge — dann ist d riesig. `MYERS_BUDGET` (100 Mio. Diagonalschritte, ≈ 1 s) begrenzt die Suche; danach übernimmt `fastLcs` auf den bereits reduzierten Folgen, und die Hinweisleiste erscheint. Reale Konfigurationspaare bleiben um Größenordnungen darunter.

### Zeichenvergleich innerhalb einer Zeile

`charDiff` hat eine **eigene, viel kleinere** Schwelle: `MAX_CHAR_LCS_CELLS` = 250.000 Zellen, also Zeilen bis 500 Zeichen. Nötig, weil die Funktion einmal pro geänderter Zeile läuft — mit der Zeilen-Schwelle von 64 Mio. hätte eine Zeile mit 4.000 Zeichen allein 55 ms gekostet, eine 5-MB-Datei aus solchen Zeilen hochgerechnet 77 Sekunden.

Oberhalb der Grenze wird die Hervorhebung **weggelassen, nicht genähert.** Auf Zeichenebene wiederholen sich einzelne Zeichen so stark, dass die greedy Variante nur 1–14 % des Optimums findet und praktisch zufällige Stellen markieren würde. Die Zeile bleibt als geändert gekennzeichnet, nur ohne Detail innerhalb der Zeile — das ist ehrlicher als eine falsche Markierung.

| Zeichen je Zeile | Zellen | Verfahren | Kosten je Zeile |
|---|---|---|---|
| 200 | 40.000 | exakt | 0,5 ms |
| 500 | 250.000 | exakt (Grenze) | 1,3 ms |
| ab 501 | – | übersprungen | ~0 ms |

Zur Einordnung: Die längste Zeile der Referenz-Switch-Konfigurationen hat 208 Zeichen.

### Verhalten der Näherung (nur noch Rückfallebene)

Seit 0.12.0 greift `fastLcs` nur noch, wenn das Myers-Budget erschöpft ist. Die folgenden Messungen stammen aus der Zeit, als sie oberhalb von 8.000 Zeilen regulär lief.

`fastLcs` läuft einmal durch A und nimmt jeweils den frühesten noch verfügbaren Treffer in B. Dazu hält es **alle** Positionen je Zeileninhalt vor und bestimmt den ersten Treffer ab dem Suchzeiger per Binärsuche.

Eine frühere Fassung speicherte nur das *erste* Vorkommen. Das brach bei Dateien mit vielen wiederkehrenden Zeilen zusammen: sobald der Suchzeiger diese einzige Position passiert hatte, wurde für jede weitere gleichlautende Zeile nie mehr ein Treffer gefunden. Auf zwei echten Switch-Configs (4.628 Zeilen, nur 12 % davon eindeutig) fand sie **529** statt 4.450 gemeinsamer Zeilen.

Güte der aktuellen Fassung, gemessen an denselben Dateien gegen die exakte Berechnung:

| Änderungsart | Anteil des Optimums |
|---|---|
| Einfügung, geänderte Zeilen | **100 %** |
| Löschung | ~50 % |
| verschobener Block | ~50 % |

Sie bleibt also eine Näherung: weil stets der früheste Treffer genommen wird, verliert sie bei Löschungen und Verschiebungen die Synchronisation. Deshalb zeigt die Oberfläche eine Hinweisleiste, sobald sie greift.

### Obergrenzen für Eingabedateien

| Grenze | Wert | Geprüft |
|---|---|---|
| `MAX_FILE_BYTES` | 5 MB | vor dem Lesen — die Datei wird gar nicht geladen |
| `MAX_FILE_LINES` | 20.000 | im `onload`, da die Zeilenzahl vorher unbekannt ist |

Beide Kriterien sind nötig, weil sie unabhängig voneinander greifen. Gemessen: 200 Zeilen à 2.000 Zeichen (0,4 MB) brauchen 4.816 ms, 50.000 kurze Zeilen (2,9 MB) nur 5.811 ms — die Dateigröße allein ist also kein verlässlicher Indikator. Maßgeblich sind Zeilenanzahl, Zeilenlänge und der Anteil geänderter Zeilen.

Gezählt wird über `countLines()` mit einer Schleife über `charCodeAt`, nicht über `split('\n')` — letzteres würde bei einer 5-MB-Datei alle Zeilen als Array materialisieren.

Der Engpass oberhalb der Grenze ist nicht der Algorithmus, sondern das DOM: pro Zeile entstehen 11 Knoten, bei 50.000 Zeilen also 550.000.

## Datenfluss

```
Datei A (FileReader) ──┐
                       ├─► diffLines() ──► allOps[] ──┬─► Diff-Panes rendern
Datei B (FileReader) ──┘                              ├─► diffGroups[] (Blöcke)
                                                      ├─► navList[] (Navigationsziele)
                                                      ├─► Minimap
                                                      └─► computeResult() ─► Merge-Ergebnis
```

`allOps` ist die zentrale Struktur. Jeder Eintrag beschreibt eine Zeilenposition:

```js
{ type: 'equal' | 'added' | 'removed' | 'changed',
  textA: string | null,     // null = in A nicht vorhanden
  textB: string | null,     // null = in B nicht vorhanden
  choice: null | 'A' | 'B', // Merge-Entscheidung
  groupIdx: number }        // Index des Diff-Blocks, -1 bei 'equal'
```

## Merge-Modell

Basis ist immer Datei A. Pro Diff-Zeile gibt es drei Zustände: offen (`null`), explizit A oder B. Offen verhält sich wie A — die Basis bleibt unverändert.

`computeResult()` liefert zwei Dinge getrennt:
- **`lines`** — nur echte Textzeilen, das ist der Export (Kopieren/Speichern)
- **`items`** — Zeilen *und* Lücken-Marker, das ist die Anzeige

Die Trennung ist notwendig, weil weggelassene Zeilen sichtbar markiert werden sollen, die Marker aber nicht in der Datei landen dürfen.

**Zwei Ursachen für eine Lücke** werden unterschieden, da „entfernt" im zweiten Fall sachlich falsch wäre:

| Ursache | Beschriftung |
|---|---|
| A-Zeile fällt weg (gewählte B-Version hat sie nicht) | „N Zeilen entfernt" |
| B-Zeile wurde nicht gewählt | „N Zeilen nicht übernommen" |
| beides in derselben Lücke | „N Zeilen ausgelassen" |

## Scroll-Synchronisation

Drei Bereiche werden synchron gehalten: Pane A, Pane B und das Merge-Ergebnis.

### Owner-Prinzip statt Sperr-Flag
Ein Boolean nach dem Muster `locked = true; el.scrollTop = x; locked = false;` funktioniert **nicht**: Scroll-Events feuern asynchron, das Flag ist beim Eintreffen des Echos längst zurückgesetzt. Stattdessen behält über `claimScroll(name)` derjenige Bereich die Kontrolle, der zuletzt gescrollt hat — für `OWNER_HOLD_MS` (150 ms). Echos anderer Bereiche werden in diesem Fenster verworfen.

### Zeilengenau statt proportional
Diff-Panes und Ergebnis haben unterschiedlich viele Zeilen. Eine proportionale Umrechnung driftet, daher gibt es zwei Zuordnungstabellen:

- `opToLine[opIndex]` → Index in `items` (Diff → Ergebnis)
- `lineToOp[itemIndex]` → op-Index (Ergebnis → Diff)

Beide zeigen auf Positionen in `items`, nicht in `lines`, weil der Sync über die DOM-Kinder arbeitet und die Marker dort mitzählen.

### offsetTop-Bezugsrahmen
`.pane-content` und `.result-content` sind `position: relative`. Nur dadurch sind sie `offsetParent` ihrer Zeilen und `row.offsetTop` ist direkt als `scrollTop` verwendbar. Ohne das enthält jeder Wert den Abstand vom Seitenanfang — je Bereich ein anderer Sockel.

## Zeilenausrichtung

Beide Panes enthalten dieselben drei Bausteine pro Zeile, nur spiegelbildlich:

```
Pane A:  line-num | line-text | merge-cell
Pane B:  line-num | merge-cell | line-text
```

Da die `merge-cell` in beiden Panes gleich breit ist (26 px), bleibt die Textspalte identisch breit — Zeilen brechen an denselben Stellen um.

Für den Fall, dass eine Zeile trotzdem höher wird als ihre Gegenzeile (Umbruch, unterschiedliche Textlänge), gleicht `alignRowHeights()` jedes Zeilenpaar auf die größere Höhe an. Messen und Schreiben laufen in getrennten Durchgängen, damit es bei zwei Reflows bleibt statt zwei pro Zeile. Ein `ResizeObserver` löst den Ausgleich **nur bei Breitenänderung** aus — die Höhe verschiebt keine Umbruchpunkte, und beim Ziehen des Merge-Bereichs würde er sonst in jedem Frame laufen.

## Navigation

`navList` enthält die Navigationsziele des aktuellen Auswahlmodus. Jedes Ziel ist eine Liste zusammenhängender op-Indizes:

- **Blockweise:** ein Ziel pro Diff-Block (`diffGroups[].rows`)
- **Zeilenweise:** ein Ziel pro Diff-Zeile

Beim Moduswechsel bleibt die Position erhalten: gewählt wird das Ziel, das die bisher markierte erste Zeile enthält.

Der Rahmen um das Ziel entsteht über `inset`-Schatten pro Kante (`nav-first` / `nav-mid` / `nav-last` / `nav-single`). Ein `outline` würde jede Zeile einzeln einkästeln statt einen durchgehenden Rahmen zu ziehen.

## Einklappen unveränderter Abschnitte

`computeFolds()` sucht Läufe gleicher Zeilen und lässt zu jedem Unterschied `FOLD_CONTEXT` (3) Zeilen stehen, am Dateianfang und -ende keinen Kontext. Läufe unter `FOLD_MIN` (8) bleiben offen.

**Zeilen bleiben im DOM.** Eingeklappte Zeilen bekommen nur `.folded` (`display: none`); die erste Zeile eines Abschnitts wird zur Leiste (`.fold-head`), ihre Zellen werden ausgeblendet, die Beschriftung kommt per `::before` aus `data-fold`. Damit gilt weiterhin überall *Zeilenindex = op-Index* — Navigation, Merge-Pfeile, `updateMergeHighlights` und das Merge-Ergebnis brauchen keine Anpassung. Der Neuaufbau per `innerHTML` (~0,5 s bei 10.000 Zeilen) bleibt; das Einsparen liegt im Layout: bei der WLC-Referenz sind von 10.462 Zeilen 118 sichtbar, der Vergleich dauert gesamt 0,2 s statt 0,74 s.

**Geometrie läuft über `foldHead`.** Eine versteckte Zeile hat `offsetTop` 0 und würde die Binärsuche in `findRowAt` zerstören. `foldHead[i]` liefert den sichtbaren Stellvertreter jeder Zeile (die Leiste bzw. die Zeile selbst); `findRowAt(container, y, foldHead)` misst über ihn und gibt ihn zurück. `syncResultToDiff` setzt die Diff-Spalten bei einer eingeklappten Zielzeile auf die Leiste.

**Höhenausgleich:** `alignRowHeights` überspringt Zeilen mit Höhe 0, damit sie beim Aufklappen ihre natürliche Höhe haben. Nach jeder Änderung läuft `relayoutFolds(anchorOp, offset)`: Folds anwenden, ausgleichen, Minimap neu, und die Ankerzeile an dieselbe Bildschirmposition zurück — beim Klick auf eine Leiste bleibt sie stehen und der Inhalt öffnet sich darunter.

**Minimap pixelbasiert.** Mit eingeklappten Abschnitten passen op-Index und Pixelposition nicht mehr zusammen, Viewport-Markierung und Klick arbeiten aber in Pixeln. Die Segmente sitzen daher bei `row.offsetTop / scrollHeight` (in Prozent) und werden bei jeder Höhenänderung neu gebaut — Einklappen, Aufklappen und Breitenänderung (`scheduleAlign`). Erst alle Positionen lesen, dann gebündelt einfügen, damit es bei einem Layout-Durchlauf bleibt.

## DOM-Struktur (nach dem Vergleich)

```
.diff-wrapper
  .diff-container
    .diff-pane                    (Spalte A)
      .pane-header
      .pane-content               (scrollbar, id="scrollA", position: relative)
        .line[.added|.removed|.changed|.empty][.current-diff .nav-*][.chosen][.folded|.fold-head]
          .line-num
          .line-text
          .merge-cell             → button.merge-btn (→)
    .diff-pane                    (Spalte B, merge-cell vor line-text, ←)
  .minimap
    .minimap-track                (farbige Segmente)
    .minimap-viewport             (aktuelle Position)

.result-area[.open]
  .result-resizer                 (Ziehgriff, nur sichtbar wenn offen)
  .result-toggle
  .result-panels
    .result-pane
      .result-pane-header         → Kopieren / Speichern
      .result-content             (id="resultContent", position: relative)
        .line[.diff-line]         Ergebniszeile
        .line.gap-line            Lücken-Marker (nicht im Export)
```

## Theming

Umgesetzt über CSS Custom Properties auf dem `<html>`-Element. Umgeschaltet wird nur `data-theme="light"` bzw. `"dark"` — kein Neu-Rendern nötig. Ein Inline-Skript im `<head>` setzt beim Laden das System-Theme (`prefers-color-scheme`), bevor der erste Frame gezeichnet wird; dadurch entsteht kein Aufblitzen.

Die Verschiebung des Theme-Switch-Thumbs ist auf `.theme-toggle` eingeschränkt. Ohne diese Einschränkung würde die Regel jeden `.toggle-thumb` treffen und der Modus-Switch im Light-Theme mitwandern.

## Fehlerbehandlung

- **Dateilesen:** `reader.onerror`, `reader.onabort` und ein `try/catch` um `readAsText()`. Die Meldung erscheint an der betroffenen Datei, der Slot wird geleert und „Vergleichen" deaktiviert.
- **Vergleich:** `runCompare()` kapselt `compare()`. Bei einem unerwarteten Fehler erscheint ein Hinweis statt einer halb aufgebauten Ansicht; Details gehen in die Konsole.
- **Zwischenablage:** `navigator.clipboard.writeText()` kann bei fehlender Berechtigung oder unsicherem Kontext scheitern; der Button quittiert Erfolg bzw. Fehlschlag kurz.

## Bekannte Grenzen

- **Kein Dateipfad:** Browser geben ihn nicht heraus. Das `File`-Objekt kennt keinen, `input.value` liefert bewusst `C:\fakepath\<name>`, `webkitRelativePath` ist nur bei Ordner-Auswahl gefüllt. Angezeigt werden daher Größe und Änderungsdatum.
- **Näherung nur im Extremfall:** Überschreitet der Myers-Diff sein Rechenbudget (weitgehend gleiche Zeilen in völlig durchmischter Reihenfolge), übernimmt `fastLcs`; die Oberfläche weist darauf hin.
- **DOM ist der Engpass bei großen Dateien:** Bei 10.400 Zeilen entfallen von ~1,1 s nur ~40 ms auf den Vergleich, der Rest auf Seitenaufbau (~0,5 s) und `alignRowHeights` (~0,4 s).
- **Bedienelemente ohne Tastaturzugang:** Theme-Switch, Modus-Switch, Ergebnis-Aufklappen, Ziehgriff und Minimap sind noch nicht fokussierbar.
- **Mobil eng:** Bei 375 px Breite bleiben pro Spalte rund 93 px Textbreite. Technisch responsive, praktisch kaum nutzbar.
- **Abweichung vom Masterprompt:** Google Material Design ist nicht als gestalterische Grundlage verwendet; das Projekt nutzt ein eigenes Farbschema. Ebenso ist das GitHub-Repo öffentlich statt privat — das ist Voraussetzung für GitHub Pages im kostenlosen Plan.
