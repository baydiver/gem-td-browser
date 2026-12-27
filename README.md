# Kristallwacht

Ein Labyrinth-Tower-Defense mit Edelsteinen für eine Person, gebaut fürs Smartphone im Hochformat und als App installierbar. Jede Runde setzt du fünf zufällige Edelsteine, behältst einen davon und baust aus dem Rest ein Felsenlabyrinth, durch das die Gegner zum Tor laufen müssen.

## Spielmodi

Beim Start eines neuen Spiels wählst du:

- **Kampagne:** 50 Wellen mit 20 Leben. Hältst du alle 50, folgt das Finale, der **Schadenstest**: Ein unverwundbarer Prüfkoloss läuft einmal durch dein ganzes Labyrinth, vom Start bis zum Tor. Jeder Schaden, den er dabei abbekommt, wird gezählt. Die Summe kommt in deine Bestenliste.
- **Endlos:** 99 Leben, und die Wellen hören nicht auf. Ab Welle 50 werden sie mit jeder Welle stärker, alle zehn Wellen kommen mehr Kolosse. Wie viele Wellen du gehalten hast, kommt in die Endlos-Bestenliste.

  Ab Welle 51 ist **jede dritte Welle gemischt** (51, 54, 57, 63 …), die Bosswellen alle zehn Wellen bleiben. Drei Muster wechseln sich ab:
  - **Boden und Luft:** 12 Bodengegner (Läufer, Flitzer oder Panzerkäfer) und 8 Motten kommen abwechselnd, also gleichzeitig.
  - **Kleine Kolosse:** drei Jungkolosse, kleinere Bosse, die beim Durchkommen 3 Leben kosten. Dazwischen kommen je fünf Läufer und Flitzer.
  - **Großer Mix:** 6 Panzerkäfer, 6 Zähe und 18 Milben durcheinander.

Die Bestenliste findest du im Menü unter **Spiel**. Sie speichert die zehn besten Ergebnisse je Modus auf deinem Gerät.

## Auf dem Smartphone installieren

Das Spiel ist eine Web-App (PWA) und läuft unter `https://baydiver.github.io/gem-td-browser/`. Einmal installiert, startet es wie eine normale App vom Startbildschirm, im Vollbild und auch ohne Internet.

- **Chrome:** Adresse öffnen, oben rechts auf **⋮** tippen, dann **App installieren** oder **Zum Startbildschirm hinzufügen**.
- **Samsung Internet:** Adresse öffnen, unten auf **≡** tippen, dann **Seite hinzufügen zu → Startbildschirm**.
- Im Spiel selbst bietet **Menü → Als App installieren** denselben Schritt an, sobald der Browser ihn erlaubt.

**Updates:** Änderst du das Spiel und pushst es, holt sich die App die neue Fassung beim nächsten Start mit Internetverbindung. Damit auch Schriften und Symbole neu geladen werden, in `sw.js` die Konstante `VERSION` hochzählen.

**Ohne Installation:** Die Adresse oben im Browser aufrufen, im Menü gibt es einen Knopf für Vollbild. Lokal geht es auch: Repository herunterladen und `index.html` öffnen. Installieren und offline spielen funktioniert so aber nicht.

## Die Karte

Das Spielfeld füllt den ganzen Bildschirm und hat 21 × 39 bebaubare Felder. Auf üblichen Handys mit Seitenverhältnis 20:9 nutzt es damit die ganze Höhe. Oben und unten liegt außerhalb des Spielfelds ein Felsrand. Darin sitzen die **Quelle**, aus der die Gegner kommen, und das **Tor**, durch das sie das Feld verlassen wollen. Ein schmaler Gang verbindet beide mit dem Spielfeld. Felsrand, Gang und die Felder direkt am Eingang lassen sich nicht bebauen, Quelle und Tor kann man also nicht zubauen. Dazwischen laufen die Gegner der Reihe nach über die Wegpunkte **1 bis 4**. Um jeden dieser Wegpunkte liegen mindestens 6 freie Felder bis zum Rand, nach oben und unten sogar 9. Jeder Gegner, der durchkommt, kostet ein Leben, ein Koloss fünf. Du startest mit 10 Gold.

## Ablauf einer Runde

