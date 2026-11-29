# Configuration Generator / Generator konfiguracji

[Launch / Uruchom](https://sp7uto.github.io/LoRa_APRS_Tools/config-generator/)

PL: Wybierz iGate lub Tracker, CA2RXU albo SP7UTO. Importuj kopię JSON, przeprowadź jawną migrację, sprawdź różnice i parametry RF, eksportuj nowy plik. Tracker CA2RXU ma trzy profile, SP7UTO cztery. Nie usuwamy czwartego automatycznie przy zmianie na oryginał. iGate nie usuwa automatycznie pól forka. Generator działa lokalnie, nie instaluje firmware; pliki zawierają hasła jawnie. Szczegóły schematów: [iGate](https://github.com/sp7uto/LoRa_APRS_iGate/wiki/Configuration-Generator), [Tracker](https://github.com/sp7uto/LoRa_APRS_Tracker/wiki/Configuration-Generator).

EN: Select iGate or Tracker and CA2RXU or SP7UTO. Import JSON, explicitly migrate, review changes and RF, export a new file. Tracker has three original or four fork beacon slots; down-migration never silently drops the fourth. iGate fork fields are not silently deleted. Local generator does not flash devices; exported passwords are plaintext. See project-specific schema manuals linked above.
