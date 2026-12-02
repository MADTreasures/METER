# METER

Ein einzelnes HTML-Programm für die Folienmaschine. Es rechnet die durchgelaufenen Meter mit und
färbt das ganze Fenster grün, wenn bei einer der Rollen eine Klebstelle (Naht/Joint) kommt.

## Starten

`METER.html` auf den PC kopieren und per Doppelklick im Browser öffnen. Es braucht kein Internet
und keine Installation. Das Fenster muss angeklickt sein, damit die Tasten ankommen.

## Bedienung

Im Feld neben **Enter** steht immer schon die nächste Marke. Enter heisst: «Der Zähler zeigt jetzt diese Zahl.»

1. Für jede Rolle die Klebstellen vom Etikett eintragen (z. B. `3710; 4420; 7120; 7920`).
   Nach jeder Zahl erscheint ein neues Feld. Tab springt zum nächsten Feld und zur nächsten Rolle,
   Enter im leeren Feld beendet die Eingabe. Mit «+ Rolle» und «×» lässt sich die Anzahl Rollen anpassen.
2. Maschine starten. Im Feld steht **200**. Sobald der Zähler 200 m zeigt: **Enter**. Danach steht **300** da.
3. Zähler zeigt 300 m: **Enter**. Jetzt ist die Geschwindigkeit gemessen, im Feld steht **400**.
   Zähler zeigt 400 m: **Enter**. Stimmen beide Messungen überein, steht «kalibriert» da.
4. Marke verpasst? Eine andere Zahl ins Feld tippen (z. B. 500) und **Enter** drücken, wenn der Zähler
   sie zeigt. Danach steht die nächste Marke da (600). Mit − und + geht es auch ohne Tippen.
5. Maschine steht: **Leertaste**. Im Feld steht die nächste Marke. Nach dem Anlaufen, sobald die Maschine
   auf Geschwindigkeit ist und der Zähler diese Marke zeigt: **Enter**. Damit stimmt der Zählerstand wieder
   genau; die Geschwindigkeit bleibt unverändert, das Hochfahren verfälscht sie nicht.
   Wer beim Anlaufen zusätzlich die **Leertaste** drückt, lässt das Programm schon bis zur Marke mitzählen.
6. Folienwechsel: Zähler an der Maschine zurückstellen und im Programm **Reset bei Folienwechsel** drücken.
   Der Reset fragt nicht nach. Wurde er versehentlich gedrückt, holt **Rückgängig** alles zurück.

Die Zahl im Feld läuft nie mit dem gerechneten Stand mit. Sie ändert sich nur durch Enter, durch Eintippen
oder mit − und +. Nach dem Kalibrieren steht die nächste Marke noch als Angebot da und verschwindet, sobald
der Zähler sicher an ihr vorbei ist. Später nachgleichen: **Enter** zeigt die nächste Marke, nochmals
**Enter**, wenn der Zähler sie zeigt.

Ein Enter, der viel zu früh kommt (schneller als die eingestellte Höchstgeschwindigkeit, Grundeinstellung
600 m/min), wird nicht übernommen. «Geschwindigkeit neu messen» verwirft eine falsche Messung.
Die erste Marke (200 m) lässt sich unter «Einstellungen» ändern.

## Werte kopieren und frühere Werte

Rollen aus demselben Los haben oft dieselben Klebstellen. Statt alles nochmals zu tippen:

- **Ziehen:** Den Namen einer Rolle (mit dem Kopier-Zeichen) anfassen und auf eine andere Rolle ziehen.
  Die Werte landen dort. Das geht mit der Maus und mit dem Finger.
- **Antippen:** Den Namen einer Rolle antippen, dann die Zielrolle antippen. In der Leiste, die dabei
  erscheint, kopiert «In alle anderen Rollen» die Werte in einem Schritt überallhin.
- **Frühere Werte:** Der Knopf «Frühere Werte» oder die **Rücktaste** zeigt alle bisher eingegebenen
  Zahlenreihen. Sie lassen sich genauso auf eine Rolle ziehen oder antippen. Nach einem Reset holt
  «Stand vor dem letzten Reset zurückholen» alle Rollen auf einmal wieder.

Die Zahlenreihen werden beim ersten Enter und beim Reset gemerkt (die letzten zwölf verschiedenen).
Kopieren ersetzt die Werte der Zielrolle; **Rückgängig** nimmt es zurück.

## Maschinengeschwindigkeit (Bg/h)

Unter dem Zählwerk lässt sich die Druckgeschwindigkeit der Maschine eintragen, z. B. `5800` Bg/h.
Das Programm merkt sich dazu, wie schnell die Folie dabei abläuft (Meter je Bogen), und zwar für
jede eingetragene Geschwindigkeit einzeln.

- Beim ersten Lauf mit einer Geschwindigkeit wird wie gewohnt kalibriert und der Wert gemerkt.
- Bei späteren Läufen mit derselben Geschwindigkeit zählt das Programm ab dem ersten Enter (200 m) sofort mit.
- Wird die Maschine umgestellt (z. B. auf 6200 Bg/h), den neuen Wert eintragen. Ist er schon gemerkt,
  gilt er sofort. Sonst wird umgerechnet und der nächste Enter prüft das.
- Jeder Abgleich über eine längere Strecke macht den gemerkten Wert genauer.

Die gemerkten Werte stehen unter «Einstellungen» und lassen sich dort einzeln löschen.
Mit eingetragenen Bg/h zeigt der Hinweis auch, wie viele Bogen es bis zur Klebstelle noch sind.

## Kleines Fenster

Die Anzeige passt sich der Fenstergrösse an. Wird das Fenster klein gezogen (z. B. oben rechts in die
Ecke), bleibt das Wichtigste sichtbar: die Meter, die nächsten Klebstellen mit Rolle und Abstand,
der Knopf **Reset bei Folienwechsel** und die Enter-Zeile. Der Hinweis füllt das ganze Fenster grün
und nennt die betroffenen Rollen.

In Chrome und Edge auf einem PC öffnet der Knopf **Mini-Fenster** ein kleines Fenster, das über
anderen Programmen sichtbar bleibt. Auf Tablet oder Handy gibt es das nicht; dort das Browserfenster
verkleinern (z. B. Pop-up-Ansicht oder geteilter Bildschirm), die Anzeige passt sich an.

## Wie es rechnet

Das Programm hat keine Verbindung zum Hengstler-Zähler. Es rechnet
`Meter = letzter Abgleich + Geschwindigkeit × Zeit`. Jeder Enter-Druck gleicht mit dem echten Zähler ab.
Ändert sich die Maschinengeschwindigkeit, braucht es einen neuen Abgleich. Alle Rollen laufen
gleichzeitig und teilen sich diesen einen Meterstand.

Der Hinweis beginnt in der Grundeinstellung 50 m vor der Klebstelle und leuchtet 100 m lang.
Beides lässt sich unter «Einstellungen» ändern, ebenso die Rollenlänge (15000 m) und ob die
Meterangaben auf dem Etikett ab Folienanfang oder ab Kern zählen.