1. **Edelsteine setzen:** Tippe ein freies Feld einmal an, es wird markiert, und eine gestrichelte Linie zeigt den neuen Weg. Ein zweites Tippen auf dasselbe Feld setzt dort einen Edelstein, Sorte und Stufe entscheidet der Zufall. Das wiederholst du fünfmal. Mit der Maus reicht ein Klick.
2. **Einen behalten:** Nach dem fünften Stein öffnet sich die **Auswahlkarte** am unteren oder oberen Rand, dort, wo sie deine neuen Steine möglichst nicht verdeckt. Oben in der Karte wechselst du zwischen den fünf Steinen, darunter stehen Werte und Rezept, unten **Behalten**, **Verschmelzen** oder **Fusion**. Genau einer der fünf bleibt, die anderen erstarren zu Fels.
3. **Welle starten:** Der Knopf auf der Quelle zeigt jetzt **Start**. Antippen, dann **Welle starten**, oder die Leertaste drücken. Die Gegner laufen los. Deine Edelsteine greifen automatisch an.

Während einer Welle kannst du nichts setzen, keinen Fels entfernen und nichts versetzen. Schürfstufe erhöhen, verschmelzen, veredeln, ausbauen und Fusionen aus vorhandenen Edelsteinen gehen dagegen jederzeit.

### Was die Auswahlkarte zeigt

Zu jedem neuen Stein steht in der Karte die Fusion, zu der er gehört:

- **Schon gebaut?** „Noch nicht gebaut“, „1× auf dem Feld“ oder „verbaut in Juwelenherz“. Fehlt eine schon verbaute Fusion noch für ein anderes Meisterstück, steht das ebenfalls da.
- **Zutaten:** Ein **grüner Haken ✓** steht nur bei Steinen, die fest auf dem Feld stehen. Neue Steine, die noch zur Auswahl liegen, sind **blau** und mit **neu** markiert, der gewählte Stein ist ganz blau. Steht ein Stein schon fest und liegt zusätzlich neu zur Auswahl, siehst du beides: „✓ auch neu“. Was gestrichelt ist, **fehlt** noch.
- **Stand:** zum Beispiel „2 von 3 da, wenn du ihn behältst“ oder „Behalten macht die Fusion komplett“. Hast du die Fusion schon gebaut, gilt der Stand für ein weiteres Exemplar.

Die Marken auf dem Feld fassen das zusammen: **2/3** heißt, mit diesem Stein hättest du zwei von drei Zutaten. **Grün** heißt, damit ist alles da. **Grau** heißt, diese Fusion hast du schon gebaut. Ein **↑** markiert doppelte Steine, die zur nächsten Stufe verschmelzen können, ausgefüllt in derselben Runde, umrandet auf dem Feld.

**Vertippt?** **Auswahl zurücknehmen** stellt die fünf Steine wieder her. Das geht, bis du die Welle startest oder etwas anderes änderst. Außerdem reagieren die Knöpfe in den Fenstern über dem Feld erst, wenn das Fenster einen Moment offen ist, damit ein schneller zweiter Tipp nichts bestätigt.

### Favorit

Im **Rezeptbuch** (und in den Details eines Steins) hat jedes Rezept einen **Stern**. Damit markierst du eine Fusion, ein Meisterstück oder ein Großmeisterstück als Favoriten, immer eines zur Zeit.

- Kommt beim Setzen ein Stein, der dir dafür noch fehlt, meldet das Spiel es sofort. Der Stein trägt auf dem Feld und in der Auswahlkarte einen **goldenen Stern**.
- Bei Meisterstücken zählt alles bis hinunter zu den einzelnen Edelsteinen. Ist zum Beispiel Juwelenherz dein Favorit und fehlt dir die Eisfacette, bekommen auch deren fehlende Zutaten einen Stern.
- Oben im Rezeptbuch steht der Favorit mit allem, was noch fehlt. Ist er gebaut, verschwindet die Markierung, und du kannst den nächsten wählen.

## Das Labyrinth

Fels und Edelsteine blockieren das Feld, sie sind deine Mauern. Solange nichts im Weg steht, laufen die Gegner in gerader Linie von Wegpunkt zu Wegpunkt. Diese Linien bilden ein Kreuz aus Dreiecken und schneiden sich in der Mitte zweimal. Steht etwas im Weg, nehmen die Gegner den kürzesten Umweg. Je länger du den Weg machst, desto länger sind sie in Reichweite.

- Den Weg ganz versperren geht nicht. Ein Feld, das ihn abschneiden würde, wird beim ersten Antippen rot markiert.
- Wegpunkte, Felsrand, Gang und die Felder am Eingang kannst du nicht bebauen.
- Fels lässt sich zwischen den Wellen **kostenlos entfernen**: Fels antippen, dann **Fels entfernen**.
- Beim Setzen der fünf Edelsteine geht es auch **direkt auf einem Fels**: Fels antippen, dann **Edelstein setzen**. Der Weg bleibt dabei gleich. Behältst du einen anderen Stein, liegt dort wieder Fels.
- **Motten** fliegen geradewegs von Wegpunkt zu Wegpunkt, das Labyrinth hält sie nicht auf.

