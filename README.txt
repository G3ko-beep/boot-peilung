BOOT-PEILUNG – Prototyp 1.0

Enthalten:
- GPS-Standort über Browser-Geolocation
- Kamera mit Fadenkreuz
- Kompasssensor, soweit vom Browser/Gerät unterstützt
- manuelle Peilwinkel-Eingabe als Rückfallebene
- Spracheingabe der Entfernung (Web Speech API, browserabhängig)
- ausdrückliche Bestätigung der erkannten Meterzahl
- Zielpunktberechnung und Öffnen in Google Maps
- lokal gespeicherte Bootspunkte

WICHTIG:
1. Kamera, GPS und Sensoren benötigen in der Regel HTTPS und eine Nutzerfreigabe.
2. Zum Testen lokal: Dateien auf einen HTTPS-Webhost laden oder einen lokalen Entwicklungsserver mit HTTPS verwenden. Ein Doppelklick auf index.html reicht für Kamera/Sensoren meist nicht.
3. Android-Kompass-APIs sind browserabhängig. Dieser Prototyp zeigt nur dann einen automatischen Winkel, wenn der Browser einen geeigneten absoluten Heading-Wert bereitstellt. Sonst den Winkel aus einem geprüften Peilkompass manuell eintragen.
4. Das Kamera-Fadenkreuz ist noch NICHT zur optischen Achse des Geräts kalibriert. Es ist eine Zielhilfe, kein vermessungstechnisch kalibriertes Visier.
5. Die magnetische Missweisung wird noch nicht automatisch korrigiert. Der Winkel muss auf geografisch Nord bezogen sein.
6. Nicht zur Navigation, Kollisionsvermeidung oder als Sicherheitsausrüstung verwenden. Auf dem Wasser nur unter Einhaltung der Ausguckpflicht und ohne Ablenkung testen.

Die Berechnung nutzt eine kugelförmige Erdannahme (mittlerer Erdradius), für kurze Distanzen praktisch ausreichend; die Messfehler dominieren typischerweise.
