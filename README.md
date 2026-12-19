# Kristallwacht

Ein Labyrinth-Tower-Defense für eine Person, das komplett im Browser läuft. Jede Runde setzt du fünf zufällige Kristalle, behältst einen davon und baust aus dem Rest ein Felsenlabyrinth, durch das die Gegner zum Tor laufen müssen. Halte 40 Wellen durch.

## Starten

Das ganze Spiel steckt in einer einzigen Datei, `index.html`. Es gibt zwei Möglichkeiten:

- **Lokal:** `index.html` herunterladen und im Browser öffnen. Ohne Internetverbindung fehlen nur die Schriftarten, das Spiel läuft trotzdem.
- **GitHub Pages:** Ist Pages für dieses Repository aktiviert (Branch `main`, Ordner `/`), läuft das Spiel unter `https://baydiver.github.io/gem-td-browser/`.

Am besten spielt es sich am Desktop oder Tablet. Am Handy geht es auch, das Feld ist dort aber klein.

## Ziel

Die Gegner kommen links aus der **Quelle**, laufen der Reihe nach über die Wegpunkte **1 bis 5** und wollen rechts durch das **Tor**. Jeder Gegner, der durchkommt, kostet ein Leben, ein Koloss kostet fünf. Du startest mit 20 Leben und 10 Gold. Nach Welle 40 hast du gewonnen und kannst endlos weiterspielen.

## Ablauf einer Runde

1. **Kristalle setzen:** Klicke auf fünf freie Felder. An jeder Stelle entsteht ein zufälliger Kristall, Sorte und Stufe entscheidet der Zufall. Am Touchscreen tippst du ein Feld einmal zur Vorschau und ein zweites Mal zum Setzen.
2. **Einen behalten:** Wähle einen der fünf neuen Kristalle aus und klicke auf **Behalten**. Die anderen vier erstarren zu Fels.
3. **Welle starten:** Mit **Welle starten** oder der Leertaste laufen die Gegner los. Deine Kristalle greifen automatisch an.

Während einer Welle kannst du nichts setzen und keinen Fels abtragen. Schürfstufe erhöhen, Fusionstürme ausbauen und Fusionen aus vorhandenen Kristallen gehen dagegen jederzeit.

## Das Labyrinth

Fels und Kristalle blockieren das Feld, sie sind deine Mauern. Die Gegner nehmen immer den kürzesten freien Weg von Wegpunkt zu Wegpunkt. Je länger du diesen Weg machst, desto länger sind sie in Reichweite deiner Kristalle. Die gepunktete Linie zeigt den aktuellen Weg.

- Den Weg ganz versperren geht nicht. Ein Feld, das den Weg abschneiden würde, ist beim Darüberfahren rot markiert.
- Wegpunkte selbst kannst du nicht bebauen.
- Fels lässt sich zwischen den Wellen für **10 Gold** abtragen: Fels anklicken, dann **Abtragen**.
- **Motten** fliegen geradewegs von Wegpunkt zu Wegpunkt, das Labyrinth hält sie nicht auf. Vor einer Flugwelle zeigt eine gestrichelte Linie ihre Route.

## Kristalle

Es gibt sechs Sorten. Die Werte gelten für Stufe I.

| Sorte | Schaden | Angriffe je s | Reichweite | Besonderheit |
|---|---|---|---|---|
| Glut | 10 | 0,83 | 3,0 | Explosion: trifft Gegner im Umkreis mit 50 % Schaden |
| Frost | 7 | 1,00 | 3,0 | Verlangsamt um 24 % für 2 s, je Stufe 4 % mehr |
| Gift | 4 | 1,00 | 3,2 | Gift über 4 s, springt beim Tod auf Gegner in der Nähe über |
| Blitz | 9 | 0,91 | 3,0 | Kettenblitz auf 2 weitere Ziele, ab Stufe III 3, ab Stufe V 4 |
| Quarz | 14 | 0,71 | 3,6 | Chance auf kritische Treffer, ignoriert Rüstung |
| Echo | 6 | 1,25 | 2,8 | Markiert Ziele (sie nehmen mehr Schaden) und macht die 8 Nachbarfelder schneller |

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

## Fusionen

Liegen drei bestimmte Kristalle gleichzeitig auf dem Feld, kannst du sie zu einem Fusionsturm vereinen. Wähle einen der drei aus und klicke auf **Fusion**. Der gewählte Kristall wird zum Fusionsturm, die beiden anderen werden zu Fels. Das Rezeptbuch in der Seitenleiste hakt ab, welche Zutaten du schon hast.

- Zutaten können ältere Kristalle sein oder Kristalle aus der laufenden Runde. Ist ein neuer Kristall der Runde beteiligt, zählt die Fusion als deine Wahl für diese Runde, und die übrigen neuen Kristalle werden zu Fels.
- Fusionen nur aus älteren Kristallen gehen jederzeit, auch während einer Welle.
- Fusionstürme lassen sich mit Gold **zweimal ausbauen**. Jeder Ausbau bringt ×1,8 Schaden und etwas mehr Reichweite.