## Edelsteine

Es gibt sieben Sorten, im Endlos-Modus ab Schürfstufe 10 neun. Die Werte gelten für Stufe I.

| Edelstein | Schaden | Angriffe je s | Reichweite | Besonderheit |
|---|---|---|---|---|
| Mondstein | 8 | 1,00 | 3,0 | Verlangsamt um 24 % für 2 s, je Stufe 4 % mehr |
| Peridot | 14 | 0,67 | 3,2 | Kräftiger Treffer, dazu Gift, das bleibt und sich stapelt (siehe unten) |
| Citrin | 9 | 0,91 | 3,0 | Kettenblitz auf 2 weitere Ziele, ab Stufe III 3, ab Stufe V 4 |
| Zirkon | 14 | 0,71 | 3,6 | Chance auf kritische Treffer, ignoriert Rüstung |
| Tansanit | 6 | 1,25 | 2,8 | Markiert Ziele (sie nehmen mehr Schaden) und macht die 8 Nachbarfelder schneller |
| Onyx | 9 | 1,00 | 3,2 | Bricht Rüstung: jeder Treffer senkt sie für 4 s, bis −30 %. Unter null nimmt der Gegner Zusatzschaden |
| Türkis | 5 | 2,00 | 3,2 | Sehr schnell, doppelter Schaden gegen Flieger, wirft Gegner manchmal zurück |
| Granat (Endlos) | 10 | 0,83 | 3,1 | Explosion: trifft auch Gegner rund um das Ziel mit 60 % Schaden, der Radius wächst je Stufe |
| Turmalin (Endlos) | 6 | 1,00 | 3,3 | Schießt auf 2 Ziele gleichzeitig, ab Stufe III auf 3, ab Stufe V auf 4 |

### Stufen

| Stufe | Name | Schaden |
|---|---|---|
| I | Roh | ×1 |
| II | Matt | ×2,3 |
| III | Klar | ×5 |
| IV | Funkelnd | ×11 |
| V | Strahlend | ×24 |
| VI | Ewig | ×52 |

Mit jeder Stufe steigt die Reichweite ein wenig. Die Punkte unter einem Edelstein zeigen seine Stufe. Welche Stufen beim Setzen vorkommen, bestimmt die Schürfstufe (siehe unten). Auf jeder Schürfstufe bleiben auch die niedrigeren Stufen möglich, nur seltener.

### Gift

Der Treffer selbst macht sofort Schaden. Dazu kommt Gift, das **jede Sekunde** wirkt und bleibt, bis der Gegner tot ist oder durchs Tor kommt. Jeder weitere Treffer macht das Gift stärker, **ohne Obergrenze**. Beim Peridot sind das je Treffer 20 % des Grundschadens:

| Peridot | Treffer | Gift je Sekunde | jeder weitere Treffer | nach 3 Treffern | nach 50 Treffern |
|---|---|---|---|---|---|
| I | 14 | 1 | +0,2 | 1,4 | 10,8 |
| II | 32 | 2 | +0,4 | 2,8 | 21,6 |
| III | 70 | 3 | +0,6 | 4,2 | 32,4 |
| IV | 154 | 5 | +1 | 7 | 54 |
| V | 336 | 8 | +1,6 | 11,2 | 86,4 |
| VI | 728 | 14 | +2,8 | 19,6 | 151,2 |

- Fusionstürme mit Gift treffen viel öfter oder viele Gegner zugleich. Bei ihnen legt jeder weitere Treffer 10 % dazu. Die genauen Werte stehen in den Details.
- Treffen verschiedene Gifttürme denselben Gegner, zählt der stärkste Grundschaden, und alle Treffer stapeln zusammen.
- Gift ignoriert Rüstung. Stirbt ein vergifteter Gegner, springt der Grundschaden auf Nachbarn über, die noch kein Gift haben.
- Zähe heilen sich nicht mehr, sobald sie einmal vergiftet sind.
- Bei Kolossen siehst du den Giftschaden als grüne Zahl. Je länger dein Labyrinth, desto stärker wird Gift, es ist das Mittel gegen Bosse.

### Verschmelzen und Veredeln

