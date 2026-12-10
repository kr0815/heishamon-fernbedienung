# HeishaMon Fernbedienung (Browser-Version)

Eine Web-Fernbedienung für Panasonic-Aquarea-Wärmepumpen mit [HeishaMon](https://github.com/Egyras/HeishaMon).
Sie besteht aus einer einzigen HTML-Datei, die direkt im Browser läuft, auf PC, Tablet oder Handy.
Einen eigenen Server braucht sie nicht. Die Seite spricht über MQTT-WebSocket direkt mit deinem Broker.

## Was sie kann

**Anzeige**
- Außentemperatur, Vorlauf, Rücklauf, Warmwasser und Kompressorfrequenz
- Durchfluss (l/min), tatsächliche Spreizung (Vorlauf − Rücklauf) und die daraus berechnete Wärmeleistung
- Heizkurve als Grafik mit dem aktuellen Außentemperatur-Punkt
- alle Live-Werte von HeishaMon als Tabelle

**Bedienung**
- Wärmepumpe ein/aus, Betriebsart (Heizen, Kühlen, Auto, Warmwasser und Kombinationen)
- Flüstermodus (Stufe 1–3) und dessen Priorität
- Zone 1: Festwert oder Verschiebung der Heizkurve, dazu Eckwerte der Heizkurve setzen
- Kühl-Soll und Warmwasser-Soll
- Spreizung beim Heizen (1–15 K) und Obergrenze der Pumpe (64–254)
- eigene HeishaMon-Befehle frei senden

## Voraussetzungen

1. **HeishaMon** mit MQTT ist eingerichtet und meldet seine Werte an deinen Broker.
2. Dein **MQTT-Broker hat einen WebSocket-Listener.** Ein Browser kann kein normales MQTT auf Port 1883 sprechen, nur MQTT über WebSocket.
   Bei Mosquitto ergänzt du dafür in der `mosquitto.conf`:

   ```
   listener 1883
   listener 9001
   protocol websockets
   ```

   Ab Mosquitto 2.0 brauchst du zusätzlich entweder `allow_anonymous true` oder eine Passwortdatei (`password_file`). Danach Mosquitto neu starten.
3. Beim ersten Laden braucht die Seite Internet: Die MQTT-Bibliothek (MQTT.js) kommt von `cdn.jsdelivr.net`.

## Benutzung

1. `heishamon-browser.html` herunterladen und im Browser öffnen (Doppelklick genügt).
2. Beim ersten Öffnen erscheint das Formular **„Verbindung zum MQTT-Broker“**. Dort trägst du ein:

   | Feld | Beispiel | Hinweis |
   |---|---|---|
   | Adresse | `192.168.178.47` | IP oder Name des Brokers |
   | Port | `9001` | Port des WebSocket-Listeners |
   | Pfad | `/mqtt` | Mosquitto akzeptiert jeden Pfad |
   | TLS (wss) | aus | nur an, wenn der Listener ein Zertifikat hat |
   | Benutzer / Passwort | leer | nur, wenn dein Broker eine Anmeldung verlangt |
   | Topic-Präfix | `panasonic_heat_pump` | so wie in HeishaMon unter „MQTT topic base“ eingestellt |

3. **„Speichern & verbinden“.** Oben steht dann „Broker: verbunden“ und „Heishamon: Online“.

Die Angaben speichert nur dein eigener Browser, in der Datei selbst steht nichts davon.
Ändern kannst du sie jederzeit über **„⚙ Verbindung“** oben auf der Seite.

## Sicherheit

- Die Seite hat **keinen eigenen Passwortschutz.** Wer den Broker erreicht, kann die Wärmepumpe schalten.
- Betreibe den WebSocket-Listener deshalb nur **im eigenen Heimnetz**, oder schütze ihn mit Benutzer, Passwort und TLS (`wss://`), wenn er von außen erreichbar sein soll.
- Benutzer und Passwort liegen im Speicher des Browsers (localStorage). Auf fremden oder gemeinsam genutzten Geräten solltest du sie nicht speichern.

## Haftungsausschluss

Diese Fernbedienung sendet echte Befehle an deine Wärmepumpe, zum Beispiel Betriebsart, Solltemperaturen, Spreizung und Pumpenleistung.
Die Nutzung erfolgt **auf eigene Gefahr.** Prüfe vor dem Ändern, welche Werte und Bereiche für dein Modell zulässig sind.
Falsche Einstellungen können die Effizienz verschlechtern, die Anlage takten lassen oder im Extremfall Schäden verursachen.
Der Autor übernimmt keine Haftung für Schäden an der Anlage, am Gebäude oder für Folgekosten.

Dieses Projekt steht in keiner Verbindung zu Panasonic oder zum HeishaMon-Projekt.

## Lizenz

MIT-Lizenz, siehe [LICENSE](LICENSE). Du darfst die Datei frei nutzen, ändern und weitergeben.