| Fusionsturm | Zutaten | Wirkung | Ausbau |
|---|---|---|---|
| Magmaherz | Glut III, Gift I, Quarz II | Große Explosion, setzt Gegner in Brand | 150 / 350 Gold |
| Gletscherdorn | Frost III, Quarz I, Echo I | Starke Verlangsamung und Frost-Aura | 150 / 350 Gold |
| Sturmkrone | Blitz III, Glut I, Frost II | Kettenblitz auf bis zu 6 Ziele, betäubt manchmal | 150 / 350 Gold |
| Fäulnisblüte | Gift III, Echo II, Blitz I | Giftwelle trifft alle Gegner im Umkreis | 150 / 350 Gold |
| Prismenauge | Quarz III, Blitz II, Echo II | Strahl, der auf demselben Ziel bis ×4 stärker wird | 150 / 350 Gold |
| Resonanzsäule | Echo III, Frost I, Gift II | Aura: Türme in der Nähe treffen härter und schneller | 150 / 350 Gold |
| Sonnenbrecher | Glut V, Quarz IV, Blitz III | Gewaltige Explosion mit kritischen Treffern | 450 / 900 Gold |
| Nullpunkt | Echo V, Gift IV, Frost III | Frisst 3 % der Lebenskraft je Treffer, ignoriert Rüstung | 450 / 900 Gold |

## Gold und Schürfstufe

Gold gibt es für jeden besiegten Gegner, in späteren Wellen mehr. Für jede überstandene Welle kommen 8 Gold plus die Wellennummer dazu.

Die **Schürfstufe** bestimmt, wie wahrscheinlich bessere Kristalle beim Setzen sind:

| Schürfstufe | Kosten | I | II | III | IV |
|---|---|---|---|---|---|
| 1 | Start | 100 % | | | |
| 2 | 20 Gold | 75 % | 25 % | | |
| 3 | 40 Gold | 55 % | 35 % | 10 % | |
| 4 | 70 Gold | 40 % | 40 % | 20 % | |
| 5 | 100 Gold | 30 % | 40 % | 25 % | 5 % |
| 6 | 140 Gold | 20 % | 40 % | 30 % | 10 % |
| 7 | 180 Gold | 15 % | 30 % | 40 % | 15 % |
| 8 | 230 Gold | 10 % | 25 % | 40 % | 25 % |

## Gegner

| Gegner | Eigenschaft |
|---|---|
| Läufer | Gewöhnliche Krabbler |
| Flitzer | Schnell, aber zerbrechlich |
| Panzerkäfer | Langsam, mit 35 % Rüstung. Quarz und Nullpunkt schlagen durch |
| Milben | Ein großer Schwarm schwacher Gegner, Flächenschaden hilft |
| Motten | Fliegen über das Labyrinth hinweg |
| Zähe | Heilen sich ständig, außer sie sind vergiftet |
| Koloss | Boss in jeder zehnten Welle. Kostet 5 Leben, wenn er durchkommt |

Ab Welle 16 tragen alle Gegner nach und nach etwas mehr Rüstung. In Welle 40 kommen zwei Kolosse.

## Steuerung

| Taste | Aktion |
|---|---|
| Leertaste | Welle starten, während einer Welle Pause |
| B | Ausgewählten Kristall behalten |
| V | Ausgewählten Kristall verschmelzen |
| 1, 2, 4 | Spieltempo 1×, 2×, 4× |
| P | Pause |
| Esc | Auswahl aufheben |

Ein Klick auf einen Kristall zeigt in der Seitenleiste seine Werte, seine Bilanz (besiegte Gegner, verursachter Schaden) und auf dem Feld seine Reichweite.

## Spielstand

Das Spiel speichert vor jeder Welle im Browser (localStorage). Lädst du die Seite während einer Welle neu, beginnt diese Welle von vorn. Dein bestes Ergebnis merkt sich das Spiel ebenfalls. **Neu** startet ein frisches Spiel.

## Tipps

- **Wegpunkt 3** liegt in der Mitte. Die Gegner kommen dort zweimal vorbei, Kristalle in seiner Nähe arbeiten doppelt.
- Baue das Labyrinth so, dass der Weg in Schleifen an deinen stärksten Kristallen vorbeiführt.
- Lass bei Flugwellen ein paar Kristalle in Reichweite der Wegpunkte stehen, denn genau dort fliegen die Motten durch.
- Gift ist das Mittel gegen Zähe, Quarz gegen Panzerkäfer, Glut gegen Milbenschwärme.
- Echo und Resonanzsäule wirken am besten direkt neben deinen stärksten Türmen.
- Früh in die Schürfstufe zu investieren lohnt sich, weil höhere Stufen auch die Fusionsrezepte erreichbar machen.
