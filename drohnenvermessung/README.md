# Drohnen-Aufmaß

Web-App zum Vermessen von Luftbildern einer DJI Mini 5 (Pro). Läuft komplett im Browser: Es werden keine Bilder hochgeladen. Projekte lassen sich lokal im Browser oder als Datei speichern.

**Öffnen:** `drohnenvermessung/index.html` im Browser öffnen (Chrome, Edge oder Firefox, aktuelle Version). Beim ersten Auswerten wird einmalig OpenCV (ca. 10 MB) von cdn.jsdelivr.net geladen.

## Ablauf

1. **Bilder**: JPEG-Fotos ablegen. Gelesen werden aus EXIF und DJI-XMP: GPS (Breite/Länge), relative Flughöhe, Gimbal-Neigung und -Richtung, Brennweite.
2. **Maßstab**: Die tatsächliche Länge des farbigen Maßstabs eingeben (Pflicht), optional die Farbe wählen. Liegt kein farbiger Maßstab im Bild, unter „Farbe“ **„Kein farbiger Maßstab (nur von Hand)“** wählen: Dann wird nicht gesucht (sonst können farbige Streifen, rostige Bleche oder Pflaster fälschlich als Maßstab erkannt werden), und eine bekannte Länge wird von Hand eingezeichnet.
3. **Auswerten**:
   - In jedem Bild wird der Maßstab automatisch gesucht: farbige, lange, gerade Objekte (auch gestreift), deren Länge zur erwarteten Pixellänge aus Flughöhe und Brennweite passt. Jeder Fund wird in voller Auflösung nachgemessen; Funde, die sich dort nicht bestätigen, werden verworfen, ebenso am Bildrand abgeschnittene. Ein Fund zählt nur, wenn er in den überlappenden Nachbarbildern an derselben Stelle gleich lang wieder erscheint. Die gefundenen Maßstäbe stehen mit Vorschaubild in der Liste: bitte kurz prüfen.
   - Wird kein Maßstab gefunden, erscheint eine Meldung mit „Maßstab manuell setzen“: den Maßstab im Luftbild von Hand einzeichnen (Linie vom Anfang bis zum Ende ziehen, Werkzeug „Maßstab“, Taste M), danach in der Vollauflösung die Enden genau setzen. Der eingezeichnete Maßstab wird genauso in die Berechnung übernommen.
   - Bildmerkmale (ORB) werden zwischen überlappenden Bildern verknüpft. Gesucht wird zuerst gezielt in der Nähe der GPS-Lage (robust bei sich wiederholenden Mustern wie Reihenhäusern, Solarfeldern, Parkplätzen), sonst frei im ganzen Bild. Grobe Fehlverknüpfungen werden schrittweise einzeln entfernt, ohne den Bildverbund zu trennen; danach werden noch fehlende Überlappungen an der berechneten Lage nachverknüpft. Fotos von verschiedenen Standorten werden über ihre GPS-Koordinaten zueinander gelegt; jeder Bildblock wird über seinen eigenen Maßstab kalibriert.
   - **Gelände**: Höhenunterschiede werden automatisch aus der Parallaxe zwischen überlappenden Bildern erkannt. Bildlagen und ein Höhenraster werden gemeinsam ausgeglichen (Bezug: mittlere Höhe der Maßstäbe). Die Höhe beider Maßstabsenden wird per Stereo-Korrelation gemessen und nach jeder Änderung (neuer Maßstab, Maßstab aus/an) neu bestimmt. Maßstäbe dürfen in verschiedenen Höhen liegen (Boden, Garagendach, Hausdach).
