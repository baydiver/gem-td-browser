# Kristallwacht

Ein Labyrinth-Tower-Defense für eine Person, gebaut fürs Smartphone im Hochformat und als App installierbar. Jede Runde setzt du fünf zufällige Kristalle, behältst einen davon und baust aus dem Rest ein Felsenlabyrinth, durch das die Gegner zum Tor laufen müssen. Halte 50 Wellen durch.

## Auf dem Smartphone installieren

Das Spiel ist eine Web-App (PWA). Einmal installiert, startet es wie eine normale App vom Startbildschirm, im Vollbild und auch ohne Internet.

**Voraussetzung: GitHub Pages einschalten** (einmalig):

1. Auf GitHub im Repository **Settings → Pages** öffnen.
2. Bei **Source** „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`, **Save**.
3. Mit einem kostenlosen GitHub-Konto muss das Repository dafür öffentlich sein (**Settings → General → Danger Zone → Change visibility**).

Nach ein bis zwei Minuten ist das Spiel unter `https://baydiver.github.io/gem-td-browser/` erreichbar.

**Installieren auf einem Samsung-Smartphone:**

- **Chrome:** Adresse öffnen, oben rechts auf **⋮** tippen, dann **App installieren** oder **Zum Startbildschirm hinzufügen**.
- **Samsung Internet:** Adresse öffnen, unten auf **≡** tippen, dann **Seite hinzufügen zu → Startbildschirm**. Erscheint in der Adressleiste ein Download-Symbol, kannst du auch darauf tippen.
- Im Spiel selbst bietet **Menü → Als App installieren** denselben Schritt an, sobald der Browser ihn erlaubt.

Danach liegt **Kristallwacht** mit eigenem Symbol auf dem Startbildschirm. Die App öffnet im Vollbild und im Hochformat. Der Spielstand bleibt auf dem Gerät gespeichert.

**Updates:** Änderst du das Spiel und pushst es, holt sich die App die neue Fassung beim nächsten Start mit Internetverbindung. Damit auch Schriften und Symbole neu geladen werden, in `sw.js` die Konstante `VERSION` hochzählen.

## Ohne Installation spielen

- **Im Browser:** die Pages-Adresse oben einfach aufrufen. Im Menü gibt es einen Knopf für Vollbild.
- **Lokal:** das Repository herunterladen und `index.html` öffnen. Installieren und offline spielen geht so nicht, das Spiel selbst läuft aber.

## Ziel

Die Gegner kommen oben aus der **Quelle**, laufen der Reihe nach über die Wegpunkte **1 bis 4** und wollen unten durch das **Tor**. Jeder Gegner, der durchkommt, kostet ein Leben, ein Koloss kostet fünf. Du startest mit 20 Leben und 10 Gold. Nach Welle 50 hast du gewonnen und kannst endlos weiterspielen. Hattest du schon mit der älteren Fassung alle 40 Wellen geschafft, geht es mit Welle 41 weiter.

## Ablauf einer Runde

1. **Kristalle setzen:** Tippe ein freies Feld einmal an, es wird markiert. Ein zweites Tippen auf dasselbe Feld setzt dort einen Kristall, Sorte und Stufe entscheidet der Zufall. Das wiederholst du fünfmal. Mit der Maus reicht ein Klick.
2. **Einen behalten:** Wähle einen der fünf neuen Kristalle aus und klicke auf **Behalten**. Die anderen vier erstarren zu Fels.
3. **Welle starten:** Mit **Welle starten** oder der Leertaste laufen die Gegner los. Deine Kristalle greifen automatisch an.

Während einer Welle kannst du nichts setzen und keinen Fels entfernen. Schürfstufe erhöhen, Kristalle auf dem Feld verschmelzen, Fusionstürme ausbauen und Fusionen aus vorhandenen Kristallen gehen dagegen jederzeit.

## Das Labyrinth

Fels und Kristalle blockieren das Feld, sie sind deine Mauern. Solange nichts im Weg steht, laufen die Gegner in gerader Linie von Wegpunkt zu Wegpunkt. Die Wegpunkte sind so verteilt, dass diese Linien ein Kreuz aus Dreiecken bilden und sich in der Mitte zweimal schneiden. Steht etwas im Weg, nehmen die Gegner den kürzesten Umweg. Je länger du den Weg machst, desto länger sind sie in Reichweite deiner Kristalle.

