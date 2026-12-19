# Kristallwacht

Ein Labyrinth-Tower-Defense für eine Person, gebaut fürs Smartphone im Hochformat und als App installierbar. Jede Runde setzt du fünf zufällige Kristalle, behältst einen davon und baust aus dem Rest ein Felsenlabyrinth, durch das die Gegner zum Tor laufen müssen. Halte 40 Wellen durch.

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

Die Gegner kommen oben aus der **Quelle**, laufen der Reihe nach über die Wegpunkte **1 bis 5** und wollen unten durch das **Tor**. Jeder Gegner, der durchkommt, kostet ein Leben, ein Koloss kostet fünf. Du startest mit 20 Leben und 10 Gold. Nach Welle 40 hast du gewonnen und kannst endlos weiterspielen.

## Ablauf einer Runde

1. **Kristalle setzen:** Tippe ein freies Feld einmal an, es wird markiert. Ein zweites Tippen auf dasselbe Feld setzt dort einen Kristall, Sorte und Stufe entscheidet der Zufall. Das wiederholst du fünfmal. Mit der Maus reicht ein Klick.
2. **Einen behalten:** Wähle einen der fünf neuen Kristalle aus und klicke auf **Behalten**. Die anderen vier erstarren zu Fels.
3. **Welle starten:** Mit **Welle starten** oder der Leertaste laufen die Gegner los. Deine Kristalle greifen automatisch an.

Während einer Welle kannst du nichts setzen und keinen Fels abtragen. Schürfstufe erhöhen, Fusionstürme ausbauen und Fusionen aus vorhandenen Kristallen gehen dagegen jederzeit.

## Das Labyrinth

Fels und Kristalle blockieren das Feld, sie sind deine Mauern. Die Gegner nehmen immer den kürzesten freien Weg von Wegpunkt zu Wegpunkt. Je länger du diesen Weg machst, desto länger sind sie in Reichweite deiner Kristalle. Die gepunktete Linie zeigt den aktuellen Weg.

- Den Weg ganz versperren geht nicht. Ein Feld, das den Weg abschneiden würde, wird beim ersten Antippen rot markiert.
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

## Bedienung

Oben stehen Welle, Leben, Gold und Schürfstufe, rechts daneben das **Menü** (Spielregeln, Installieren, Vollbild, Vibration, Neues Spiel). Unter dem Spielfeld zeigt die Aktionsleiste, was gerade zu tun ist, und die passenden Knöpfe: **Behalten**, **Verschmelzen**, **Fusion**, **Welle starten**, **Tempo** und **Pause**.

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

## Tipps

- **Wegpunkt 3** liegt in der Mitte. Die Gegner kommen dort zweimal vorbei, Kristalle in seiner Nähe arbeiten doppelt.
- Baue das Labyrinth so, dass der Weg in Schleifen an deinen stärksten Kristallen vorbeiführt.
- Lass bei Flugwellen ein paar Kristalle in Reichweite der Wegpunkte stehen, denn genau dort fliegen die Motten durch.
- Gift ist das Mittel gegen Zähe, Quarz gegen Panzerkäfer, Glut gegen Milbenschwärme.
- Echo und Resonanzsäule wirken am besten direkt neben deinen stärksten Türmen.
- Früh in die Schürfstufe zu investieren lohnt sich, weil höhere Stufen auch die Fusionsrezepte erreichbar machen.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel |
| `manifest.webmanifest` | App-Beschreibung für die Installation (Name, Symbol, Vollbild, Hochformat) |
| `sw.js` | Service Worker, hält das Spiel offline spielbar |
| `icons/` | App-Symbole |
| `fonts/` | Schriften Alegreya SC und Alegreya Sans, SIL Open Font License (Lizenztexte im Ordner) |