4. **Messen** (erst möglich, wenn ein Maßstab registriert ist): Strecke, Polylinie, Fläche in m² mit Umfang, Punkt mit Koordinaten.
   - An jedem Messpunkt wird die Höhe per Stereo-Korrelation in den Nachbarbildern bestimmt und der Höhenversatz herausgerechnet.
   - Dachkanten: Das Korrelationsfenster eines Punkts direkt auf einer Kante sieht beide Seiten. Deshalb wird zusätzlich 0,3–1 m nach innen gemessen (zum anderen Streckenende bzw. in die Fläche hinein), und die Höhe wird auf den Punkt fortgesetzt, auch auf geneigten Flächen. Liegt der Punkt sichtbar höher als die Fläche daneben (Fenster greift auf First oder Aufbau über) oder bricht die Höhe deutlich nach unten weg (Traufe), gilt die Flächenhöhe. Die Messinfo weist solche Punkte aus („Kante: Höhe aus der angrenzenden Fläche“).
   - Strecken und Flächen sind waagerecht (wie im Lageplan); zusätzlich werden Höhenunterschied und Schräglänge angezeigt.
   - Jede Messung zeigt eine Unsicherheit (95 %), rot über 0,5 m.
   - Gezeichnete Felder lassen sich benennen und einfärben (Palette oder eigene Farbe). Flächen haben eine einstellbare Deckkraft. Die Namen stehen auf der Karte (Schaltfläche „T“ oben rechts blendet sie aus).
   - Eine Fläche wird abgeschlossen, sobald der Startpunkt erneut angeklickt wird (er wird hervorgehoben, Hinweis „Fläche schließen“). Alternativ Doppelklick oder Enter.
   - Höhenkarte: Schaltfläche mit dem Berg-Symbol oben rechts.
   - Orthofoto (Standard, sobald das Höhenmodell steht): Jedes Foto wird über das Höhenmodell auf seine Bodenlage entzerrt (WebGL). So passen Boden, Dächer und Aufbauten an den Nähten zusammen und erscheinen in richtiger Größe. Unentzerrt ist ein Foto nur gedreht und skaliert und passt dann nur in einer Höhe zum Nachbarbild; bei 20 m Flughöhe springen Boden oder Dächer an den Nähten um bis zu mehrere Meter. Mit der Schaltfläche mit dem Trapez-Symbol oben rechts lässt sich zwischen beiden Ansichten umschalten (die Einstellung wird gemerkt). Die Messwerte hängen nicht von der Ansicht ab: Jeder Klick wird auf den Bildpunkt im sichtbaren Foto zurückgerechnet. Auf punktarmen Flächen (dunkle PV-Module) und direkt an Wänden kann das Orthofoto leicht wellig oder verzogen wirken, weil das Höhenmodell dort grob ist. Spiegelungen im Glas, die eine Höhe weit unter dem Gelände vortäuschen, werden verworfen.
   - Geonetz: Über den Bildern liegt standardmäßig ein dezentes Netz. Das metrische Gitter (Abstand passt sich dem Zoom an, jede 5. Linie kräftiger) wird ergänzt um farbige Höhenlinien aus dem Höhenraster (tief blau → hoch rot, jede 5. Linie dicker). So sind Höhenunterschiede auf einen Blick zu sehen. Im Orthofoto liegen Höhenlinien und Höhenkarte in Bodenlage wie die entzerrten Bilder. In der unentzerrten Ansicht werden sie dort gezeichnet, wo das Dach im gerade sichtbaren Foto liegt. Auf punktarmen Flächen (dunkle PV-Module) sind sie gröber, direkt an Traufkanten verlaufen sie etwas weich. Gitterabstand und Höhenlinien-Abstand stehen unten links in der Legende. Schaltfläche mit dem Netz-Symbol oben rechts blendet es aus (die Einstellung wird gemerkt). Der Lageplan-Export enthält das Netz, wenn es eingeblendet ist, und nennt die Abstände in der Fußzeile.
   - Karte drehen: Knöpfe oben rechts (90° links/rechts, Taste R bzw. Umschalt+R), frei um 360° mit dem Regler „Drehung“ unten links, durch Ziehen am Nordpfeil, mit Umschalt + Mausrad oder mit zwei Fingern. Klick auf den Nordpfeil stellt Norden wieder nach oben. Der Lageplan wird in der gedrehten Ausrichtung exportiert (mit passendem Nordpfeil); die Drehung wird im Projekt gespeichert.
5. **Exportieren**: Lageplan (JPG), Einzelfotos mit Einzeichnungen (GPS-Daten bleiben erhalten), Bericht (HTML, druckbar als PDF), CSV, GeoJSON (mit Farben und Höhen), Projektdatei; optional als ZIP.

## Bilder ohne GPS (z. B. weitergeleitete oder verkleinerte Fotos)