Die gepunktete Linie zeigt den aktuellen Weg. Tippst du ein freies Feld zum ersten Mal an, zeigt eine gestrichelte rote Linie, wie der Weg verlaufen würde, wenn dort ein Kristall stünde. Eine Meldung sagt dir, um wie viele Felder er länger wird. Erst das zweite Tippen setzt den Kristall.

- Den Weg ganz versperren geht nicht. Ein Feld, das den Weg abschneiden würde, wird beim ersten Antippen rot markiert.
- Wegpunkte selbst kannst du nicht bebauen.
- Fels lässt sich zwischen den Wellen **kostenlos entfernen**: Fels antippen, dann **Fels entfernen**.
- **Motten** fliegen geradewegs von Wegpunkt zu Wegpunkt, das Labyrinth hält sie nicht auf. Vor einer Flugwelle zeigt eine gestrichelte Linie ihre Route.

## Kristalle

Es gibt neun Sorten. Die Werte gelten für Stufe I.

| Sorte | Schaden | Angriffe je s | Reichweite | Besonderheit |
|---|---|---|---|---|
| Glut | 10 | 0,83 | 3,0 | Explosion: trifft Gegner im Umkreis mit 50 % Schaden |
| Frost | 7 | 1,00 | 3,0 | Verlangsamt um 24 % für 2 s, je Stufe 4 % mehr |
| Gift | 4 | 1,00 | 3,2 | Gift über 4 s, springt beim Tod auf Gegner in der Nähe über |
| Blitz | 9 | 0,91 | 3,0 | Kettenblitz auf 2 weitere Ziele, ab Stufe III 3, ab Stufe V 4 |
| Quarz | 14 | 0,71 | 3,6 | Chance auf kritische Treffer, ignoriert Rüstung |
| Echo | 6 | 1,25 | 2,8 | Markiert Ziele (sie nehmen mehr Schaden) und macht die 8 Nachbarfelder schneller |
| Schatten | 8 | 1,00 | 3,2 | Bricht Rüstung: jeder Treffer senkt sie für 4 s, bis −30 %. Unter null nimmt der Gegner Zusatzschaden |
| Wind | 5 | 2,00 | 3,2 | Sehr schnell, doppelter Schaden gegen Flieger, wirft Gegner manchmal zurück |
| Dorn | 8 | 0,91 | 3,3 | Schießt auf 2 Ziele gleichzeitig, ab Stufe III auf 3, ab Stufe V auf 4 |

### Stufen

| Stufe | Name | Schaden |
|---|---|---|
| I | Roh | ×1 |
| II | Matt | ×2,3 |
| III | Klar | ×5 |
| IV | Funkelnd | ×11 |
| V | Strahlend | ×24 |
| VI | Ewig | ×52 |

Mit jeder Stufe steigt außerdem die Reichweite ein wenig. Die Zahl der Punkte unter einem Kristall zeigt seine Stufe. Stufe V und VI bekommst du nur durch Verschmelzen.

### Verschmelzen

Sind unter den fünf Kristallen einer Runde **zwei gleiche** (gleiche Sorte und gleiche Stufe), kannst du einen davon wählen und **Verschmelzen** klicken. Er steigt eine Stufe auf, die übrigen vier werden zu Fels. Bei **vier gleichen** steigt er sogar zwei Stufen. Höher als Stufe VI geht es nicht.

**Auch später auf dem Feld:** Stehen zwei gleiche Kristalle aus früheren Runden auf dem Feld, kannst du sie jederzeit verschmelzen. Tippe einen an, eine gestrichelte Linie zeigt seinen nächsten Partner, und **Verschmelzen** hebt ihn eine Stufe an. Der Partner wird zu Fels, dein Labyrinth bleibt also gleich.

## Fusionen

Liegen drei bestimmte Kristalle gleichzeitig auf dem Feld, kannst du sie zu einem Fusionsturm vereinen. Wähle einen der drei aus und klicke auf **Fusion**. Der gewählte Kristall wird zum Fusionsturm, die beiden anderen werden zu Fels. Das Rezeptbuch hakt ab, welche Zutaten du schon hast.