- **In derselben Runde:** Sind unter den fünf neuen Edelsteinen zwei gleiche (gleiche Sorte und Stufe), wählst du einen davon und tippst auf **Verschmelzen**. Er steigt eine Stufe auf, bei vier gleichen sogar zwei.
- **Auf dem Feld:** Zwei gleiche Edelsteine aus früheren Runden kannst du jederzeit verschmelzen. Eine gestrichelte Linie zeigt den Partner, der danach zu Fels wird.
- **Veredeln (ab Welle 20):** Ein einzelner Edelstein lässt sich für Gold eine Stufe anheben, wie eine kleine Fusion ohne Partner. Das kostet 60 Gold für Stufe II, 120 für III, 240 für IV, 480 für V und 960 für VI.

## Fusionen

Stehen alle Zutaten eines Rezepts auf dem Feld, wählst du eine davon und tippst auf **Fusion**. Der gewählte Edelstein wird zum Fusionsturm, die übrigen Zutaten werden zu Fels.

Es gibt Fusionen aus **3, 4 und 5 Edelsteinen**. **Jeder Edelstein von Stufe I bis V steckt in genau einem Rezept:** Sieben Sorten mal fünf Stufen ergeben 35 Edelsteine, und die neun Rezepte verwenden jeden davon genau einmal. Granat und Turmalin haben eigene Rezepte (siehe unten), auch dort steckt jeder Stein in genau einem. Edelsteine der Stufe VI stecken in keinem Rezept. Sie sind für sich stark und dienen zum Ausbau.

- **Pro Runde kommt nur ein Stein dazu.** Neue Steine lassen sich nicht mit Steinen auf dem Feld mischen. Fehlt dir noch einer, behältst du ihn und fusionierst danach vom Feld aus, auch noch vor der Welle.
- **Sofort in der Auswahl** geht eine Fusion nur, wenn alle Zutaten in derselben Runde gekommen sind. Sie zählt dann als deine Wahl für diese Runde.
- Jede Fusion darfst du mehrmals bauen, zum Beispiel zwei Eisfacetten. Für die nächste brauchst du alle Zutaten noch einmal.
- Die **Details** (im Fenster am Stein oder im Menü unter **Edelstein**) und das **Rezeptbuch** im Menü zeigen für jedes Rezept denselben Stand wie die Auswahlkarte: gebaut, verbaut, vorhanden oder fehlend.

**Ausbau:** Fusionstürme haben fünf Ausbaustufen, jede bringt ×1,8 Schaden und etwas mehr Reichweite.

- **Stufe 2 und 3 mit Edelsteinen:** Gebraucht wird ein Edelstein der ersten Zutat, eine Stufe höher als im Rezept, für Stufe 3 zwei Stufen höher. Ein höherer derselben Sorte geht auch. Er wird dabei zu Fels.
- **Stufe 4 und 5 mit Gold:** 1.200 und 1.600 Gold.

### Fusionen aus 3 Edelsteinen

| Fusionsturm | Zutaten | Wirkung |
|---|---|---|
| Giftfunke | Peridot I, Türkis I, Citrin II | Kettenblitz, der vergiftet |
| Eisfacette | Zirkon I, Tansanit I, Mondstein II | Kritisch, verlangsamt und markiert |
| Schattengift | Onyx I, Citrin I, Peridot II | Giftwelle auf alle im Umkreis, bricht Rüstung |
| Mondklinge | Mondstein I, Onyx II, Zirkon II | Kritisch, bricht Rüstung, bremst |

### Fusionen aus 4 Edelsteinen

| Fusionsturm | Zutaten | Wirkung |
|---|---|---|
| Hagelsturm | Türkis II, Mondstein III, Citrin III, Zirkon III | Große Explosion, verlangsamt, stark gegen Flieger |
| Nachtranke | Tansanit II, Peridot III, Onyx III, Türkis III | Giftige Geschosse auf 5 Ziele, bricht Rüstung |

### Fusionen aus 5 Edelsteinen

| Fusionsturm | Zutaten | Wirkung |
|---|---|---|
| Sternenprisma | Tansanit III, Mondstein IV, Zirkon IV, Citrin V, Onyx V | Strahl bis ×5, löscht Rüstung, Frost-Aura |
| Seelenfrost | Peridot IV, Türkis IV, Onyx IV, Mondstein V, Tansanit V | Welle auf alle im Umkreis: frisst 3 % Lebenskraft, vergiftet, bremst |
| Himmelszorn | Citrin IV, Tansanit IV, Peridot V, Zirkon V, Türkis V | Kettenblitz auf 9 Ziele, kritisch, betäubt, wirft zurück |

### Meisterstücke

