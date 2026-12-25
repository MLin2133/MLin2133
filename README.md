# Hallo, ich bin Martin 👋 – Willkommen bei *Circuit Boards & Grain*!

Ich entwickle DIY-Projekte an der Schnittstelle von **Elektronik, Mikrocontroller-Programmierung, Holzhandwerk und 3D-Druck**. Hier findest du die kompletten Quellcodes, Schaltpläne und parametrischen 3D-Druckdateien zu meinen Projekten aus der Werkstatt.

[![YouTube](https://img.shields.io/badge/YouTube-@MartinMakesTech-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@MartinMakesTech)

[![Instagram](https://img.shields.io/badge/Instagram-%40martinmakestech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/martinmakestech)

[![WhatsApp Kanal](https://shields.io + /badge/WhatsApp%20Kanal-martinmakestech-25D366?style=for-the-badge&logo=whatsapp&logoColor=white))]([WA_LINK](https://www.whatsapp.com/channel/0029VbEeumL4yltVwTXUKV2h))

[![GitHub Sponsors – Kaffee spendieren](https://img.shields.io/badge/GitHub%20Sponsors-Kaffee%20spendieren-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/MartinMakesTech)

---

## 🛠️ Was ich mache

* **💻 Programmierung & Steuerungstechnik:** Autarke ESP8266- & ESP32-Steuerungen (mit lokalem Web-Dashboard, OLED-Menü, Drehgeber, OTA-Updates & ntfy-Push), ATmega-Mikrocontroller sowie Kleinsteuerungen (Siemens LOGO! 0BA7) inklusive Frequenzumrichter-Anbindung.
* **🔌 Elektronik & PCB-Design:** Vom Schaltplan bis zur selbst gefertigten oder bestückten Platine.
* **🪵 Holz trifft Technik:** Maßgefertigte Gehäuse, Halterungen und Designobjekte aus Holz.
* **📐 3D-Druck & OpenSCAD:** Parametrisch konstruierte Gehäuse (z. B. für DIN-Hutschienen oder kompakte Tischmodule) direkt aus dem 3D-Drucker.

---

## 🚀 Meine ESP8266 „Smart Pro“ Projekte

Alle Projekte folgen einem einheitlichen Bedienkonzept (**Wemos D1 Mini / ESP8266**, **1,3" SH1106 OLED**, **KY-040 Drehencoder**, **WS2812B Status-LED**, **Piezo-Buzzer**, **Zero-Hardcode Browser-Setup**, **JSON-Backup** und **Browser-OTA**):

| Projekt | Kurzbeschreibung | Schnittstellen & Features |
| :--- | :--- | :--- |
| **[⚡ Circuit Boards & Grain – Web-Flasher](https://martinmakestech.github.io/Smart-Pro-Flasher/)** | Browserbasierter 1-Klick-USB-Flasher für alle ESP8266 „Smart Pro“ Projekte | ESP Web Tools (WebSerial), kein Code-Edit nötig, direktes Flashen im Browser (Chrome / Edge / Brave) |
| **[⛽ Smarter Tankpreis-Monitor Pro](https://github.com/martinmakestech/Smarter-Tankpreis-Monitor)** | Live-Spritpreisvergleich (E5, E10, Diesel) für 4 Favoriten-Tankstellen mit Spar-Checks | Tankerkönig-API, 24h-Preiskurve, Wochentags-Analyse, Tank-Buchführung, `ntfy` |
| **[⚡ Smarter Strompreis-Monitor Pro](https://github.com/martinmakestech/Smarter-Strompreis-Monitor)** | Börsenstrompreis-Monitor mit echter Endpreisberechnung (`ct/kWh`) & Bestzeit-Rechner | aWATTar-API, 1h–4h Verbrauchsplaner, 30-Tage-Schnitt, Preisspitzen-Alarm, `ntfy` |
| **[📈 Smarter Aktien-Monitor Pro](https://github.com/martinmakestech/Smarter-Aktienkurs-Monitor)** | Autarker Börsen- und Depot-Ticker für 3 Watchlist-Aktien mit Kauf-/Verkaufs-Alarmen | Yahoo Finance (ohne Key) & Finnhub, 24h-Chart, Depot-Buchführung, `ntfy` |
| **[🕰️ Smarte Fallblattuhr Pro (12V)](https://github.com/martinmakestech/Smarte-Fallblattuhr)** | Smarte Mutteruhr für historische 12V-Fallblatt-Nebenuhren (Siemens, Bodet, Pragotron) | Polwechselnde H-Brücke (`DRV8871`/`L298N`), NTP-Sync, Schnellvorlauf, Nachtruhe, OpenSCAD-Gehäuse |
| **[🔔 Smarte Türklingel Pro](https://github.com/martinmakestech/Smarte-Tuerklingel)** | Lokale Türklingel-Erweiterung mit Telefonrundruf und internem/externem Gong | FRITZ!Box TR-064 (HTTP-Digest), 5 Melodien, 5V-Relais, Klingel-Protokoll, 4-TE Hutschienen-Gehäuse |
| **[🐷 Smarte Spardose Pro](https://github.com/martinmakestech/Smarte-Spardose)** | Autarke Spardose mit elektronischem Münzprüfer, 3 Spar-Töpfen, Servo-PIN-Schloss & Ultraschall-Füllstand | `CH-926` Münzprüfer, `SG90` Servo, `HC-SR04`, 6-Monats-Chart, Wechselgeld-Rechner, `ntfy` |

---

## ⚡ 1-Klick-Installation im Browser (ohne Code-Änderung)

Alle meine Projekte sind als **fertige Plug-and-Play-Lösungen** konzipiert – der Quellcode muss (und soll) für die Nutzung **nicht** verändert werden. Sämtliche Einstellungen (WLAN, API-Keys, Passwörter, Grenzwerte und `ntfy`-Push-Kanäle) werden nach dem Flashen bequem über den Einrichtungs-Assistenten im Browser vorgenommen.

👉 **[Circuit Boards & Grain – Web-Flasher öffnen](https://martinmakestech.github.io/Smart-Pro-Flasher/)**

1. Öffne den Web-Flasher mit **Google Chrome**, **Microsoft Edge** oder **Brave**.
2. Wähle dein Projekt aus dem Dropdown-Menü und klicke auf **„Firmware jetzt per USB flashen“**.
3. Wähle den USB-Port deines Wemos D1 Mini aus – fertig!

*(Hinweis: Spätere Firmware-Updates lassen sich anschließend noch einfacher direkt im Web-Dashboard des jeweiligen Geräts unter **Einstellungen → Firmware-Update** kabellos einspielen.)*

---

## 🏠 Aus der Werkstatt direkt in den Alltag

Alle hier veröffentlichten Projekte sind keine reinen Schreibtisch-Prototypen, sondern laufen **bei mir selbst täglich im produktiven Einsatz**. Vom morgendlichen Blick auf den Strom- und Tankpreis über die Fallblattuhr an der Wand bis zur smarten Türklingel und Spardose – jedes Gerät wird im Alltag ausgiebig getestet, verfeinert und kontinuierlich weiterentwickelt. Was ich hier teile, ist genau der Stand, auf den ich mich zu Hause selbst verlasse.

---

## 🧪 Beta-Test – Fast fertige Projekte (Early Access)

Hier findest du Projekte, die bereits **funktionsfähig aufgebaut sind und aktiv getestet werden**, sich aber noch in der letzten Feinschliff-Phase befinden:

> **⚠️ Wichtiger Hinweis zu Beta-Projekten:**  
> Der Code, die Schaltpläne und die 3D-Druckdateien in diesem Bereich sind noch nicht final abgeschlossen und **können noch Fehler, unvollständige Anleitungen oder kleinere Hardware-Anpassungen enthalten**. Der Nachbau und Test erfolgen ausdrücklich auf eigene Gefahr – Feedback, Fehlermeldungen oder Verbesserungsvorschläge über GitHub Issues sind aber jederzeit herzlich willkommen!

| Projekt | Status / Basis | Geplanter Feinschliff & Hinweise |
| :--- | :--- | :--- |
| **[☎️ Smartes Wählscheiben-Telefon Pro](https://github.com/martinmakestech/Smartes-Waehlscheiben-Telefon)** | ESP8266, DIY-DTMF, Glocke & Anruferkennung | Hardware-Integration & Langzeittest an der FRITZ!Box laufen |

---

## 🔜 Coming Soon – Aktuell in der Werkstatt

Diese Projekte befinden sich aktuell im Aufbau (Code, Schaltpläne, Holzgehäuse & OpenSCAD-Designs) und folgen demnächst:

| Projekt | Geplante Umsetzung | Geplante Features & Technik |
| :--- | :--- | :--- |
| **📡 Smarter Morsecode-Sender & -Empfänger Pro** | ESP8266 / ESP32 Funk- & Trainingsstation | Live-Morse-Decoder (WpM), Text-zu-Morse-Sender (Audio, LED & WLAN), interaktiver Morse-Trainer |
| **🔊 DIY Echo Dot Gen 3 (Holz-Edition)** | Echtholz-Gehäuse & OpenSCAD-Innenrahmen | Akustisch optimierter Holz-Umbau für den Echo Dot 3 mit passgenauer 3D-Druck-Halterung für Platine, Tasten & LED-Ring |
| **[🌦️ Smarte Wetterstation Pro](https://github.com/martinmakestech/Smarte-Wetterstation)** | Innen-/Außensensor & Web-Dashboard | BME280-Klimadaten, 24h-Temperatur- & Luftdruckkurve, Taupunkt-/Lüftungstipps, Frostwarnung via `ntfy` |
| **[🔋 DIY Smart Battery Li-Ion Tester](https://github.com/martinmakestech/Smart_Battery_Li-Ion_Tester)** | ATmega328PB, EasyEDA-PCB & OLED | Hardware- & Platinentest laufen (Gerber-Dateien, Kalibrierung & Langzeittest) |
| **🏊 Smarte Pool-Steuerung (Siemens LOGO! 0BA7)** | Siemens, LOGO! 0BA7 + TD & Frequenzumrichter | 0–10V Drehzahlregelung der 3-Phasen-Pumpe per FU (Hand-Poti & Rampe), Solar-Differenzregelung (PT100 Dach & Pool) mit 12V-Motorventil, 0–10V Kesseldrucksensor, Wassermangel-Schutz, Winter- & Spülbetrieb, UVC-Lampe mit Betriebsstundenzähler sowie Poolbeleuchtung |

---

## 🙌 Community, Fragen & Show & Tell

Du hast eines meiner Projekte nachgebaut, eine eigene Gehäuse-Variante gedruckt oder eine technische Frage zum Aufbau? 

Im zentralen **[GitHub Discussions Bereich](https://github.com/MartinMakesTech/.github/discussions) "GitHub Discussions – Circuit Boards & Grain"** kannst du dich direkt mit mir und anderen Bastlern austauschen:

* **🙌 Show & Tell:** Zeige Fotos oder kurze Clips deiner fertig gebauten Spardose, Fallblattuhr, deines Wählscheibentelefons oder deines eigenen Setups!
* **🙏 Q&A (Fragen & Hilfe):** Stelle allgemeine Fragen zu Bauteilen, Netzteilen oder dem 3D-Druck.
* **🐞 Fehler & 💡 Ideen:** Für konkrete Bugs oder Funktionswünsche nutze bitte direkt den Reiter **Issues** im jeweiligen Projekt-Repository.

---

## ☕ Unterstützung & ⚠️ Hinweis

* **Freiwillige Unterstützung:** Wenn dir eines meiner Projekte weitergeholfen hat und du meine Arbeit freiwillig mit einem Kaffee oder etwas Filament unterstützen möchtest, freue ich mich sehr über eine kleine Spende über **[GitHub Sponsors](https://github.com/sponsors/martinmakestech)**.
* **Haftungsausschluss:** Alle hier bereitgestellten Quellcodes, Schaltpläne und 3D-Druckdateien sind Open-Source-Bastelprojekte. Der Nachbau und Betrieb erfolgen grundsätzlich auf eigene Gefahr – bitte beachte insbesondere bei Arbeiten an Klingeltrafos oder 24V-/230V-Anlagen die geltenden Sicherheitsvorschriften und Details in den jeweiligen Projekt-Repositories.
