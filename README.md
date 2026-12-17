# LoFi Generator

Ein Lofi-Beat, der nie endet. Die Seite erzeugt die Musik live im Browser und tauscht dabei laufend Bausteine: Breakbeat, tiefer Bass, Rhodes-Akkorde, Solisten und gescratchte Vocal-Schnipsel. Dazu läuft eine gezeichnete Szene, die auf die Musik reagiert.

**Direkt anhören:** https://kenaj85.github.io/lofi-generator/

![Vorschau](thumb.jpg)

## Bedienung

- **Start** spielt los, **Weiter** springt zum nächsten Abschnitt, **Ende** schließt mit einem Schlussakkord ab, **Neues Stück** würfelt alles neu.
- **Stimmung** regelt, wie oft die Maschine wechselt: ruhig, normal oder lebhaft.
- Unter dem Bild wählst du die Szene: Fahrt oder Zimmer, Stadt oder Land.
- Der **Baukasten** unten zeigt, welche Bausteine gerade spielen.
- **Beta**, der Haken oben im Baukasten, tauscht die gescratchten Wörter gegen ein zweites Set mit Solar-Vokabular: „S, M, A“, „Solar Technology“, „Energy that changes“, dazu PV, Sun, Renewable, Watt und Volt. Mit `#play-beta` am Ende der Adresse startet die Seite gleich so: https://kenaj85.github.io/lofi-generator/#play-beta

## Auf dem iPhone als App ablegen

Die Seite in Safari öffnen, auf Teilen tippen und „Zum Home-Bildschirm" wählen. Sie startet dann wie eine eigene App.

## Technik

Alles steckt in einer einzigen Datei, `index.html`: keine Samples, keine Bibliotheken, kein Server.

- **Klang:** Web Audio. Drums, Bass, Keys und Solostimmen werden synthetisiert, die Gitarre als schwingende Saite berechnet, die Vocal-Schnipsel per Formantsynthese erzeugt und von einem simulierten Plattenteller gescratcht. Die Wörter des zweiten Sets baut ein kleiner Sprachsynthesizer aus Lautfolgen.
- **Komposition:** 153 Bausteine in 18 Gruppen. Nach jedem Abschnitt wechseln ein paar davon, Muster werden abgewandelt, dazu kommen neue Akkordfolgen, Tonarten und Tempi. Solisten improvisieren in Phrasen über die laufende Harmonie.
- **Bild:** Canvas. Jede Bewegung folgt einem Ereignis aus der Musik, etwa Kick, Snare, Akkord, Melodieton oder Scratch.

## Entstehung

Gebaut im Gespräch mit Claude von Anthropic.