Zwei bestimmte Fusionstürme ergeben ein Meisterstück, ganz ohne weiteren Edelstein. Wähle einen der beiden aus und tippe auf **Fusion**. Er wird zum Meisterstück, der andere zu Fels. Meisterstücke tragen einen goldenen Ring und werden mit Gold ausgebaut: 400, 800, 1.200 und 1.600 Gold.

| Meisterstück | Zutaten | Wirkung |
|---|---|---|
| Juwelenherz | Giftfunke, Eisfacette | Kettenblitz auf 6 Ziele, kritisch, vergiftet, bremst |
| Schattenkrone | Schattengift, Mondklinge | Drei Ziele, kritisch, giftig, bricht Rüstung |
| Gewitterkrone | Hagelsturm, Nachtranke | Explosive Geschosse auf 3 Ziele, giftig, bremst |
| Polarlicht | Sternenprisma, Seelenfrost | Strahl bis ×7, löscht Rüstung, eisige Aura |
| Sturmherz | Himmelszorn, Hagelsturm | Kettenblitz auf 11 Ziele, betäubt, wirft zurück, stark gegen Flieger |
| Pestkrone | Nachtranke, Schattengift | Giftige Geschosse auf 8 Ziele, bricht viel Rüstung |

### Großmeisterstücke

Zwei Meisterstücke ergeben ein Großmeisterstück, die stärksten Türme im Spiel. Sie tragen einen zweiten, gestrichelten Ring. Ausgebaut werden sie mit Gold: 800, 1.600, 2.400 und 3.200.

| Großmeisterstück | Zutaten | Wirkung |
|---|---|---|
| Juwelenkaiser | Juwelenherz, Schattenkrone | Kettenblitz auf 8 Ziele, kritisch, giftig, bricht Rüstung, bremst |
| Weltenstein | Gewitterkrone, Polarlicht | Gewaltige Explosionen auf 4 Ziele, kritisch, giftig, bricht Rüstung, friert ein |

### Granat und Turmalin im Endlos-Modus

Ab **Schürfstufe 10** kommen im Endlos-Modus zwei weitere Sorten dazu, mit drei Fusionen, sechs Meisterstücken und vier Großmeisterstücken. In der Kampagne gibt es sie nicht. Vorher ändert sich nichts, das Rezeptbuch zeigt die neuen Rezepte erst ab dieser Stufe.

| Fusionsturm | Zutaten | Wirkung |
|---|---|---|
| Funkenrose | Granat I, Turmalin I, Turmalin II | Explosive Geschosse auf 2 Ziele, kritisch |
| Feuerdorn | Granat II, Turmalin III, Granat III | Große Explosion, setzt in Brand |
| Drachenauge | Granat IV, Turmalin IV, Turmalin V, Granat V | Explosive Geschosse auf 3 Ziele, kritisch, setzt in Brand |

| Meisterstück | Zutaten | Wirkung |
|---|---|---|
| Giftrose | Funkenrose, Giftfunke | Giftige Explosionen auf 3 Ziele, bremst |
| Frostrose | Funkenrose, Eisfacette | Schießt auf 5 Ziele, kritisch, bremst stark und markiert |
| Blutmond | Feuerdorn, Mondklinge | Große Explosion, sehr kritisch, bricht Rüstung, setzt in Brand |
| Sonnenwende | Feuerdorn, Seelenfrost | Feuerwelle auf alle im Umkreis: frisst 3 % Lebenskraft, setzt in Brand, bremst |
| Drachenzorn | Drachenauge, Himmelszorn | Kettenblitz auf 9 Ziele, kritisch, betäubt, setzt in Brand |
| Sonnenkrone | Drachenauge, Sternenprisma | Strahl bis ×7, schwächt die Rüstung aller Gegner im Umkreis |

| Großmeisterstück | Zutaten | Wirkung |
|---|---|---|
| Blutrose | Giftrose, Blutmond | Giftige Explosionen auf 5 Ziele, sehr kritisch, bricht Rüstung, setzt in Brand |
| Eisgruft | Pestkrone, Frostrose | Giftige Geschosse auf 9 Ziele, kritisch, bremst stark, markiert, bricht Rüstung |
| Feuersturm | Sturmherz, Sonnenwende | Kettenblitz auf 13 Ziele, betäubt, wirft zurück, setzt in Brand, stark gegen Flieger |
| Drachensonne | Drachenzorn, Sonnenkrone | Gewaltige Explosionen auf 5 Ziele, kritisch, setzt in Brand, schwächt die Rüstung aller Gegner im Umkreis |

