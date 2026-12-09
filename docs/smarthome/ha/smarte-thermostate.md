---
title: Smarte Thermostate an der Wetterführung
sidebar_label: Smarte Thermostate
sidebar_position: 20
experimental: true
---

# Smarte Thermostate an der Wetterführung

**Experiment.** Diese Seite ist ein Feldbericht, keine Empfehlung der Bosch/Buderus-Doku und kein Ersatz für [Wärmepumpe in Home Assistant](https://bosch-buderus-wp.github.io/docs/smarthome/ha). Die bestehende Anleitung wird hier nicht verändert. Wer die Seite später einhängt, legt sie als Unterseite daneben.

Getestet an **einer** Luft-Wasser-Anlage (Bosch/Buderus, EMS-ESP, Home Assistant, Tado-Heizkörperventile, Heizkörper, kleiner Puffer). Andere Regler, andere Ventile, Fußbodenheizung: die Zahlen nicht übernehmen.

Die Entitäten unten sind **Beispiele**. Namen und die Liste der Räume muss jede Anlage selbst setzen.

## Worum es geht

Ohne Raumgerät folgt die Wärmepumpe nur der Heizkurve. Smarte Thermostate öffnen und schließen Heizkörper, die Wärmepumpe sieht das nicht. Bei geschlossenen Ventilen heizt sie das Wasser am Gerät, bis die Hysterese stoppt, und startet wieder, wenn dieses Wasser abgekühlt ist.

```mermaid
flowchart LR
  valves["Ventilöffnung der Räume"] --> demand{"irgendein Ventil ≥ Schwelle?"}
  demand -->|nein, und Verdichter aus| idle["Offset = Idle"]
  demand -->|ja| tier{"einer dieser Räume mit Soll über der Komfortschwelle?"}
  tier -->|nein| low["Offset = Basis niedrig"]
  tier -->|ja| high["Offset = Basis hoch"]
  idle --> ems["hc1_offsettemp"]
  low --> ems
  high --> ems
  ems --> curve["Heizkurve plus Offset = Soll-Vorlauf"]
  curve --> hyst["Stopp bei Soll + 4 K\nStart bei Soll − 2 K"]
  hyst -->|Heizen 2 min ohne Bedarf| sink["tado.set_climate_timer\n1 h Ist+0,5 auf einem Raum"]
  sink -->|Ventil öffnet| demand
  valves -->|anderer Raum > 0% 2 min| boost["Wohnraum Soll+1 K 1 h"]
  boost -->|Timerende + Überschneidung| restore["alter Soll MANUAL / NEXT_TIME_BLOCK"]
```

Geschrieben wird **nur** die Temperaturanhebung der Heizkurve (`hc1_offsettemp` über EMS-ESP). Nicht der Betriebsmodus des Heizkreises, nicht der direkte Soll-Vorlauf.

## Helfer

| Beispiel-Entität | Rolle | Beispielwert im Versuch | Grenze |
|------------------|--------|-------------------------:|--------|
| `input_number.offset_without_demand` | Offset ohne Wärmebedarf | −5 K | Unter −5 K verwirft EMS den Schreibwert still |
| `input_number.offset_with_demand` | Basis, solange Bedarf da ist, aber kein Raum über der Komfortschwelle liegt | −3 K | Cap ist Basis + 3 K, hier 0 K |
| `input_number.offset_with_high_setpoint` | Basis, sobald ein anfordernder Raum einen höheren Soll hat | −1 K | Cap dann +2 K |
| `input_number.offset_default` | Ziel, wenn der Schalter aus geht | 0 K | |
| `input_boolean.ems_enable` | An = diese Automatisierung darf schreiben | an | Aus setzt den Offset auf `offset_default` |
| `binary_sensor.tado_heat_demand` | Irgendein beobachtetes Ventil ≥ 20 % | | 20 % lässt Mikroöffnungen aus |
| `binary_sensor.tado_high_setpoint` | Ventil ≥ 20 % **und** Soll dieses Raums > 21 °C | | Schwelle ist ein Anlagenwert, kein Naturgesetz |

Die 21 °C sind der Soll des Thermostats, nicht die gemessene Raumtemperatur. Hängt die Anhebung an der Ist-Temperatur, bleibt der Vorlauf niedrig, solange der Raum den höheren Soll noch nicht erreicht hat.

## Ablauf

| Ereignis | Warten | Schreiben |
|----------|--------|-----------|
| Bedarf wird an | 2 min | mindestens die niedrige oder die hohe Basis, siehe unten |
| Hoher Soll wird an | 2 min | auf die hohe Basis, auch während eines Laufs |
| Hoher Soll geht aus | 2 min | zurück auf die niedrige Basis **nur wenn der Verdichter schon aus ist** |
| Verdichter geht aus, Bedarf ist noch da, hoher Soll ist aus | sofort | niedrige Basis |
| Bedarf ist aus | 20 min **und** Verdichter aus, nicht während Abtauen | Idle |
| Home Assistant startet | sofort | Zustand nach der dann geltenden Zeile |

Die tatsächliche Ziel-Anhebung liegt nicht stur auf der Basis. Liegt der Soll-Vorlauf bei dieser Basis schon mindestens 2 K über dem Ist-Vorlauf, bleibt es bei der Basis. Sonst wird der Offset so weit angehoben, dass der Soll-Vorlauf etwa Ist + 2 K trifft, aber nicht über **Basis + 3 K**.

Sprünge größer als 5 K schreibt ein Skript in Schritten. EMS verwirft große Sprünge und Werte unter −5 K. Übernimmt das Gerät den Wert nicht, bricht das Skript ab.

```mermaid
sequenceDiagram
  participant V as Ventile
  participant HA as Home Assistant
  participant EMS as EMS-ESP
  participant HP as Verdichter
  V->>HA: ein Ventil ≥ 20 %, Soll ≤ 21 °C
  Note over HA: 2 min
  HA->>EMS: Offset = niedrige Basis
  EMS->>HP: Soll-Vorlauf aus Kurve plus Offset
  V->>HA: derselbe oder ein anderer Raum, Soll > 21 °C
  Note over HA: 2 min
  HA->>EMS: Offset = hohe Basis, Cap Basis+3
  HP-->>HA: Verdichter aus, hoher Soll schon zu
  HA->>EMS: zurück auf die niedrige Basis
```

![Drei Offset-Stufen](../../../assets/offset-stufen.svg)

## Was das mit dem Vorlauf macht

Ein Heizkreis hat einen Vorlauf. Der höchste anfordernde Raum bestimmt ihn. Die anderen Räume machen ihre Ventile zu.

| Lage | Basis | höchstes Offset |
|------|------:|----------------:|
| kein Ventil über der Schwelle | −5 K | −5 K |
| Bedarf, alle anfordernden Solls ≤ 21 °C | −3 K | 0 K |
| Bedarf, mindestens ein Soll > 21 °C | −1 K | +2 K |

Das sind die Werte **dieser** Versuchsanlage ab dem 7. Dezember 2026. Vorher gab es nur eine Basis. Wer die Stufe nachbaut, setzt die beiden Basen nach der eigenen Kurve, nicht nach dieser Tabelle.

## Nachtakt gegen geschlossene Ventile

Bei Außentemperaturen um −3 °C und Idle −5 K endeten die kurzen Läufe einer Nacht immer bei etwa 35 °C und starteten wieder bei etwa 29 °C. Das ist das Hystereseband Soll + 4 K / Soll − 2 K bei einem Soll-Vorlauf von etwa 31 °C. Die Pause dazwischen dauerte etwa eine Stunde, der Abfall etwa 6 K.

```mermaid
xychart-beta
    title "Eine Nacht, Vorlauf am Ende der Kurzläufe"
    x-axis ["00:54", "02:21", "03:43", "05:00", "05:46"]
    y-axis "Vorlauf °C" 20 --> 45
    bar [35, 34.9, 34.9, 35.7, 36]
```

| Start | Auslöser | Außen | Vorlauf Start | Vorlauf Ende | Dauer | Strom | Arbeitszahl |
|-------|----------|------:|--------------:|-------------:|------:|------:|------------:|
| 00:54 | kein Bedarf | −3,1 °C | 28,7 °C | 35,0 °C | 26 min | 0,30 kWh | 2,2 |
| 02:21 | Ventil 11 % | −3,3 °C | 28,8 °C | 34,9 °C | 23 min | 0,26 kWh | 2,2 |
| 03:43 | Ventil 11 % | −3,5 °C | 28,9 °C | 34,9 °C | 22 min | 0,26 kWh | 2,1 |
| 05:00 | kein Bedarf | −3,6 °C | 29,0 °C | 35,7 °C | 34 min | 0,39 kWh | 2,1 |
| 05:46 | kein Bedarf | −3,2 °C | 23,2 °C | 36,0 °C | 35 min | 0,45 kWh | 2,8 |
| 07:09 | kein Bedarf | −3,7 °C | 30,2 °C | 43,5 °C | 3 h 19 min | 3,52 kWh | 2,7 |

11 % liegt unter der Schwelle von 20 %. Für die Automatisierung sind das dieselben Läufe wie „kein Bedarf“. Der Lauf um 05:46 fällt aus der Reihe: 12 Minuten nach 35,7 °C startet er bei 23,2 °C. So schnell kühlt der Puffer nicht aus.

Über 6 K und etwa 71 l Wasser sind rund **0,5 kWh**. Die kurzen Läufe haben 0,55–0,8 kWh Wärme abgegeben. Eine gedämmte Hülle dieser Größe verliert bei 12 K über Raumtemperatur eher 15–30 W. Die gemessene Abkühlung liegt bei etwa **500 W**. Das ist der Puffer plus die angeschlossenen Rohre und knapp offene Ventile, nicht die Dämmung allein. Die Form ist eine Abkühlung nach Newton, im engen Band von 35 auf 29 °C fast 6 K in der ersten Stunde. Bei einer Umgebung von etwa 20 °C passt dazu eine Zeitkonstante von etwa 2 h.

Weiter unter −5 K kann der Offset nicht. Die Basis der Kurve abzusenken verschiebt den Vorlauf bei Frost nur um etwa 1 K. Den Heizkreis auf „aus“ zu stellen hat in diesem Versuch den Soll-Vorlauf des Kessels auf 75 °C springen lassen und wurde zurückgenommen.

## Ob die Räume den Soll erreichen

Ausschnitt aus zwei Tagen mit der niedrigen Basis (−3 K, Cap 0 K), Außentemperatur um −3 °C.

| Raumrolle | Ergebnis |
|-----------|----------|
| Räume mit Soll 17–21 °C | Soll im Heizbetrieb erreicht oder der Raum lag schon darüber |
| Wohnraum, Soll 20,5 °C | über den Tag gehalten |
| Wohnraum, Soll 21,5 °C | nach gut vier Stunden 20,9 °C, dann Nachtabsenkung. Die Cap 0 K und 45 °C Soll-Vorlauf waren nur die letzte Stunde aktiv |
| weiterer Raum, Soll 22 °C | bis 21,4 °C, Abstand blieb etwa 0,6 K. Ein Soll von 21 °C wurde am nächsten Morgen überschritten |
| Bad, Soll 21,5 °C am Morgen | erreicht |

Daraus die zweite Basis: anheben, wenn ein Raum mehr als 21 °C verlangt. Nicht für alle, und nicht zurück auf die frühere Cap von +3 K.

## Arbeitszahl

Die System-Arbeitszahl dieser Anlage (Stromzähler der Wärmepumpe geteilt durch die Wärmemenge der Regelung) lag im November oft zwischen 2,0 und 2,5. An den Betriebspunkten derselben Tage liegt eine Datenblatt-COP aus EN-14511-Stützpunkten etwa 1,1 bis 1,9 darüber. Kurzläufe, Warmwasser, Abtauen und Nebenverbrauch stehen in der Systemzahl, nicht in der stationären COP. Fünf Kelvin weniger Vorlauf heben die Datenblatt-COP nur um etwa 0,2. Der größere Hebel in den Messungen waren längere Läufe in einen offenen Kreis.

Ältere Wochenwerte und die zugehörigen Grafiken stehen im [README](../../../README.md) und unter `assets/`.

## Idle-Abnehmer per Tado-Timer (seit 08.12.2026)

Bei Frost liegt der Idle-Offset schon am EMS-Floor (−5 K). Der Verdichter kann trotzdem in geschlossene Ventile neu starten. Zusätzliche Automation: bleibt `heatingactive` **2 min** an und kein Tado-Bedarf (kein WW/Abtauen/Fenster/bestehendes Overlay, EMS-Schalter an, Raum-Ist &lt; 22 °C), dann `tado.set_climate_timer` **1 h** auf einem Wohnraum-Climate mit Soll **Ist+0,5 K** (mind. 20 °C).

Das ist ein **TIMER**-Overlay: Tado kehrt danach selbst zum Zeitplan zurück. Sobald das Ventil ≥ 20 % öffnet, geht der Bedarf an und der Offset-Bump hebt die Kurve — gewollt. Verifiziert am 08.12. mit einem 3‑min-Timer-Test (`termination: TIMER`). Beispiel: [`tado-idle-sink-automation.yaml`](../../../examples/tado-idle-sink-automation.yaml).

## Wohnraum +1 K bei Fremdbedarf (seit 09.12.2026)

Kurze Läufe kommen oft von einem **kleinen** Raum allein. Companion: hält ein Nicht-Wohnraum-Ventil **> 0 %** für **2 min** (EMS-Schalter an, Fenster zu, Boost nicht schon aktiv), dann Snapshot von Soll/Overlay und `tado.set_climate_timer` **1 h** mit **Soll+1 K**. Ein bestehendes Overlay wird bewusst ersetzt.

Nach Timer-Ende fällt Tado auf den Zeitplan. Restore nur bei Überschneidung: vorher Overlay an **und** Zeitplan-Soll ≠ Snapshot (\(O_0 \land |S_1-S_0|>0{,}05\)) → alten Soll als `MANUAL` bzw. `NEXT_TIME_BLOCK`. Die exakte Endzeit eines alten Timers (z. B. bis 23:00) liefert HA nicht. Beispiele: [`tado-foreign-demand-boost-automation.yaml`](../../../examples/tado-foreign-demand-boost-automation.yaml), [`…-restore.yaml`](../../../examples/tado-foreign-demand-boost-restore.yaml).

## Was dieser Versuch nicht ist

- Kein Ersatz für einen hydraulischen Abgleich oder einen immer offenen Heizkörper.
- Keine Regelung der Einzelräume. Die Ventile bleiben die Raumregelung.
- Kein Ausschalten der Wärmepumpe. Der Idle-Offset senkt den Soll-Vorlauf und verhindert die Neustarts nicht, solange die Heizgrenze unterschritten ist.
- Kein dauerhaftes Tado-Overlay (`climate.set_temperature`) — nur zeitbegrenzte Timer.
- Kein Schreiben von `selflowtemp` oder `heatingactivated`. Die Bedieneinheit überschreibt beides.

Beispiele zum Nachbauen, mit Platzhaltern statt der Entitäten dieser Anlage: [`examples/`](../../../examples/).

Das Protokoll der Versuchsanlage, Tag für Tag: [Feldlog](feldlog.md).
