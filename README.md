# LoFi Generator

Ein Lofi-Beat, der nie endet. Die Seite erzeugt die Musik live im Browser und tauscht dabei laufend Bausteine: Breakbeat, tiefer Bass, Rhodes-Akkorde, Solisten und gescratchte Vocal-Schnipsel. Dazu läuft eine gezeichnete Szene, die auf die Musik reagiert.

**Direkt anhören:** https://kenaj85.github.io/lofi-generator/

![Vorschau](thumb.jpg)

## Bedienung

- **Start** spielt los, **Weiter** springt zum nächsten Abschnitt, **Ende** schließt mit einem Schlussakkord ab, **Neues Stück** würfelt alles neu.
- **Stimmung** regelt, wie oft die Maschine wechselt: ruhig, normal oder lebhaft.
- **Scratch** wählt die Wörter, die der Plattenteller zerlegt. Jedes Set lässt sich einzeln schalten, mehrere wechseln sich ab:
  - **HipHop:** die klassischen DJ-Rufe, etwa „Yo“, „Fresh“, „Check“, „One, two“.
  - **Solar:** „S, M, A“, „Solar Technology“, „Energy that changes“, dazu PV, Sun, Renewable, Watt und Volt.
  - **Weihnacht:** „Ho, ho, ho“, „Merry Christmas“, „Jingle Bells“, „Ding, Dong“.
- **Weihnachtsmusik** legt Schlittenschellen, Röhrenglocken und Glockenspiel darüber, wechselt zu Akkordfolgen um die Subdominante und spielt Motive aus den Anfängen alter, gemeinfreier Weihnachtslieder. Im Bild schneit es. Der Schalter bringt das Weihnachts-Set der Scratch-Wörter mit.
- **Vielfalt** sorgt dafür, dass nicht alles gleich klingt, bleibt aber LoFi: Neben Boom-Bap kommen Jazzhop, Bossa, Soul, Shuffle und eine schläfrige Fassung vor, alle zwischen 62 und 94 BPM. Dazu dorische und lydische Färbungen, weitere Akkordfolgen, andere Lagen und Instrumente wie Filzklavier, Nylon-Gitarre, Klarinette, gedämpfte Trompete, Marimba, Orgel und Kontrabass.
- Der Browser merkt sich die Schalter. Ein Wort am Ende der Adresse schaltet für den Besuch ein: `#play` startet sofort, dazu `-solar`, `-xmas` oder `-vielfalt`, zum Beispiel https://kenaj85.github.io/lofi-generator/#play-xmas
- Unter dem Bild wählst du die Szene: Fahrt oder Zimmer, Stadt oder Land.
- Der **Baukasten** unten zeigt, welche Bausteine gerade spielen.

## Auf dem iPhone als App ablegen

Die Seite in Safari öffnen, auf Teilen tippen und „Zum Home-Bildschirm" wählen. Sie startet dann wie eine eigene App.

## Technik

Alles steckt in einer einzigen Datei, `index.html`: keine Samples, keine Bibliotheken, kein Server.

- **Klang:** Web Audio. Drums, Bass, Keys und Solostimmen werden synthetisiert, die Gitarre als schwingende Saite berechnet. Die Scratch-Wörter baut ein Sprachsynthesizer aus Lautfolgen, ein simulierter Plattenteller zerlegt sie. Am Ausgang sitzen Bandsättigung, ein Kompressor und ein Limiter, die Tonspur leiert leicht wie ein altes Band.
- **Harmonie:** Die Akkorde werden stimmführend gesetzt: Terz und Septime unten, Farbtöne oben, jede Stimme auf dem kürzesten Weg zum nächsten Akkord. Der letzte Takt eines Abschnitts führt mit einer Dominante oder ihrer Tritonusvertretung in den nächsten, auch über Tonartwechsel hinweg.
- **Melodie:** Jede Melodie wird für ihren Abschnitt geschrieben: Idee, Antwort, Kontrast, Rückkehr. Auf den schweren Zeiten liegen Akkordtöne, jede Phrase endet mit einem langen Ton und einer Atempause. Solisten improvisieren in Phrasen über die laufende Harmonie.
- **Rhythmus:** 153 Bausteine in 18 Gruppen. Nach jedem Abschnitt wechseln ein paar davon, Muster werden abgewandelt, die Basslinie richtet sich nach der Kick.
- **Bild:** Canvas. Jede Bewegung folgt einem Ereignis aus der Musik, etwa Kick, Snare, Akkord, Melodieton oder Scratch.

## Entstehung

Gebaut im Gespräch mit Claude von Anthropic.