Damit steckt im Endlos-Modus jede Fusion in genau zwei Meisterstücken und jedes Meisterstück in genau einem Großmeisterstück. Es gibt also keine Sackgassen mehr.

**Brand** schadet 3 Sekunden lang und ignoriert Rüstung. Er stapelt sich nicht: Es zählt immer der stärkste, ein gleich starker Treffer frischt ihn auf.

## Splitter

Im Endlos-Modus lassen deine Fusionstürme ab Welle 51 Felsen mitschießen. So feuert das ganze Labyrinth und nicht nur die Ecke mit den stärksten Türmen.

- Ein Splitter schießt mit **20 % des Schadens und der Wirkung** seines Turms und mit etwas kleinerer Reichweite. Baust du den Turm aus, werden seine Splitter mit stärker. Tempo- und Schadensauren gibt er nicht weiter.
- Eine Fusion versorgt **1** Fels, ein Meisterstück **3**, ein Großmeisterstück **6**.
- Zwischen zwei Splittern müssen mindestens **4 Felder** Abstand liegen.
- Setzen und lösen kostet nichts und geht zwischen den Wellen, so oft du willst.
- Verbindest du zwei Türme, gehen ihre Splitter auf den neuen Turm über. Kann er nicht alle versorgen, werden die überzähligen wieder zu Fels.

**So geht es:** Turm antippen, **Splitter setzen** wählen, dann nacheinander Felsen antippen. Grüne Punkte zeigen, wo es geht: je größer der Punkt, desto mehr Weg liegt in Reichweite. Ein Tipp auf einen gesetzten Splitter löst ihn wieder, **Fertig** oben beendet das Setzen. Du kannst auch einen Fels antippen und dort den Turm auswählen. Die Bilanz des Turms zeigt, wie viel Schaden seine Splitter gemacht haben.

## Gold

Gold gibt es für jeden besiegten Gegner, in späteren Wellen mehr, und für jede überstandene Welle 8 Gold plus die Wellennummer. Ausgeben kannst du es für:

- **Schürfstufe:** bessere Edelsteine beim Setzen (Tabelle unten)
- **Veredeln** ab Welle 20: einen Edelstein eine Stufe anheben
- **Ausbaustufen 4 und 5** der Fusionstürme sowie alle Ausbaustufen der Meisterstücke
- **Versetzen:** Einen vorhandenen Edelstein oder Fusionsturm auf ein anderes freies Feld setzen, zwischen den Wellen. Das erste Versetzen kostet 200 Gold, danach verdoppelt sich der Preis jedes Mal: 400, 800, 1.600 und so weiter. Stein antippen, im Fenster **Versetzen** wählen, dann zweimal auf das Zielfeld tippen. **Abbrechen** oder ein Tipp auf den Edelstein selbst bricht ab.

| Schürfstufe | Kosten | I | II | III | IV | V | VI |
|---|---|---|---|---|---|---|---|
| 1 | Start | 100 % | | | | | |
| 2 | 20 Gold | 80 % | 20 % | | | | |
| 3 | 40 Gold | 60 % | 32 % | 8 % | | | |
| 4 | 70 Gold | 45 % | 38 % | 17 % | | | |
| 5 | 100 Gold | 34 % | 38 % | 23 % | 5 % | | |
| 6 | 140 Gold | 25 % | 37 % | 28 % | 10 % | | |
| 7 | 180 Gold | 18 % | 32 % | 35 % | 15 % | | |
| 8 | 230 Gold | 12 % | 28 % | 38 % | 22 % | | |
| 9 | 300 Gold | 8 % | 22 % | 38 % | 28 % | 4 % | |
| 10 | 400 Gold | 6 % | 16 % | 34 % | 36 % | 8 % | |
| 11 | 550 Gold | 4 % | 12 % | 28 % | 36 % | 16 % | 4 % |
| 12 | 750 Gold | 3 % | 8 % | 22 % | 35 % | 22 % | 10 % |
| 13 | 1.000 Gold | 3 % | 7 % | 18 % | 33 % | 26 % | 13 % |
| 14 | 1.400 Gold | 2 % | 6 % | 15 % | 31 % | 29 % | 17 % |
| 15 | 2.000 Gold | 2 % | 5 % | 12 % | 28 % | 31 % | 22 % |
| 16 | 10.000 Gold | 2 % | 4 % | 9 % | 26 % | 33 % | 26 % |
| 17 | 12.000 Gold | 2 % | 3 % | 7 % | 23 % | 35 % | 30 % |
| 18 | 15.000 Gold | 2 % | 3 % | 5 % | 20 % | 36 % | 34 % |

