# METER

Ein einzelnes HTML-Programm für die Folienmaschine. Es rechnet die durchgelaufenen Meter mit und
färbt das ganze Fenster grün, wenn bei einer der Rollen eine Klebstelle (Naht/Joint) kommt.

## Starten

`METER.html` auf den PC kopieren und per Doppelklick im Browser öffnen. Es braucht kein Internet
und keine Installation. Das Fenster muss angeklickt sein, damit die Tasten ankommen.

## Bedienung

1. Für jede Rolle die Klebstellen vom Etikett eintragen (z. B. `3710; 4420; 7120; 7920`).
   Nach jeder Zahl erscheint ein neues Feld, Enter im leeren Feld springt zur nächsten Rolle.
   Mit «+ Rolle» und «×» lässt sich die Anzahl Rollen anpassen.
2. Maschine starten. Sobald die Folie läuft: **Enter**.
3. Kalibrieren: Wenn der Zähler 100 m zeigt: **Enter**. Wenn er 200 m zeigt: **Enter**.
   Stimmen beide Messungen überein, steht «kalibriert» da; sonst folgt 300 m.
   Die Zahl im Feld bleibt stehen, bis Enter gedrückt wird. Der mitgerechnete Stand verschiebt sie nie.
4. Maschine steht: **Leertaste**. Läuft sie wieder: **Enter**.
5. Rollenwechsel: Zähler an der Maschine zurückstellen und im Programm **Reset für neue Rollen** drücken.
   Danach wird neu kalibriert.

Nachgleichen unterwegs: **Enter** merkt die nächste volle Hundert vor (mit − und + oder durch Eintippen
änderbar). Nochmals **Enter**, wenn der Zähler diese Zahl zeigt.

Ein Enter, der viel zu früh kommt (schneller als die eingestellte Höchstgeschwindigkeit, Grundeinstellung
600 m/min), wird nicht übernommen. «Geschwindigkeit neu messen» verwirft eine falsche Messung.

## Kleines Fenster

Die Anzeige passt sich der Fenstergrösse an. Wird das Fenster klein gezogen (z. B. oben rechts in die
Ecke), bleiben Zählwerk, nächste Klebstelle mit Rolle und die Enter-Zeile sichtbar. Der Hinweis füllt
das ganze Fenster grün und nennt die Rolle.

In Chrome und Edge gibt es zusätzlich den Knopf **Mini-Fenster**: ein kleines Fenster, das über
anderen Programmen sichtbar bleibt.

## Wie es rechnet

Das Programm hat keine Verbindung zum Hengstler-Zähler. Es rechnet
`Meter = letzter Abgleich + Geschwindigkeit × Zeit`. Jeder Enter-Druck gleicht mit dem echten Zähler ab.
Ändert sich die Maschinengeschwindigkeit, braucht es einen neuen Abgleich. Alle Rollen laufen
gleichzeitig und teilen sich diesen einen Meterstand.

Der Hinweis beginnt in der Grundeinstellung 50 m vor der Klebstelle und leuchtet 100 m lang.
Beides lässt sich unter «Einstellungen» ändern, ebenso die Rollenlänge (15000 m) und ob die
Meterangaben auf dem Etikett ab Folienanfang oder ab Kern zählen.