- Fehlen GPS und Flughöhe, werden die Bilder nur über ihre Bildmerkmale zusammengesetzt. Die Karte ist dann nicht eingenordet, und es gibt keine geografischen Koordinaten.
- Als Maßstab eignen sich bekannte Kanten, z. B. PV-Module laut Datenblatt (Werkzeug „Maßstab“, Länge eingeben). Nur Kanten nehmen, die waagerecht liegen: Auf einem geneigten Dach sind das die Kanten parallel zum First. Die Kante in Gefällerichtung erscheint im Luftbild um den Kosinus der Dachneigung verkürzt.
- Bei Modulen von Außenkante zu Außenkante messen, bei mehreren Modulen in einer Reihe über die ganze Reihe (genauer).
- Mehrere Maßstäbe in verschiedenen Bildern verwenden: Sie werden mit ihrer gemessenen Höhe (Stereo) gemeinsam ausgewertet; ein einzelner Ausreißer wird überstimmt.
- Höhen werden relativ zum mittleren Boden angegeben, Koordinaten lokal in Metern (Ost/Nord der Ausgangslage, nicht eingenordet). CSV und GeoJSON kennzeichnen das.
- Gemessen wird immer in dem Foto, das an der Klickstelle in der Karte zu sehen ist. Erst wenn die Höhen der Messpunkte berechnet sind (wenige Sekunden), ist der Wert endgültig.
- Auf PV-Modulreihen (sich wiederholendes Muster) kann die Stereo-Höhe eines einzelnen Punkts um ein bis zwei Dezimeter danebenliegen; an Dachkanten wird sie über die angrenzende Fläche korrigiert. Kurze Strecken (1–2 m) weichen dann um wenige Prozent ab. Bei längeren Strecken fällt das kaum ins Gewicht.
- Mit Original-Fotos (mit GPS und Flughöhe) sind Lage und Höhen deutlich stabiler.

## Niedrige Flughöhe und hohe Gebäude

- Getestet mit 37 Original-Fotos einer DJI Mini 5 Pro (4096 × 3072 px, 20 m Flughöhe, Dächer bis ca. 7 m hoch) und sechs PV-Modulkanten (1,134 m) als Maßstab auf Schuppen- und Hausdach: Prüfkanten (1,134 m und 1,762 m): 7 von 8 weichen um 0,5–2 % ab (höchstens 3,4 cm), eine an der Dachkante um rund 3 % (vor der Kantenkorrektur 11 %).
- Bei so geringer Flughöhe sind Dächer im Verhältnis sehr hoch (ein 7-m-Dach ist der Kamera ein Drittel näher als der Boden). Maßstäbe und Messungen auf verschiedenen Höhen werden über die Stereo-Höhen umgerechnet; Punkte an Dachkanten werden über die angrenzende Fläche korrigiert. Trotzdem können einzelne Punkte noch um ein bis zwei Dezimeter danebenliegen (eine kurze Strecke weicht dann um wenige Prozent ab). Messpunkte daher möglichst nicht direkt auf die Dachkante setzen, sondern auf gut strukturierte Flächen daneben, und kurze Strecken in einem zweiten Foto gegenprüfen.
- Mehr Flughöhe (30–50 m) verringert diesen Effekt deutlich.

## Projekte speichern

- **Speichern** (oder Strg+S): Das Projekt wird mit Name, Maßstäben, Verknüpfungen, Messungen und den Fotos im Browser gespeichert (IndexedDB). Neben dem Projektnamen steht, ob ungespeicherte Änderungen vorliegen.
- **Projekte …**: Liste der gespeicherten Projekte zum Öffnen oder Löschen; dort auch „Neues Projekt“ und „Projektdatei öffnen …“.
- **Als Datei sichern**: ZIP mit `projekt.json` und allen Fotos (bis ca. 3,9 GB), z. B. zur Weitergabe oder für einen anderen Rechner. Die Datei wird über „Projektdatei öffnen …“ wieder geladen.
- Ist der Browser-Speicher nicht verfügbar (z. B. in eingebetteten Ansichten), wird das Projekt ohne Fotos im privaten Konto-Speicher abgelegt. Beim Öffnen werden die Fotos dann erneut ausgewählt und über Name und Größe zugeordnet.
- Beim Öffnen werden die gespeicherten Ergebnisse direkt übernommen, ein erneutes Auswerten ist nicht nötig.

## Datenmenge

- Es gibt keine Upload-Grenze, weil nichts hochgeladen wird. Die Grenze ist der Arbeitsspeicher des Browsers.
- Die Anzeigeauflösung passt sich der Bildanzahl an: bis 40 Bilder 2048 px, bis 100 Bilder 1536 px, bis 250 Bilder 1024 px, darüber 768 px. Gemessen wird immer in den Originalpixeln.
- Empfohlen sind bis etwa 400 Bilder pro Projekt; über 500 erscheint ein Hinweis.

## Für ±0,5 m

- Senkrecht fotografieren (Gimbal −90°), gleiche Flughöhe, 60–80 % Überlappung.
- Maßstab ≥ 2 m, kräftige Farbe, möglichst flach liegend, nicht am Bildrand; besser zwei Maßstäbe (Kontrolle).
- Hanglagen und Hügel werden korrigiert, solange jeder Messpunkt in mindestens zwei Bildern zu sehen ist. Einheitlich gefärbte Flächen (z. B. glatte Dächer) liefern keine Stereo-Höhe; dort wird das Geländemodell verwendet.