Höhere Schürfstufen bringen zwei weitere Vorteile. Die gezielte Zutat gilt je gesetztem Edelstein, der fertige Fusionsturm je Runde. Die Tabelle oben gilt für alle übrigen Steine:

| Schürfstufe | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gezielte Zutat | 6 % | 8 % | 10 % | 12 % | 14 % | 16 % | 18 % | 20 % | 22 % | 23 % | 24 % | 24 % | 24 % | 24 % |
| Fertiger Fusionsturm | | | | | 10 % | 14 % | 18 % | 27 % | 34 % | 41 % | 47 % | 60 % | 74 % | sicher |

- **Gezielte Zutat:** Es kommt sicher ein Edelstein der Stufe I bis III, Stufe I am häufigsten. So bleiben kleine Fusionen auch spät im Spiel möglich. Zutaten für Fusionen, die du noch nicht gebaut hast oder noch für ein Meisterstück brauchst, kommen dreimal so oft wie die übrigen. Zutaten, die noch nicht auf dem Feld stehen, kommen doppelt so oft.
- **Fertiger Fusionsturm:** Statt eines Edelsteins liegt gleich Giftfunke, Eisfacette, Schattengift oder Mondklinge da, im Endlos-Modus ab Schürfstufe 10 auch Funkenrose oder Feuerdorn, doppelt so oft eine, die dir noch fehlt. Mehr als einer je Runde kommt nicht. Behalten musst du ihn wie jeden anderen Stein.

## Gegner

| Gegner | Eigenschaft |
|---|---|
| Läufer | Gewöhnliche Krabbler |
| Flitzer | Schnell, aber zerbrechlich |
| Panzerkäfer | Langsam, mit 35 % Rüstung. Zirkon schlägt durch, Onyx bricht die Rüstung |
| Milben | Ein großer Schwarm schwacher Gegner, Ketten und Explosionen helfen |
| Motten | Fliegen über das Labyrinth hinweg, Türkis trifft sie doppelt |
| Zähe | Heilen sich ständig, bis sie das erste Mal vergiftet werden |
| Spalter | Ab Welle 41. Zerfällt beim Tod in drei schnelle Brutlinge |
| Koloss | Boss in jeder zehnten Welle. Kostet 5 Leben, wenn er durchkommt |
| Jungkoloss | Nur in gemischten Endlos-Wellen. Kleinerer Boss, kostet 3 Leben |
| Prüfkoloss | Nur im Schadenstest. Unverwundbar, läuft einmal durchs ganze Labyrinth |

Ab Welle 16 tragen alle Gegner nach und nach etwas mehr Rüstung. Ab Welle 41 sind die Wellen größer, in Welle 50 kommen zwei Kolosse.

### Abwechslung in den Wellen

Jedes neue Spiel würfelt seinen eigenen Wellenplan. Die ersten drei Wellen sind immer gleich, die Bosswellen kommen immer alle zehn Wellen. Dazwischen können die Gegnerart und die Anzahl wechseln, und viele Wellen haben eine Besonderheit:

| Besonderheit | Bedeutung |
|---|---|
| Horde | Deutlich mehr, aber schwächere Gegner |
| Elite | Weniger, dafür zähe und besser gepanzerte Gegner |
| Eilwelle | Alle laufen 30 % schneller |
| Dichte Welle | Die Gegner kommen dicht gedrängt |
| Mit Begleitung | Eine zweite Gegnerart läuft dazwischen mit |
| Koloss mit Gefolge | Der Boss bringt Läufer oder Flitzer mit |

Was als Nächstes kommt, steht immer vorab in der Statuszeile und im Menü unter **Welle**.

## Schadenstest

Nach Welle 50 der Kampagne steht das Finale bereit. Vorher kannst du noch umbauen, versetzen, veredeln und ausbauen. **Schadenstest starten** schickt den Prüfkoloss los. Er hat unbegrenzte Lebenskraft und keine Rüstung. Verlangsamung, Markierungen und Rüstungsbruch zählen, Betäuben, Zurückwerfen und Prozentschaden nicht. Erreicht er das Tor, steht dein Gesamtschaden fest. Er kommt in die Bestenliste, der neue Eintrag ist grün markiert.

## Bedienung

Das Spielfeld nimmt den ganzen Bildschirm ein, drumherum gibt es keine Leisten.

