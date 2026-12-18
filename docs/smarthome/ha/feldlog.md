# Feldlog der Versuchsanlage

Rohprotokoll einer Anlage. Nicht verallgemeinern. Namen von Nebenräumen sind hier Rollen, keine Personen. Zeiten Europe/Berlin.

Anlage: Luft-Wasser, Bosch/Buderus über EMS-ESP, Heizkörper, Puffer etwa 71 l, Tado an den Heizkörpern, Home Assistant. Heizkurve HK1: Basis-Vorlauf 28 °C, Auslegung 50 °C bei −13 °C, Maximum 55 °C, Raumeinfluss 0, Raumgerät aus. Heizgrenze ab 14. November 2026: 15 °C.

Die System-Arbeitszahl ist Strom der Wärmepumpe geteilt durch die von der Regelung gezählte Wärme.

## 2026-10-13 — Stall bei mildem Wetter

Außen etwa 15 °C, gedämpft etwa 17 °C. Soll-Vorlauf ohne Extra-Offset etwa 32 °C, Ist-Vorlauf ebenso. Die Pumpe blieb aus, weil Ist und Soll aufeinander lagen. Die Ventile hatten nachmittags lange 0 % geöffnet. Ein Boost und ein erzwungener Pumpenstart wurden vom Gerät verworfen.

Kurztest: Basis-Vorlauf 38 °C und Heizkreis manuell. Pumpe und Verdichter liefen, Vorlauf stieg. Danach zurück auf Basis 28 °C, Modus auto, Offset **0 → +4 K**. Soll-Vorlauf danach etwa 40 °C statt 32 °C.

Am selben Abend stieg der Wohnraum bei Soll 23 °C nur um etwa 0,3 K in dreieinhalb Stunden. Zwei Verdichterblöcke, etwa 58 und 102 Minuten. Später wurde der Wunsch-Soll dieses Raums auf 22 °C gelegt, nicht 23 °C.

## 2026-10-19 — Kein vorgetäuschtes Raumgerät

Ein simuliertes Wandthermostat (CR10), das die Ventile als Raumtemperatur an den Regler meldet, wurde verworfen. Der Raumeinfluss ist ein Raumregelkreis, kein Bedarfssignal. Raumgerät bleibt aus. Der gewählte Hebel ist die Temperaturanhebung.

## 2026-10-29 — Abtauen sichtbar gemacht

Status und Zeitpunkt des letzten Abtauens im Dashboard. Keine Änderung an der Kurve.

## 2026-11-10 — Offset +4 → +2 K

Außen etwa 10 °C, gedämpft 7,8 °C. Soll-Vorlauf 46 °C, Ist 49 °C, Rücklauf 45,6 °C. Der Wohnraum lag über dem nächtlichen Soll. Abtauen bei feuchter Luft um 5 °C, auch am 9. November, wurde als normal gewertet, nicht als Zeichen einer zu niedrigen Kurve. Offset auf **+2 K**.

## 2026-11-14 — Offset auf 0 K, Idle −5 K, ein verworfener Stopp

Heizgrenze **21 → 15 °C**, damit die Übergangszeit weniger Starts erzeugt.

Offset **+2 → 0 K**. Bei gedämpft etwa 5 °C lag der Soll-Vorlauf noch um 44 °C, der Wohnraum oft über Soll.

Versuch, ohne Abnehmer nicht zu heizen: Heizkreis auf `aus`. Der Soll-Vorlauf am Kessel sprang auf **75 °C**, der Verdichter lief weiter. Zurück auf auto. Direkter Soll-Vorlauf und „Heizen aus“ am Kessel wurden danach nicht mehr als Hebel benutzt.

Ab etwa 18:35 Offset-Bump: ohne Bedarf **−5 K** (Werte darunter verwirft EMS still, auch −6 und −12), mit Bedarf mindestens 0 K, dazu ein Stoß bis Ist + 2 K, Deckel Basis + 3 K. Erster Idle-Lauf: Offset −5 K, Soll-Vorlauf 31 °C, Ist noch etwa 42 °C, Verdichter aus.

Schalter, der den Bump abschaltet und den Offset auf 0 K zurücksetzt.

## 2026-11-15 — weniger Stoß, höhere Ventilschwelle

Bedarf-Entprellung **5 → 2 min**. Stoßziel Ist + 3 → **Ist + 2 K**. Deckel **Basis + 3**. Ventilschwelle **10 → 20 %**.

Cloud-Verzug am Bad, Referenzmorgen: Soll in der App etwa 07:30, Home Assistant sieht das Ventil etwa 07:45, Offset verlässt −5 K um 07:50, Verdichter 07:52. Eine lange Entprellung oben auf den Cloud-Verzug legt den Start unnötig nach hinten.

## 2026-11-07 bis 2026-11-21 — Starts und Arbeitszahl

