# V200KW2/KW1 <--- Ist das das richtige Gerät? ...

| Abfrage (J/N) | Kategorie  | Adresse | Value Factor | Bytes |
|---------------|------------|---------|--------------|-------|
| JA | Gerätekennung | 0x00F8 | 2098 | 2
| JA | Aussentemperatur (Sensor 1) | 0x0800 | / 10 | 2
| JA | Kesseltemperatur (Sensor 3) | 0x0802 | / 10 | 2
| JA | Speichertemperatur (Sensor 5) | 0x0804 | / 10 | 2
| | Abgastemperatur (Sensor 15) | 0x0808 | / 10 | 2
| | Rücklauftemperatur (17A) | 0x080A | / 10 | 2
| | Vorlauftemperatur (17B) | 0x080C | / 10 | 2
| | Aussentemperatur Tiefpass | 0x5525 | / 10 | 2
| | Aussentemperatur gedämpft | 0x5527 | / 10 | 2
| | Vorlauftemperatur M2 | 0x3900 | / 10 | 2
| | Rücklauftemperatur M2 | 0x3902 | / 10 | 2
| | Kesseltemperatur | 0xA309 | / 10 | 2
| | Kesseltemperatur Tiefpass | 0x0810 | / 10 | 2
| | Speichertemperatur Tiefpass | 0x0812 | / 10 | 2
| | Speichertemperatur 2 Tiefpass | 0x0814 | / 10 | 2
| | Abgastemperatur Tiefpass | 0x0816 | / 10 | 2
| | Rücklauftemperatur (17A) Tiefpass | 0x0818 | / 10 | 2
| | Rück/Vorlauftemperatur (17B) Tiefpass | 0x081A | / 10 | 2
| | Raumtemperatur A1M1 Tiefpass | 0x0896 | / 10 | 2
| | Maximal erreichte Abgastemperatur | 0x089F | / 10 | 2
| | Vorlaufsolltemperatur A1M1 | 0x2544 | / 10 | 2
| | Kesselsolltemperatur | 0x555A | / 10 | 2
| | aktuelle Stufe (Brennerstatus) (17A) Tiefpass | 0x551E | 0..2 | 1
| | aktuelle Leistung (0..100%) | 0x55E3 | / 2 | 1
| | Brennerstörung | 0x0883 | 0..1 | 1
| | Zustand 1. Stufe | 0x0842 | 0..1 | 1
| | Zustand 2. Stufe | 0x0849 | 0..1 | 1
| | Oelverbrauch | 0x7574 | / 1000 | 4
| | Brennerstarts | 0x088A |  | 4
| | Betriebsstunden Stufe 1 | 0x08A7 | Sek | 4
| | Betriebsstunden Stufe 2 | 0x08AB | Sek | 4
| | Speicherladepumpe | 0x0845 | 0..1 | 1
| | Zirkulationspumpe | 0x0846 | 0..1 | 1
| | Mischerposition M1 (0..100%) | 0x254C | / 2 | 1
| | Heizkreispumpe A1M1 | 0x2906 | 0..1 | 1
| | Drosselklappenposition (0..100%) | 0x5555 | / 2 | 1
| | Sammelstörung | 0x0847 | 0..1 | 1
| | aktuelle Betriebsart A1M1 | 0x2500 | | 2
| | aktuelle Betriebsart M2 | 0x3500 | | 22
| | Anlagen Ist-Leistung | 0xA38F | 0..200 0..1 | 2
| | Kesselleistung | 0xA305 | 0..200 0..1 | 2
| | maximal erreichte Abgastemp. zurücksetzen | 0x08A1 | 0 | 2
| | Betriebsart | 0x2301 | | 1
| | Sparbetrieb | 0x2302 | 0..1 | 1
| | Partybetrieb | 0x2303 | 0..1 | 1
| | Heizkennlinie Niveau | 0x2304 | | 1
| | Heizkennlinie Neigung | 0x2305 | / 10 | 1
| | Raumtemperatur Soll | 0x2306 | 3..37 | 1
| | Red. Raumtemperatur Soll | 0x2307 | 3..37 | 1
| | Party Temperatur Soll| 0x2308 | 3..37 | 1
| | Betriebsart | 0x2501 | | 1
| | Timer Aufheizphase | 0x2502 | /10 | 4
| | Warmwasser Freigabe | 0x2508 | | 1
| | Heizkreispumpe | 0x250A | | 1
| | Raumaufschaltung | 0x250B | | 1
| | Raum Solltemperatur | 0x250C | / 10 | 2
| | Frostgefahr | 0x2510 | | 1