- **Oben links** stehen Welle und Leben, **oben rechts** Gold und Schürfstufe. **Unten** steht, was gerade zu tun ist, etwa „Edelstein 3 von 5“ oder „Welle 12 läuft · 7 von 14 übrig“.
- **Der Knopf auf der Quelle** öffnet das Menü. Ist die nächste Welle bereit, heißt er **Start** und pulsiert, sonst **Menü**. Ist die Quelle beim Zoomen aus dem Bild, bleibt er oben in der Mitte sichtbar.
- **Das Menü** zeigt Welle, Leben, Gold und Schürfstufe groß an, darunter **Welle starten**, das Tempo (1×, 2×, 4×, 8×, 16×, 32×, 64× oder 128×; ist das Handy dafür zu langsam, läuft es so schnell es kann), **Pause** und **Zoom 1×**. Fünf Reiter führen weiter:
  - **Edelstein:** Werte, Wirkung, Rezept und Bilanz des ausgewählten Steins
  - **Rezepte:** das Rezeptbuch, ein grüner Punkt zeigt eine bereite Fusion
  - **Schürfen:** Wahrscheinlichkeiten und Ausbau der Schürfstufe
  - **Welle:** die nächste Welle oder das Finale
  - **Spiel:** Spielregeln, Bestenliste, Installieren, Vollbild, Vibration, Neues Spiel
- **Die fünf neuen Steine** einer Runde wählst du in der Auswahlkarte, siehe oben.
- **Ein Edelstein, Turm oder Fels auf dem Feld**, den du antippst, zeigt seine Aktionen in einem kleinen Fenster direkt daneben: Verschmelzen, Fusion, Ausbauen, Veredeln, Versetzen, Splitter setzen, Fels entfernen und **Details**. Ein Tipp aufs freie Feld schließt es.

**Zoomen:** Mit zwei Fingern auseinanderziehen vergrößert das Spielfeld bis zum Vierfachen, zusammenziehen verkleinert es. Im vergrößerten Feld verschiebst du die Ansicht mit einem Finger. **Zoom 1×** im Menü setzt die Ansicht zurück. Am Computer geht es mit dem Mausrad.

Mit Tastatur:

| Taste | Aktion |
|---|---|
| Leertaste | Welle starten, während einer Welle Pause |
| B | Ausgewählten Edelstein behalten |
| V | Ausgewählten Edelstein verschmelzen |
| 1, 2, 4, 8 | Spieltempo 1×, 2×, 4×, 8× |
| 6, 3 | Spieltempo 16×, 32× |
| P | Pause |
| Esc | Auswahl aufheben |

## Spielstand

Das Spiel speichert vor jeder Welle auf dem Gerät. Schließt du die App während einer Welle, beginnt diese Welle beim nächsten Start von vorn. Wechselst du kurz in eine andere App, pausiert das Spiel, und während einer Welle bleibt der Bildschirm an. In der Claude-Vorschau (Artifact) speichert das Spiel Spielstand und Bestenliste zusätzlich privat in deinem Claude-Konto.

## Tipps

- In der **Mitte des Feldes** kreuzen sich die Wege von 1 nach 2 und von 3 nach 4. Die Gegner kommen dort zweimal vorbei, Edelsteine in der Mitte arbeiten doppelt.
- Baue das Labyrinth so, dass der Weg in Schleifen an deinen stärksten Türmen vorbeiführt. Für den Schadenstest zählt jede zusätzliche Schleife.
- Die Motten fliegen genau die geraden Linien zwischen den Wegpunkten. Lass dort ein paar Edelsteine in Reichweite stehen.
- Peridot ist das Mittel gegen Kolosse und Zähe, Zirkon und Onyx gegen Panzerkäfer, Citrin gegen Milbenschwärme, Türkis gegen Motten.
- Baue zuerst verschiedene Fusionen. Jeder Edelstein passt nur in ein Rezept, und Meisterstücke brauchen zwei bestimmte Fusionstürme.
- Im Endlos-Modus zählt ab Welle 51 jede Ecke: Verteile die **Splitter** auf Stellen, an denen der Weg oft vorbeiführt.
- Früh in die Schürfstufe zu investieren lohnt sich. Später ist Gold gut angelegt in Veredeln, Ausbaustufen und einzelnen, gezielten Versetzungen.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel |
| `manifest.webmanifest` | App-Beschreibung für die Installation (Name, Symbol, Vollbild, Hochformat) |
| `sw.js` | Service Worker, hält das Spiel offline spielbar |
| `icons/` | App-Symbole |
| `fonts/` | Schriften Alegreya SC und Alegreya Sans, SIL Open Font License (Lizenztexte im Ordner) |