- Zutaten können ältere Kristalle sein oder Kristalle aus der laufenden Runde. Ist ein neuer Kristall der Runde beteiligt, zählt die Fusion als deine Wahl für diese Runde, und die übrigen neuen Kristalle werden zu Fels.
- Fusionen nur aus älteren Kristallen gehen jederzeit, auch während einer Welle.
- **Welche Rezepte ein Kristall ermöglicht:** In der Auswahlphase trägt jeder der fünf neuen Kristalle eine kleine Zahl, in der Aktionsleiste und auf dem Feld. Sie zeigt, in wie vielen Rezepten er steckt. **Grün** heißt: Eine Fusion ist sofort möglich. **Grau** heißt: Diese Fusionen hast du schon gebaut, im Rezeptbuch und bei den Fusions-Knöpfen sind sie ebenfalls ausgegraut. So sparst du nicht aus Versehen immer auf denselben Turm. Ein **↑** unten links markiert doppelte Steine, die mit einem gleichen Kristall zur nächsten Stufe verschmelzen können: ausgefüllt, wenn der Partner in derselben Runde liegt, umrandet, wenn er schon auf dem Feld steht. Für den gewählten Kristall nennt die Aktionsleiste die Rezepte beim Namen, etwa „Zutat für Magmaherz, Orkanherz“.
- Die **Details** (Knopf **Kristall**) listen für jeden Kristall und jeden Fusionsturm die Rezepte mit Zutaten und Häkchen auf. Dazu kommt, wofür er eine Stufe höher taugt und welchen Fusionsturm er ausbauen kann.
- Fusionstürme lassen sich **zweimal ausbauen**, und zwar mit Kristallen statt mit Gold. Gebraucht wird ein Kristall der ersten Kristall-Zutat, eine Stufe höher als im Rezept, beim zweiten Ausbau zwei Stufen höher. Ein höherer Kristall derselben Sorte geht auch. Er wird dabei zu Fels. Jeder Ausbau bringt ×1,8 Schaden und etwas mehr Reichweite.

### Einfache Fusionen

| Fusionsturm | Zutaten | Wirkung | Ausbau |
|---|---|---|---|
| Magmaherz | Glut III, Gift I, Quarz II | Große Explosion, setzt Gegner in Brand | Glut IV, dann Glut V |
| Gletscherdorn | Frost III, Quarz I, Echo I | Starke Verlangsamung und Frost-Aura | Frost IV, dann Frost V |
| Sturmkrone | Blitz III, Glut I, Frost II | Kettenblitz auf bis zu 6 Ziele, betäubt manchmal | Blitz IV, dann Blitz V |
| Fäulnisblüte | Gift III, Echo II, Blitz I | Giftwelle trifft alle Gegner im Umkreis | Gift IV, dann Gift V |
| Prismenauge | Quarz III, Blitz II, Echo II | Strahl, der auf demselben Ziel bis ×4 stärker wird | Quarz IV, dann Quarz V |
| Resonanzsäule | Echo III, Frost I, Gift II | Aura: Türme in der Nähe treffen härter und schneller | Echo IV, dann Echo V |
| Nachtschleier | Schatten III, Echo I, Gift II | Schwächungsfeld: Gegner im Umkreis verlieren Rüstung | Schatten IV, dann Schatten V |
| Wirbelsturm | Wind III, Frost I, Dorn II | Sehr schnelle Angriffe, wirft Gegner oft zurück | Wind IV, dann Wind V |
| Dornenkranz | Dorn III, Gift I, Wind II | Giftige Dornen auf bis zu 6 Ziele | Dorn IV, dann Dorn V |
| Obsidianklinge | Schatten III, Quarz II, Glut I | Wuchtige kritische Treffer, bricht Rüstung | Schatten IV, dann Schatten V |
| Sternsplitter | Dorn III, Quarz I, Blitz II | Splitter auf 4 Ziele mit kritischen Treffern | Dorn IV, dann Dorn V |
| Sturmauge | Wind III, Echo II, Quarz I | Holt Flieger vom Himmel, Tempo-Aura für Nachbarn | Wind IV, dann Wind V |

