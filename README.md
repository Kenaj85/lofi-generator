# LoFi Generator

Ein Lofi-Beat, der nie endet. Die Seite erzeugt die Musik live im Browser und tauscht dabei laufend Bausteine: Breakbeat, tiefer Bass, Rhodes-Akkorde, Solisten und gescratchte Vocal-Schnipsel. Dazu läuft eine gezeichnete Szene, die auf die Musik reagiert.

**Direkt anhören:** https://kenaj85.github.io/lofi-generator/

![Vorschau](thumb.jpg)

## Bedienung

- **Start** spielt los, **Weiter** springt zum nächsten Abschnitt, **Ende** schließt mit einem Schlussakkord ab, **Neues Stück** würfelt alles neu.
- **Stimmung** regelt, wie oft die Maschine wechselt: ruhig, normal oder lebhaft.
- Unter dem Bild wählst du die Szene: Fahrt oder Zimmer, Stadt oder Land.
- Der **Baukasten** unten zeigt, welche Bausteine gerade spielen.
- Unter der Stimmung sitzen drei Schalter. Der Browser merkt sich, was angehakt ist.
  - **Beta** tauscht die gescratchten Wörter gegen ein zweites Set mit Solar-Vokabular: „S, M, A“, „Solar Technology“, „Energy that changes“, dazu PV, Sun, Renewable, Watt und Volt.
  - **Weihnachten** legt Schlittenschellen, Röhrenglocken und Glockenspiel darüber, wechselt zu Akkordfolgen um die Subdominante und spielt Motive aus den Anfängen alter, gemeinfreier Weihnachtslieder. Gescratcht wird „Ho, ho, ho“ und „Merry Christmas“, im Bild schneit es.
  - **Experimentell** öffnet den Stil: Bossa, Dub, House, Trap, Jungle, Jazz-Swing und eine schwebende Fassung ohne Schlagzeug, jeweils mit eigenem Tempo. Dazu kommen modale Skalen und Akkordfolgen, kühnere Tonartwechsel, andere Lagen, weitere Instrumente (Harfe, Klarinette, Marimba, Steeldrum, Theremin, Orgel, Trompete, Streicher, Filzklavier, Kontrabass) und eine lockerere Spielweise.
- Ein Wort am Ende der Adresse schaltet für den Besuch ein: `#play` startet sofort, `#play-beta`, `#play-xmas` und `#play-exp` starten mit dem jeweiligen Schalter, zum Beispiel https://kenaj85.github.io/lofi-generator/#play-xmas

## Auf dem iPhone als App ablegen

Die Seite in Safari öffnen, auf Teilen tippen und „Zum Home-Bildschirm" wählen. Sie startet dann wie eine eigene App.

## Technik

Alles steckt in einer einzigen Datei, `index.html`: keine Samples, keine Bibliotheken, kein Server.

- **Klang:** Web Audio. Drums, Bass, Keys und Solostimmen werden synthetisiert, die Gitarre als schwingende Saite berechnet, die Vocal-Schnipsel per Formantsynthese erzeugt und von einem simulierten Plattenteller gescratcht. Die Wörter des zweiten Sets baut ein kleiner Sprachsynthesizer aus Lautfolgen.
- **Komposition:** 153 Bausteine in 18 Gruppen. Nach jedem Abschnitt wechseln ein paar davon, Muster werden abgewandelt, dazu kommen neue Akkordfolgen, Tonarten und Tempi. Solisten improvisieren in Phrasen über die laufende Harmonie.
- **Bild:** Canvas. Jede Bewegung folgt einem Ereignis aus der Musik, etwa Kick, Snare, Akkord, Melodieton oder Scratch.

## Entstehung

Gebaut im Gespräch mit Claude von Anthropic.
