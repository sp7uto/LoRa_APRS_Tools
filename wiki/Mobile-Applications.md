# Aplikacje mobilne / Mobile applications

| Urządzenie / Device | Transport | Co sprawdzić / What to check |
|---|---|---|
| Tracker / TNC | Bluetooth KISS | PL: W aplikacji wybierz transport zgodny z urządzeniem (BLE lub Bluetooth Classic, jeśli płytka go obsługuje). Zapisz osobno echo własnego beacona i odbiór z radia. EN: Match the transport to the board. Record local beacon echo separately from RF reception. |
| iGate | TCP KISS | PL: Wybierz serwer TCP i protokół KISS, odczytaj adres bramki i port z lokalnej konfiguracji. Sprawdź najpierw odbiór w zaufanej sieci. EN: Select TCP server and KISS, use the address and port for the configured gateway, and start with reception on the trusted network. |

PL: Zamknięcie aplikacji można sprawdzić bez zmiany profilu radiowego. Zanotuj godzinę rozłączenia, ustawienia beacona i znak z SSID. Dowodem pracy autonomicznej jest nowa ramka w logu lokalnego odbiornika iGate po rozłączeniu. Opcja Accept own frames dotyczy przekazywania własnych ramek do telefonu. [Próba terenowa Trackera](https://github.com/sp7uto/LoRa_APRS_Tracker/wiki/Testing).

EN: Keep the radio profile fixed when closing the mobile app. Record the disconnect time, beacon settings and source including SSID. A new local iGate RF reception after disconnect verifies autonomous beaconing. Accept own frames controls forwarding the station's own frames to the phone. [Tracker field procedure](https://github.com/sp7uto/LoRa_APRS_Tracker/wiki/Testing).