### Starke Fusionen

| Fusionsturm | Zutaten | Wirkung | Ausbau |
|---|---|---|---|
| Sonnenbrecher | Glut V, Quarz IV, Blitz III | Gewaltige Explosion mit kritischen Treffern | Glut VI, dann Glut VI |
| Nullpunkt | Echo V, Gift IV, Frost III | Frisst 3 % der Lebenskraft je Treffer, ignoriert Rüstung | Echo VI, dann Echo VI |
| Mondfinsternis | Schatten V, Dorn IV, Gift III | Schattenwelle trifft alle im Umkreis und bricht Rüstung | Schatten VI, dann Schatten VI |
| Orkanherz | Wind V, Blitz IV, Glut III | Kettenblitz auf 7 Ziele, wirft Gegner zurück | Wind VI, dann Wind VI |

### Meisterstücke

Zwei bestimmte Fusionstürme und ein Kristall ergeben ein Meisterstück. Wähle einen der beiden Fusionstürme aus und tippe auf **Fusion**. Er wird zum Meisterstück, der andere Fusionsturm und der Kristall werden zu Fels. Meisterstücke tragen einen goldenen Ring und lassen sich ebenfalls zweimal ausbauen.

| Meisterstück | Zutaten | Wirkung | Ausbau |
|---|---|---|---|
| Kristallherz | Magmaherz, Gletscherdorn, Quarz IV | Feuer und Eis: Explosion, Brand und starke Verlangsamung | Quarz V, dann Quarz VI |
| Gewitterfront | Sturmkrone, Wirbelsturm, Blitz V | Kettenblitz auf 9 Ziele, betäubt und wirft zurück | Blitz VI, dann Blitz VI |
| Schattenprisma | Prismenauge, Nachtschleier, Echo V | Strahl bis ×6 auf einem Ziel, löscht dessen Rüstung | Echo VI, dann Echo VI |

## Gold und Schürfstufe

Gold gibt es für jeden besiegten Gegner, in späteren Wellen mehr. Für jede überstandene Welle kommen 8 Gold plus die Wellennummer dazu. Gold brauchst du nur für die Schürfstufe.

Die **Schürfstufe** bestimmt, wie wahrscheinlich bessere Kristalle beim Setzen sind:

| Schürfstufe | Kosten | I | II | III | IV | V |
|---|---|---|---|---|---|---|
| 1 | Start | 100 % | | | | |
| 2 | 20 Gold | 75 % | 25 % | | | |
| 3 | 40 Gold | 55 % | 35 % | 10 % | | |
| 4 | 70 Gold | 40 % | 40 % | 20 % | | |
| 5 | 100 Gold | 30 % | 40 % | 25 % | 5 % | |
| 6 | 140 Gold | 20 % | 40 % | 30 % | 10 % | |
| 7 | 180 Gold | 15 % | 30 % | 40 % | 15 % | |
| 8 | 230 Gold | 10 % | 25 % | 40 % | 25 % | |
| 9 | 300 Gold | 5 % | 20 % | 40 % | 30 % | 5 % |
| 10 | 400 Gold | | 15 % | 35 % | 40 % | 10 % |

## Gegner

| Gegner | Eigenschaft |
|---|---|
| Läufer | Gewöhnliche Krabbler |
| Flitzer | Schnell, aber zerbrechlich |
| Panzerkäfer | Langsam, mit 35 % Rüstung. Quarz und Nullpunkt schlagen durch |
| Milben | Ein großer Schwarm schwacher Gegner, Flächenschaden hilft |
| Motten | Fliegen über das Labyrinth hinweg |
| Zähe | Heilen sich ständig, außer sie sind vergiftet |
| Spalter | Ab Welle 41. Zerfällt beim Tod in drei schnelle Brutlinge, die weiterlaufen |
| Koloss | Boss in jeder zehnten Welle. Kostet 5 Leben, wenn er durchkommt |

Ab Welle 16 tragen alle Gegner nach und nach etwas mehr Rüstung. Ab Welle 41 sind die Wellen größer. Im Finale, Welle 50, kommen zwei Kolosse.

## Bedienung

