# Nahtwarner

Ein einzelnes HTML-Programm für die Folienmaschine. Es rechnet die durchgelaufenen Meter mit und
färbt den ganzen Bildschirm grün, wenn eine Klebstelle (Naht/Joint) der Rolle kommt.

## Starten

`index.html` auf den PC kopieren und per Doppelklick im Browser öffnen. Es braucht kein Internet
und keine Installation. Das Browserfenster muss angeklickt sein, damit die Tasten ankommen.

## Bedienung

1. Klebstellen vom Etikett eintragen (z. B. `3710; 4420; 7120; 7920`). Nach jeder Zahl erscheint ein neues Feld.
2. Maschine starten. Sobald die Folie läuft: **Enter**.
3. Wenn der Zähler 100 m zeigt: **Enter**. Bei 200 m nochmals **Enter**, dann ist die Geschwindigkeit genauer.
4. Maschine steht: **Leertaste**. Läuft sie wieder: **Enter**.
5. Rollenwechsel: Zähler an der Maschine zurückstellen und im Programm **Reset für neue Rolle** drücken.

Abgleichen geht jederzeit: Enter drücken, wenn der Zähler die im Programm angezeigte Zahl erreicht.

## Wie es rechnet

Das Programm hat keine Verbindung zum Hengstler-Zähler. Es rechnet
`Meter = letzter Abgleich + Geschwindigkeit × Zeit`. Jeder Enter-Druck gleicht mit dem echten Zähler ab.
Ändert sich die Maschinengeschwindigkeit, braucht es einen neuen Abgleich.

Der Hinweis beginnt in der Grundeinstellung 50 m vor der Klebstelle und leuchtet 100 m lang.
Beides lässt sich unter «Einstellungen» ändern, ebenso die Rollenlänge (15000 m) und ob die
Meterangaben auf dem Etikett ab Folienanfang oder ab Kern zählen.
