# DartCam für iPhone und iPad

DartCam ist eine Web-App. Sie läuft im Safari-Browser, lässt sich aber wie eine echte App
auf den Home-Bildschirm legen. Kamera, Pfeilerkennung und Spielstand laufen komplett auf
dem Gerät. Bilder werden nirgendwohin geschickt.

## Was die App kann

- **Alles auf einem Gerät**: Das iPhone (oder iPad) steht neben der Scheibe, filmt und
  zeigt den Spielstand. Funktioniert auch offline.
- **Anzeige + Kamera(s)**: Ein Gerät zeigt den Spielstand, eines oder zwei weitere Geräte
  sind Kameras. Beispiele:
  - iPad als Anzeige, iPhone als Kamera
  - iPad als Anzeige mit eigener Kamera, dazu das iPhone als zweite Kamera.
    Zwei Kameras sind deutlich genauer.
- Spiele: **X01** (301/501/701, Double-In/-Out, Checkout-Vorschläge), **Cricket**,
  **Around the Clock** und **Elimination**. Mehrere Spieler, Rückgängig, Korrektur per
  Antippen, Sprachansage.

## 1. Einmalig: die App ins Internet stellen (kostenlos, ca. 10 Minuten)

Safari gibt die Kamera nur für Seiten mit **https://** frei. Am einfachsten geht das
kostenlos mit **GitHub Pages**:

1. Auf <https://github.com> ein kostenloses Konto anlegen.
2. Oben rechts **+ → New repository**. Name z. B. `dartcam`, **Public** wählen,
   dann **Create repository**.
3. Auf der neuen Seite **„uploading an existing file“** anklicken. Den **Inhalt** dieses
   Ordners hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`, die beiden
   `icon-…png` und den Ordner `js`. Dann **Commit changes**.
4. **Settings → Pages** öffnen. Unter „Build and deployment“ als Source
   **Deploy from a branch** wählen, Branch **main** und **/(root)**, dann **Save**.
5. Nach 1–2 Minuten steht oben die Adresse, z. B. `https://deinname.github.io/dartcam/`.

Die Adresse ist öffentlich erreichbar, aber es sind nur die App-Dateien. Spielstände und
Kamerabilder bleiben auf deinen Geräten.

> Alternative mit dem Windows-PC: Diese App steckt auch im DartCam-PC-Paket. Wenn der
> PC-Server läuft und das Zertifikat schon auf dem iPhone installiert ist, geht auch
> `https://<PC-IP>:8443/static/app/index.html`. Die App läuft dann trotzdem komplett auf
> dem iPhone, der PC liefert nur die Dateien aus.

## 2. Auf iPhone und iPad installieren

1. Die Adresse in **Safari** öffnen.
2. **Teilen → Zum Home-Bildschirm**. Ab jetzt startet DartCam wie eine App, auch ohne
   Internet, sofern es nur auf einem Gerät läuft.
3. Beim ersten Start den Kamerazugriff erlauben.

## 3. Aufstellen

- Gerät **seitlich neben oder unter der Scheibe** fest montieren, nie in der Wurfbahn.
  Etwa 30–50 cm vor der Scheibe, schräg auf die Scheibe gerichtet. Die ganze Scheibe
  muss im Bild sein.
- Mit zwei Kameras: in etwa 60–120° zueinander, z. B. eine links, eine unten.
- Gleichmäßiges Licht ohne wandernde Schatten. Ein LED-Ring um die Scheibe hilft sehr.
- Geräte ans Ladekabel hängen. Die App hält den Bildschirm wach. Auf Kamera-Geräten
  kann man mit „Abdunkeln“ den Bildschirm schwarz schalten.
- Nach dem Kalibrieren das Gerät nicht mehr bewegen oder drehen.

## 4. Mehrere Kameras koppeln

Mit zwei oder drei Kameras aus verschiedenen Richtungen wird die Erkennung deutlich
genauer: Jede Kamera sieht die Pfeilachse, und die Spitze liegt im Schnittpunkt. Sieht eine
Kamera Unsinn (z. B. weil ein anderer Pfeil die Spitze verdeckt), wird sie ab drei Kameras
automatisch überstimmt.

1. Auf dem Gerät mit der Anzeige: **Einstellungen → Weitere Kameras koppeln** (oder beim
   Start „Anzeige“ wählen). Es erscheint ein 6-stelliger Code mit QR-Code.