Oben stehen Welle, Leben, Gold und Schürfstufe, rechts daneben das **Menü** (Spielregeln, Installieren, Vollbild, Vibration, Neues Spiel). Unter dem Spielfeld zeigt die Aktionsleiste, was gerade zu tun ist, und die passenden Knöpfe: **Behalten**, **Verschmelzen**, **Fusion**, **Welle starten**, **Tempo** und **Pause**.

**Zoomen:** Mit zwei Fingern auseinanderziehen vergrößert das Spielfeld (bis dreifach), zusammenziehen verkleinert es. Im vergrößerten Feld verschiebst du die Ansicht mit einem Finger. Die Knöpfe **+** und **−** unten rechts am Feld zoomen ebenfalls, bei einem ausgewählten Kristall auf diesen zu. Am Computer geht es mit dem Mausrad.

Die vier Knöpfe ganz unten öffnen Details von unten herein:

- **Kristall:** Werte, Wirkung und Bilanz des ausgewählten Kristalls
- **Rezepte:** das Rezeptbuch, ein Punkt zeigt, dass eine Fusion bereit ist
- **Schürfen:** Wahrscheinlichkeiten und Ausbau der Schürfstufe, ein Punkt zeigt, dass genug Gold da ist
- **Welle:** die nächste Welle

Ein Tipp auf das Spielfeld oder auf **Schließen** klappt die Details wieder ein. Auf einem großen Bildschirm stehen sie dauerhaft rechts neben dem Feld.

Mit Tastatur:

| Taste | Aktion |
|---|---|
| Leertaste | Welle starten, während einer Welle Pause |
| B | Ausgewählten Kristall behalten |
| V | Ausgewählten Kristall verschmelzen |
| 1, 2, 4 | Spieltempo 1×, 2×, 4× |
| P | Pause |
| Esc | Auswahl aufheben |

Ein ausgewählter Kristall zeigt auf dem Feld seine Reichweite.

## Spielstand

Das Spiel speichert vor jeder Welle auf dem Gerät (localStorage). Schließt du die App während einer Welle, beginnt diese Welle beim nächsten Start von vorn. Wechselst du nur kurz in eine andere App, pausiert das Spiel. Während einer Welle bleibt der Bildschirm an. Dein bestes Ergebnis merkt sich das Spiel ebenfalls. **Menü → Neues Spiel** startet von vorn.

In der Claude-Vorschau (Artifact) speichert das Spiel zusätzlich in deinem Claude-Konto, privat und nur für dich. Kann der Browser gar nicht speichern, weist die Spielanleitung darauf hin.

## Tipps

- In der **Mitte des Feldes** kreuzen sich die Wege von 1 nach 2 und von 3 nach 4. Die Gegner kommen dort zweimal vorbei, Kristalle in der Mitte arbeiten doppelt.
- Baue das Labyrinth so, dass der Weg in Schleifen an deinen stärksten Kristallen vorbeiführt.
- Die Motten fliegen genau die geraden Linien zwischen den Wegpunkten. Lass dort ein paar Kristalle in Reichweite stehen.
- Behalte für Fusionstürme passende höhere Kristalle, statt sie zu verschmelzen, dann kannst du sie später ausbauen.
- Gift ist das Mittel gegen Zähe, Quarz und Schatten gegen Panzerkäfer, Glut und Dorn gegen Milbenschwärme, Wind gegen Motten.
- Echo und Resonanzsäule wirken am besten direkt neben deinen stärksten Türmen.
- Früh in die Schürfstufe zu investieren lohnt sich, weil höhere Stufen auch die Fusionsrezepte erreichbar machen. Die Stufen 9 und 10 bringen sogar Kristalle der Stufe V und sind ein gutes Ziel für das viele Gold im späten Spiel.
- Gegen Spalter helfen Flächenschaden und Ketten, weil die Brutlinge dicht beieinander laufen.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel |
| `manifest.webmanifest` | App-Beschreibung für die Installation (Name, Symbol, Vollbild, Hochformat) |
| `sw.js` | Service Worker, hält das Spiel offline spielbar |
| `icons/` | App-Symbole |
| `fonts/` | Schriften Alegreya SC und Alegreya Sans, SIL Open Font License (Lizenztexte im Ordner) |