| Zeitraum | Außen mittel | Starts pro Tag | Strom kWh/Tag | Wärme kWh/Tag | Arbeitszahl | Stand |
|----------|-------------:|---------------:|--------------:|--------------:|------------:|-------|
| 7.–13.11. | 6,9 °C | 13,9 | 9,0 | 19,6 | 2,2 | fester Offset +2 / +4 K |
| 15.–21.11. | 7,7 °C | 8,6 | 5,5 | 11,0 | 2,0 | Offset-Bump |

Spitze davor: 22 Starts am 13.11. bei 3,7 °C im Tagesmittel. Milderes Wetter erklärt einen Teil des Rückgangs. Grafiken: `assets/starts-vs-outdoor-temp.svg`, `assets/weekly-averages.svg`.

## 2026-11-21 bis 2026-11-28 — Frost

Kein Defektbild. 7-Tage-Arbeitszahl **2,16**, davor etwa 2,5. Etwa 11 Starts am Tag, Median-Lauf etwa 33 Minuten. Warmwasser einmal täglich um die Mittagszeit. Abtauen ab dem 23.11., zusammen etwa 47 Minuten.

| Tag | Strom | Wärme | Arbeitszahl | Außen mittel | Vorlauf mittel |
|-----|------:|------:|------------:|-------------:|---------------:|
| 21.11. | 5,3 kWh | 14,2 kWh | 2,7 | 6 °C | 36 °C |
| 22.11. | 8,2 | 20,0 | 2,4 | 2 °C | 38 °C |
| 23.11. | 9,2 | 20,2 | 2,2 | 1 °C | 42 °C |
| 24.11. | 12,8 | 28,0 | 2,2 | −1 °C | 40 °C |
| 25.11. | 10,4 | 22,6 | 2,2 | −1 °C | 41 °C |
| 26.11. | 14,7 | 30,7 | 2,1 | 0 °C | 47,5 °C |
| 27.11. | 8,8 | 16,1 | 1,8 | 1 °C | 49 °C |

Am 28.11. gegen 08:30: außen −2,7 °C, Vorlauf 54,5 °C, Offset zuletzt +3 K, nahe am Deckel 55 °C.

Zwei Läufe unter 10 Minuten (ein Abbruch, ein Offset-Wechsel). Viele kurze Pausen hingen an Warmwasser oder Abtauen.

## 2026-11-30 — Idle nicht mehr unter dem laufenden Verdichter

Mehrere Läufe von 12–22 Minuten endeten innerhalb einer Minute, weil der Offset auf −5 K ging, während noch geheizt wurde. Rückzug auf Idle erst nach **20 min** ohne Bedarf **und** Verdichter aus, nicht während Abtauen. Vorher 10 min.

## 2026-12-05 15:52 — niedrigere Basis bei Bedarf

`offset_with_demand` **0 → −3 K**. Die Cap sinkt damit von +3 K auf **0 K**. Idle bleibt −5 K. Basis-Vorlauf, Auslegung und Maximum bleiben 28 / 50 / 55 °C.

Beim Setzen kein Bedarf, Verdichter aus, Offset am Gerät blieb −5 K. Außen / gedämpft −2,5 / −1,8 °C. Soll-Vorlauf 35 °C, Ist-Vorlauf / Rücklauf 36,2 / 36,1 °C.

Beobachtung bis etwa 8. Dezember vorgesehen. Abbruch, wenn der Wohnraum bei offenem Ventil und Offset schon auf der Cap mehrere Stunden mehr als etwa 0,5 K unter Soll bleibt.

## 2026-12-06 Nacht — Takten ohne Bedarf

Außen −3,1 bis −3,7 °C. Fünf kurze Läufe, Ende immer bei 35–36 °C, nächster Start bei etwa 29 °C, Pause etwa eine Stunde. Zwei davon bei 11 % Ventilöffnung, unter der Schwelle, ohne Wirkung auf den Offset. Arbeitszahl der Kurzläufe 2,1–2,2. Ab 07:09 ein Lauf von 3 h 19 min bis 43,5 °C, Arbeitszahl 2,7.

Der eine Start bei 23,2 °C zwölf Minuten nach einem Ende bei 35,7 °C passt nicht zur normalen Abkühlung.

Schluss daraus: bei Frost ist −5 K schon der Anschlag. Eine noch tiefere Nachtabsenkung über denselben Offset gibt es nicht. Details und die Abkühlrechnung stehen in [smarte-thermostate.md](smarte-thermostate.md).

## 2026-12-07 früh — welche Solls erreicht werden

Seit dem 5. Dezember 15:52, niedrige Basis.

Räume mit Soll 17–21 °C erreichen den Soll im Heizbetrieb oder liegen darüber, ohne zu heizen. Der Wohnraum hält 20,5 °C. Am 6. Dezember ab 17:57 Soll 21,5 °C: von 20,4 auf 20,9 °C bis 22:08, dann Nachtabsenkung auf 19 °C. Der Offset stand bis 21:05 auf −3 K (Soll-Vorlauf 39 °C), erst danach auf der Cap 0 K bei 45 °C Soll-Vorlauf. In dieser Stunde blieb der Raum bei 20,9 °C.