2. Auf dem zweiten iPhone den QR-Code mit der normalen Kamera-App scannen. DartCam öffnet
   sich schon mit dem Code. Einen Namen vergeben (z. B. „Links“) und **Verbinden** tippen.
   Alternativ DartCam öffnen, „Kamera für eine Anzeige“ wählen und den Code eintippen.
3. Jede Kamera auf ihrem eigenen Gerät **kalibrieren**.
4. Oben auf der Anzeige zeigt je ein Punkt, welche Kameras bereit sind.

Für das Koppeln brauchen die Geräte **Internet** (WLAN genügt). Dafür nutzt die App den
kostenlosen Vermittlungsdienst von PeerJS. Danach laufen die Daten direkt zwischen den
Geräten (WebRTC, verschlüsselt). Übertragen werden nur die erkannten Pfeilpositionen,
keine Bilder. Der Code bleibt gespeichert, die Geräte verbinden sich beim nächsten
Start wieder.

Aufstellung: Kameras etwa 60–120° zueinander, z. B. eine links und eine rechts neben der
Scheibe, eine dritte darunter.

## Lernen aus Korrekturen

Tippst du einen falsch erkannten Pfeil an und wählst das richtige Feld, merkt sich die App
für jede beteiligte Kamera, in welche Richtung und wie weit sie danebenlag. Liegt eine
Kamera ab drei Korrekturen immer ähnlich daneben (typisch bei leicht verschobener
Kalibrierung), wird das automatisch ausgeglichen. Kameras, die oft falsch liegen, zählen
beim Zusammenführen weniger. Unter **Einstellungen → Gelernt aus Korrekturen** siehst du
den Stand und kannst ihn zurücksetzen – das solltest du nach einem neuen Kalibrieren tun.

## 5. Kalibrieren (auf jedem Kamera-Gerät)

1. **Kalibrieren** tippen. Beim ersten Mal sucht die App die Scheibe automatisch
   (sonst **Automatisch** tippen). Dafür muss die ganze Scheibe im Bild sein.
   Danach **einmal im Bild auf die 20 tippen** – dann stimmt die Ausrichtung auch bei
   schräg oder gedreht montierten Geräten. („20 antippen“ geht auch später.)
2. Prüfen, ob die grünen Zahlen zu den Feldern passen. Sitzt das Netz um ein oder
   mehrere Felder verdreht, mit **⟲ Drehen / Drehen ⟳** korrigieren.
3. Klappt die Erkennung nicht: **Von Hand** tippen und die vier farbigen Punkte auf die
   **äußere Kante des Doppelrings** ziehen, genau auf den Draht zwischen **20|1**,
   **6|10**, **3|19** und **11|14**. Mit den Pfeiltasten verschiebst du um je 1 Pixel.
   Dann **Speichern**.
4. Test: Mit **Kamerabild** siehst du den zuletzt erkannten Pfeil als gelbe Linie.

## 6. Spielen

- **Neu** (oben rechts) startet ein Spiel: Spielart wählen, Regeln einstellen, Spieler
  hinzufügen oder entfernen.
  - **X01**: von 301/501/701 auf genau 0.
  - **Cricket**: 15 bis 20 und Bull mit je drei Treffern schließen (Double = 2, Triple = 3).
    Weitere Treffer geben Punkte, solange ein Gegner die Zahl noch offen hat.
  - **Around the Clock**: 1 bis 20 der Reihe nach, zum Schluss Bull. Auf Wunsch springen
    Double und Triple zwei bzw. drei Zahlen weiter.
  - **Elimination**: alle starten bei 0 und zählen hoch bis genau 301 (oder 501). Wer mit
    seiner Aufnahme den Stand eines Gegners trifft, schickt ihn zurück auf 0.
- Würfe werden automatisch eingetragen und angesagt.
- Nach drei Pfeilen die Pfeile ziehen. Die App erkennt die Hand und wechselt zum nächsten
  Spieler. Alternativ **Weiter** tippen.
- **Falsch erkannt?** Auf den Pfeil-Kasten tippen und das richtige Feld wählen.
  **Eintragen** trägt einen fehlenden Pfeil nach, z. B. einen außerhalb der Scheibe.
- Auf dem iPad kann man auch direkt auf die gezeichnete Scheibe tippen.
- **Einstellungen** (Zahnrad): Ansage, Empfindlichkeit, Auflösung, „Leere Scheibe neu aufnehmen“.

## Sprachsteuerung

Oben auf das **Mikrofon** tippen, dann einfach sprechen. Die App nutzt die Spracherkennung
von Safari (iOS 14.5 oder neuer, „Siri & Diktierfunktion“ muss an sein, Mikrofon erlauben).

