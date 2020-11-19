# Technische Daten des Ultraschallsensors HC-SR04

| Ultraschallsensor HC-SR04 | Params |
| ------------------------ | ------ |
| Betriebspannung          | 5V (+/- 10%)
Strombedarf                | ca. 2mA pro Messung
Signal Level               | TTL-Pegel
max. messbare Entfernung   | ca. 3m
min. messbare Entfernung   | ca. 2 cm
Maximalen Messungen pro Sekunde	| 50
Genauigkeit                | ca. 3mm
Pinbelegung                | Pin 1: VCC
Pin 2:                     | Trigger
Pin 3:                     | Echo
Pin 4:                     | GND

## Arbeitsweiße
Die eigentliche Messung wird über den Anschluss Trigger gestartet. Der Messvorgang wird durch eine fallende Flanke am Trigger-Eingang ausgelöst.
Das **vorhergehende High-Signal** muss dabei eine Mindestzeit von **10 uS** anliegen.
Der Ultraschallsensor sendet daraufhin nach ca. 250 µs ein 40 kHz Burst-Signal für die Dauer von 200 µs zur eigentlichen Sensorkapsel (Transducer).
Danach geht der Ausgang Echo sofort auf H-Pegel und der Ultraschallsensor wartet auf den Empfang des akustischen Echos.
Sobald das Echo registriert wird, fällt der Ausgang auf Low-Pegel. Nach 20 ms kann die nächste Messung erfolgen.

Um die genaue Entfernung zu ermitteln, muss ein Mikrocontroller also lediglich für 10 us ein High-Signal an den Trigger-Eingang legen und danach messen wie lange das High-Signal (Wartezeit auf Echo) am Echo-Signal anliegt. Wenn das High Signal länger als 200 ms angelegt war, dann wurde kein Hindernis vom Sensor erkannt (außer Reichweite).

**Messung Abfolge**
1. Trigger -> Low (min 10µs)
2. ca. 250 µs wait
3. 200µs -> 40kHz Burst Signal
3. Echo -> High (max 200ms)
4. WAIT min. 20ms

## Umrechnung Ultraschall -> cm
Da Ultraschall auch nur Schall ist bewegt sich dieser in etwa **332** Meter/Sekunde durch die Luft.
Die erhaltenen Daten teilen wir durch zwei, da wir nur den "Hinweg" zu einem Objekt ermitteln wollen.

Da Schall sich bei unterschiedlichen Temperaturen unterschiedlich verhält ergibt sich für genauere Berechnungen folgende Formel:

Ausbreitungsgeschwindigkeit (in Luft) =331,5 + (0,6 * Temp°)

Bei einer Raumtemperatur von 20° ergibt sich somit:
> **331,5+ (0,6 * 20) = 343,5 m/s**
Pro gemessener Mikrosekunde wäre der Schall also 0,03434 cm unterwegs gewesen.

## Codebeispiel
```Cpp
//Pinbelegung des Sensors am Arduino
#define trigger 3 // Arduino Pin an HC-SR04 Trig
#define echo 2    // Arduino Pin an HC-SR04 Echo

// Entfernung in cm über gewöhnlichen Ultraschallsensor mit Echo und Trigger messen
int getEntfernung()
{
  long entfernung=0;
  long zeit=0;

  digitalWrite(trigger, LOW);
  delayMicroseconds(3);
  noInterrupts();
  digitalWrite(trigger, HIGH); //Trigger Impuls 10 us
  delayMicroseconds(10);
  digitalWrite(trigger, LOW);
  zeit = pulseIn(echo, HIGH); // Echo-Zeit messen
  interrupts();
  zeit = (zeit/2); // Zeit halbieren
  entfernung = zeit / 29.1; // Zeit in Zentimeter umrechnen
  return(entfernung);
}
```
