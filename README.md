# eMail NEXT für Android

[Neueste Version und APK herunterladen](https://github.com/ShakieVan/eMail-NEXT/releases/latest)

eMail NEXT bündelt mehrere IMAP-Postfächer. Neue Nachrichten kannst du direkt in der Benachrichtigung einsortieren, als gelesen markieren oder in den Papierkorb verschieben.

## Einrichtung

1. Installiere die signierte APK auf einem Gerät ab Android 11. Tippe auf **Konto hinzufügen** und melde dich mit deinem eigenen Postfach an.
2. Wähle unter **Schnell verschieben** einen vorhandenen Zielordner und gib ihm eine kurze Beschriftung. Eine Aufbewahrungszeit kannst du bei deinem Mailanbieter oder in der App einrichten.
3. Unter **Synchronisierung → Synchronisierungszeitplan → Abrufintervall** kannst du Push, manuelle Abfrage oder ein Zeitintervall wählen. Speichere die Einstellungen.
4. Über **⋮ → Einstellungen → Hinweis zum Sofortabruf** lässt sich die Android-Kategorie **Sofortabruf** dauerhaft ausblenden. Lass **Neue E-Mails** und **Verschieben und Rückgängig** eingeschaltet.

## Neue E-Mails direkt bearbeiten

Klappe die Benachrichtigung einer einzelnen Mail auf. Ab Version 0.11.0 findest du die Aktionen in dieser Reihenfolge.

- **Doppelpfeil mit Ordnername** verschiebt die Mail in dein Schnellziel. Diese Taste erscheint nur, wenn du ein Ziel eingerichtet hast.
- **Ordner mit Pfeil** öffnet die Ordnerauswahl des Kontos.
- **Offener Briefumschlag** markiert die Mail als gelesen. Sie bleibt im Posteingang.
- **Roter Papierkorb** verschiebt die Mail in den Papierkorb dieses Kontos. Fehlt die Zuordnung oder hat sie sich seit der Benachrichtigung geändert, bleibt die Mail im Eingang. Prüfe dann **Kontoeinstellungen → Papierkorb**.

Nach dem Verschieben oder Löschen kannst du acht Sekunden lang auf **Rückgängig** tippen.

## Wenn Benachrichtigungen verspätet ankommen

Prüfe unter **⋮ → Einstellungen → Benachrichtigungen**, ob **App-Benachrichtigungen** und **Neue E-Mails** eingeschaltet sind. **Akku und Hintergrundabruf** führt zur App-Info. Wenn Android den Abruf verzögert, kannst du dort unter **Akku** die Hintergrundnutzung erlauben. Das kann den Akkuverbrauch erhöhen. Öffne die App anschließend einmal.

Unter **Kontoeinstellungen → Synchronisierung** siehst du, wann die App den Posteingang zuletzt erfolgreich geprüft hat. Bei einem festen Abrufintervall kann die Meldung erst beim nächsten Abruf erscheinen.

## Ein Postfach offline mitnehmen

Öffne **⋮ → Einstellungen → Offline-Speicher** und wähle dein Postfach. Der Offline-Abruf ist anfangs ausgeschaltet. Beim Einrichten ist **Nur im WLAN** vorausgewählt. Auf Wunsch läuft der Abruf nur am Ladegerät.

1. Wähle **Zeitraum des Kontos → 2 Jahre** oder stelle unter **Individuell** Jahre, Monate und Tage ein. Die Vorschau zeigt den ersten eingeschlossenen Empfangstag. Seit Version 0.8.0 gilt derselbe Zeitraum für die normale Anzeige und den Offline-Abruf.
2. Unter **Maximale Offline-Größe pro E-Mail** wählst du eine Grenze für die komplette Nachricht einschließlich Anhängen. Voreingestellt sind 20 MiB. Mit **Unbegrenzt** entfällt diese Grenze.
3. Wähle alle Ordner oder einzelne Ordner aus. Tippe auf **Übernehmen** oder beim ersten Mal auf **Offline-Abruf starten**.

Für das gesamte Postfach wählst du **Alle**, **Unbegrenzt** und **Alle Ordner, auch neue**. Das kann viel Speicher und Datenvolumen beanspruchen.

Nach dem Start siehst du den Fortschritt im gewählten Zeitraum und nach den ersten Downloads eine geschätzte Restzeit. Du kannst pausieren und fortsetzen. Bereits gespeicherte ältere Mails bleiben beim Verkürzen des Zeitraums über die Offline-Suche verfügbar. Der Abgleich kann auf dem Server gelöschte Nachrichten auch lokal entfernen.

## Nur das Handy aufräumen

Öffne **⋮ → Einstellungen → Offline-Speicher** und wähle das Postfach. Übernimm zuerst Änderungen an Zeitraum, Größe und Ordnerauswahl. Tippe unter **Offline-Speicher aufräumen** auf **Jetzt prüfen**. Du siehst vorab die Anzahl und Größe der Kopien. Erst **Vom Gerät entfernen** gibt den Speicher frei.

Die App wählt eine Kopie aus, wenn **mindestens eine** dieser Bedingungen zutrifft.

- Die Mail wurde vor dem ersten Tag des gewählten Zeitraums empfangen.
- Die gesamte Mail einschließlich kodierter Anhänge überschreitet die eingestellte Offline-Größe.
- Der Ordner gehört nicht mehr zur Auswahl für den Offline-Abruf.

Mit **2 Jahre**, **Unbegrenzt** und **Alle Ordner, auch neue** erfasst die Bereinigung nur ältere Mails. Die Prüfung braucht Internet. Sie gleicht die Nachrichtenkennungen im Lesemodus mit dem Server ab. Bei unklarer Zuordnung bleibt die Kopie erhalten. Entfernt werden lokale Nachrichteninhalte und zugehörige Anhänge. Kopfzeilen, Vorschauen, separat gespeicherte Dateien und die Originale beim Anbieter bleiben erhalten.

Unter **Automatisch aufräumen** kannst du pro Postfach täglich, alle 7 oder alle 30 Tage aufräumen lassen. Voreingestellt ist **Aus**. Die Automatik verwendet die jeweils gespeicherten Regeln ohne weitere Rückfrage. Sie läuft erstmals nach dem gewählten Intervall und nur bei aktivem Offline-Abruf. Die Vorgaben für WLAN und Ladegerät gelten auch hier. Android kann den Lauf verzögern.

**Alle Offline-Kopien entfernen** betrifft dagegen das gesamte Postfach auf diesem Gerät. Die **Aufbewahrungszeit** eines Ordners ist eine separate Funktion, die Nachrichten auch auf dem Server verschieben oder löschen kann.

## E-Mails finden

Die Lupe durchsucht beim Tippen den geladenen Ordner mit dem aktuellen Filter. Ab vier Zeichen prüft die App auch offline gespeicherte Nachrichtentexte. Die Suchtaste auf der Tastatur bestätigt die lokale Suche.

Bei einzelnen Wörtern ab vier Buchstaben schlägt **Meintest du …?** passende Ergänzungen oder Korrekturen vor. Dafür berücksichtigt die App Betreff, Absender, Empfänger, E-Mail-Adressen und lokal verfügbare Texte. Mit einem Tipp auf den Vorschlag wird etwa aus **sicherh** das Wort **Sicherheitswarnung**.

**Auf dem Server suchen** ergänzt die lokalen Treffer im aktuellen Ordner. Manche Server finden nur ganze Wörter. Lokale Treffer bleiben sichtbar, auch wenn der Server keine passenden Nachrichten meldet. Bei **Alle Posteingänge** fragt die App alle Posteingänge ab und zeigt bis zu 100 Servertreffer je Konto.

**Offline suchen** durchsucht auch die anderen lokal verfügbaren Ordner und bietet dort ebenfalls Korrekturen an. Bei Anhängen durchsucht die App nur die Dateinamen.

## Filtern und sortieren

Über den **Trichter** kannst du zum Beispiel nur ungelesene Nachrichten anzeigen. Bei aktivem Filter ist der Trichter rot ausgefüllt. Mit **Alle** hebst du den Filter auf.

Tippe auf **Sortieren**, wähle **Alter**, **Absender**, **Betreff**, **Lesestatus** oder **Größe** und darunter die gewünschte Reihenfolge. Mit **Übernehmen** speicherst du deine Wahl. Bei der Sortierung nach Betreff überspringt die App Kürzel wie „AW:“ und „WG:“ am Anfang.

Ziehe die Liste zum Aktualisieren nach unten.

## Startordner

Unter **⋮ → Einstellungen → Startordner** wählst du die Ansicht für den nächsten App-Start. Neben **Alle Posteingänge** stehen der zuletzt geöffnete Ordner und deine Favoriten zur Auswahl. Tippe auf ein Postfach, um einen beliebigen Ordner daraus zu wählen. Fehlt der gewählte Ordner später, öffnet sich der Posteingang dieses Kontos.

## Ordner und Aufbewahrung

In der Seitenleiste kannst du Postfächer und Ordner auf- und zuklappen. Die App merkt sich deine Ansicht. Nach 30 Minuten prüft sie beim nächsten Mailabruf die Ordnerliste erneut. Ziehe die Nachrichtenliste nach unten, um sie sofort zu aktualisieren.

Halte einen Ordner oder Favoriten gedrückt, um eine **Aufbewahrungszeit** festzulegen. Wähle **In den Papierkorb verschieben** oder **Endgültig löschen**. Mit **Prüfen** siehst du vor dem Aktivieren, wie viele Mails bereits fällig sind. Maßgeblich ist der Empfangstag. Das Verschieben in den Ordner setzt die Frist nicht zurück.

**Die Regel ist anfangs ausgeschaltet.** Nach der Aktivierung bearbeitet das Gerät fällige Mails automatisch, auch ungelesene und noch nicht heruntergeladene. Dafür braucht es Internet und den automatischen Mailabruf. Bei Gmail betrifft die Aktion die Nachricht unter allen Labels. Endgültiges Löschen lässt sich nicht rückgängig machen. Halte den Ordner mit Uhrsymbol erneut gedrückt, um die Regel auszuschalten. Löschfristen deines Anbieters laufen unabhängig weiter.

## Datenschutz und Updates

Die App enthält keine eingerichteten Postfächer. Der Mailabruf läuft direkt über die Server des jeweiligen Anbieters. Zugangsdaten und offline gespeicherte Nachrichteninhalte sind auf dem Gerät verschlüsselt. Kopfzeilen und Vorschauen liegen in der privaten App-Datenbank. Bei der Google-Anmeldung kann bis zur Prüfung durch Google ein Warnhinweis erscheinen. [Datenschutz und Google-Zugriff](https://shakievan.github.io/eMail-NEXT/datenschutz.html)

Dieses Repository enthält die öffentlichen Installationsdateien und Versionshinweise. Unter **⋮ → Einstellungen → Updates** kannst du nach neuen Versionen suchen. Bis einschließlich 0.5.0 findest du **Updates** direkt im ⋮-Menü. Installiere die signierte APK über die bisherige Version, damit deine lokalen Konten und Einstellungen erhalten bleiben.
