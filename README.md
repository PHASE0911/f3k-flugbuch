# F3K Flugbuch und F3K Tracker

Web-Apps fuer F3K-Segelflug mit der FrSky X18 / Ethos. Sie laufen direkt im Browser ueber GitHub Pages.

## index.html - F3K Flugbuch

https://phase0911.github.io/f3k-flugbuch/

Flugauswertung: Fluege, Flugzeiten, Abwurfhoehe, Sinken, Thermik und Wind. CSV-Logs vom CYD-Tracker und vom Waveshare-Tracker laedt man ueber 'Datei oeffnen', mehrere Sessions lassen sich vergleichen. Logs der F3K Bridge erscheinen automatisch auf der Startseite.

Fuer Kollegen mit dem CYD-Tracker: Seite oeffnen, CSV aus der Dateien-App laden, fertig.

## bridge.html - F3K Tracker mit Bridge

https://phase0911.github.io/f3k-flugbuch/bridge.html

Live-App fuer die F3K Bridge, eine CodeCell C3 an der X18. Am iPhone im Browser Bluefy oeffnen, der Web Bluetooth kann. Zeigt live Hoehe, Steigen, Timer, Hoehenverlauf und den Wind der Windstation. Flieger waehlen, Aufzeichnung per Schieberegler starten und stoppen, Logs von der Bridge laden und im Reiter Flugbuch ansehen. Mit Toenen und Sprachansagen.

Beide Dateien muessen im selben Ordner liegen, die Tracker-App laedt das Flugbuch aus index.html.