- Pfeil eintragen: „Triple zwanzig“, „Double sechzehn“, „Single fünf“, „Bull“,
  „fünfundzwanzig“, „daneben“
- Ablauf: „Weiter“, „Rückgängig“, „Pfeil löschen“, „zweiten Pfeil löschen“, „Nächstes Leg“,
  „Neues Spiel“ (gleiche Spielart und Spieler)
- Korrigieren: „Korrektur Triple neunzehn“ (letzter Pfeil), „Korrektur erster Pfeil Double acht“
- Sonstiges: „Rest“ (Rest und Checkout bzw. Ziel), „Ansage aus“ / „Ansage an“,
  „Sprachsteuerung aus“

Während der eigenen Ansage hört die App nicht zu. Eine Zahl allein („zwanzig“) zählt nur,
wenn sonst fast nichts gesagt wurde, damit Gespräche nichts eintragen. Sprach-Korrekturen
eines Kamera-Pfeils fließen genauso ins Lernen ein wie Korrekturen per Antippen.

## Probleme beheben

| Problem | Ursache | Abhilfe |
|---|---|---|
| Statt 15 wird 19 (oder ein anderes, weit entferntes Feld) erkannt | Eine Kamera ist um einige Felder verdreht kalibriert | Auf dieser Kamera **Kalibrieren → 20 antippen**. Die App warnt, wenn zwei Kameras immer um ganze Felder auseinanderliegen. |
| Pfeil steckt in der Scheibe, erkannt wird „Miss“ | Spitze und Ende verwechselt oder eine Kamera sieht etwas anderes | Wird jetzt erkannt und korrigiert. Meldet nur eine von mehreren Kameras etwas neben der Scheibe, wird es verworfen. |
| „Miss“, obwohl nichts geworfen wurde | Kamera hat beim Einschlag gewackelt, Licht hat sich geändert | Wackeln wird jetzt ausgeglichen, Flecken ohne Pfeilform werden ignoriert. Gerät trotzdem fest montieren. |
| Pfeil geworfen, nichts erkannt | Oft Folge eines Fehlalarms: Die Aufnahme war schon voll | Falschen Pfeil antippen und korrigieren oder löschen. Zweite Kamera kommt spät an: Sie wird jetzt noch bis 1,6 s nachgereicht. |

**Einstellungen → Letzte Erkennungen** zeigt für jeden Wurf, was jede Kamera gemeldet hat
und was die App daraus gemacht hat – auch verworfene Fehlalarme. Damit siehst du schnell,
welche Kamera danebenliegt.

## Tipps für gute Erkennung

- Kamera eher **seitlich** als steil von unten: Je flacher der Blickwinkel, desto
  ungenauer wird es am oberen Rand der Scheibe.
- Die Scheibe sollte möglichst groß im Bild sein. Ausgewertet wird nur der Bereich um
  die Scheibe, mit **1080p** (Standard) also mehr Pixel pro Feld.
- Schatten der Pfeile werden herausgefiltert, und Helligkeitsschwankungen der Kamera
  werden ausgeglichen. Gleichmäßiges Licht hilft trotzdem am meisten.

## Ehrliche Einschätzung

In der Simulation lagen mit **zwei Kameras** etwa 13 von 15 Pfeilen richtig, mit **einer
Kamera** etwa 12 von 15. Die Fehler betrafen vor allem Pfeile knapp am Draht. Mit einer
Kamera wird es ungenauer, wenn die Spitze verdeckt ist. Echte Bedingungen wie Licht,
Schatten und Kalibrierung entscheiden über die Qualität. Rechne anfangs mit Korrekturen
und optimiere dann den Aufbau.

| Problem | Lösung |
|---|---|
| Kamera startet nicht | Adresse muss mit `https://` beginnen. In iOS unter Einstellungen → Safari → Kamera „Erlauben“. |
| Pfeile werden nicht erkannt | Kalibrierung prüfen, Empfindlichkeit im Menü erhöhen, mehr Licht. |
| Falsche oder doppelte Erkennung | Gerät wackelt oder Licht flackert. Empfindlichkeit senken, Halterung stabilisieren. |
| Koppeln klappt nicht | Beide Geräte online? Code richtig? Auf der Anzeige steht der Verbindungsstatus. Manche Firmen- oder Gäste-WLANs blockieren direkte Verbindungen. |
| „Ausrichtung passt nicht“ | Gerät wurde gedreht. Zurückdrehen oder neu kalibrieren. |