Ein weiterer Raum mit Soll 22 °C kam am Abend bis 21,4 °C. Am nächsten Morgen erreichte derselbe Raum einen Soll von 21 °C und lief darüber. Das Bad erreichte 21,5 °C am Morgen des 6. Dezember.

Die Abbruchlinie „mehrere Stunden über 0,5 K unter Soll bei schon offener Cap“ war nur eine Stunde lang erfüllt, dann senkte der Zeitplan den Soll selbst.

## 2026-12-07 etwa 08:07 — zweite Basis für Solls über 21 °C

Zusätzlicher Helfer für die hohe Basis, **−1 K**, Cap damit **+2 K**. Binärsensor: Ventil mindestens 20 % und Soll dieses Raums über 21 °C.

Anheben nach 2 Minuten, auch während eines Laufs. Zurück auf die niedrige Basis erst, wenn der hohe Soll aus ist und der Verdichter aus ist. Idle −5 K unverändert, weiter nur ohne Bedarf, nach 20 Minuten und bei ausgeschaltetem Verdichter.

Zum Zeitpunkt des Einbaus war der Sensor an: Wohnraum-Soll 21,5 °C und ein weiterer Raum-Soll 22 °C, Ventile offen, Offset am Gerät noch 0 K, Soll-Vorlauf 45 °C, Ist-Vorlauf 39 °C, außen −2,7 °C.

## 2026-12-08 ~09:55 — Idle-Abnehmer Wohnzimmer

Neue Automation: bei Heizen ohne Tado-Bedarf öffnet `tado.set_climate_timer` für 1 h das Wohnzimmer (Soll Ist+0,5 K, mind. 20 °C). Guards wie in [smarte-thermostate.md](smarte-thermostate.md). Kurztest mit 3 min Timer zuvor: Overlay mit `termination: TIMER`, danach Rückkehr zum Zeitplan in der Tado-App (HA-Overlay-Sensor kann wegen Cloud-Lag noch kurz `on` zeigen).

## 2026-12-09 ~07:08 — Wohnzimmer +1 K bei Fremdbedarf

Template `tado_fremdbedarf_ohne_wohnzimmer` (Nicht-WZ-heating > 0 %). Boost-Automation: nach 2 min Snapshot + `set_climate_timer` Soll+1 K / 1 h. Restore-Automation bei Overlay-Ende: nur wenn vorher Overlay und Zeitplan ≠ Snapshot — dann `MANUAL` bzw. `NEXT_TIME_BLOCK`. Details in [smarte-thermostate.md](smarte-thermostate.md).

## 2026-12-12 — Wohnzimmer-Puffer (Idle / Kleinraum / WZ zu)

Idle-Abnehmer und Fremd-Boost zusammengeführt: bei Heizen ohne ausreichenden Abnehmer öffnet der Puffer das Wohnzimmer per `tado.set_climate_timer` (**75 min**) auf **Zeitplan-Soll + Delta** (1,0 → 1,5 K). Offset-Floor = `offset_with_demand`. Restore wie zuvor, Flag `living_buffer_active`.

Erste Fassung nutzte `max(Soll,Ist)+delta` und ratchete bis `max_temp` (25 °C) — unerwünscht. Korrigiert auf **Snapshot S0 + delta**, Comfort-**Cap 22 °C**.

## 2026-12-13 — Offset-Nachzug + Basis 0 K

Begleit-Automation: Puffer aktiv und Ist-VL ≥ Soll-VL + 2 K für **45 s** → Offset anheben, Soll ≈ Ist − 1 K, Cap Basis + 5. Debounce vorher 2 min war zu lang für ~20‑Minuten-Läufe.

Nachmittag: niedrige Bedarf-Basis **−3 → 0 K** (Cap +3 K). Idle −5 K und hohe Basis −1 K unverändert. Cap22 + 45 s live. Kurzläufe am Vormittag noch oft ~20 min — Nachzug greift nur, wenn VL-nahe lange genug hält.

## 2026-12-17 — acht Starts, Heiß-Idle und Doppelstarts

Außen nachts ~0 bis −1,4 °C. Acht Protokoll-Läufe (Median ~36 min). Muster: Idle-Start 02:32 bei noch ~47 °C Vorlauf (Offset nach vorherigem Nachzug noch hoch); Kurzläufe 04:26/05:01 und 16:28/17:34 mit hohem Start-VL. Puffer oft aktiv, Offset-Bump und Nachzug wechselten 0↔2↔5.

## 2026-12-18 ~11:35 — Anti-Kurzzyklus live

Offset-Reset bei Heizungsende (Basis/Idle + Stamp `heizung_letzter_stopp`). Bump während Heizen nur anheben; Ist+2 bei Heizen aus erst nach Min-Pause (**45 min**). Nachzug-Debounce **20 s**. Puffer-Debounce **1 min**, Eskalation ab **5 min**. `hppumpmode` bleibt auto.
