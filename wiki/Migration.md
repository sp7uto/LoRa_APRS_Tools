# Migracja / Migration

PL: Faza 1: skopiowanie narzędzi i testów do Tools. Faza 2: aktywacja Pages, publikacja firmware i Wiki, weryfikacja publicznych adresów. Faza 3: przekierowania starych adresów, aktualizacja obu Wiki, usunięcie zdublowanych centralnych workflow. Nie kasować starej infrastruktury przed potwierdzeniem nowej. Zachować własne CI firmware i historię commitów. Nie modyfikować oryginalnego firmware CA2RXU.

EN: Phase 1 copy tools/tests. Phase 2 activate Pages/Wiki, publish and verify catalog and public URLs. Phase 3 redirect old addresses, update both Wikis and remove duplicate central workflows. Retain old infrastructure until new tools verified. Keep firmware-specific CI and Git history; do not modify upstream firmware.

## Potwierdzenie / Verification

Tools CI [46215129166](https://github.com/sp7uto/LoRa_APRS_Tools/actions/runs/46215129166): 16/16 packages and atomic catalog publication, generator and installer tests passed. Pages and Wiki deployment succeeded. Physical flash testing pending. Legacy Pages redirects depend on each project's Pages deployment; legacy asset history is retained for rollback.

### Import według wybranego urządzenia / Import routing

PL: Najpierw wybierz Tracker / TNC albo iGate / Digipeater, następnie docelowy firmware. Wczytaj istniejący JSON. Import korzysta z walidatora wybranego urządzenia, nie z nazwy pliku ani przycisku; błędny typ jest odrzucany w aktywnym panelu. Wybrany SP7UTO pozostaje aktywny po wczytaniu trzech profili CA2RXU; wybierz brakujący profil, kliknij Dodaj profil, sprawdź i eksportuj. Oryginał pozostaje bez zmian.

EN: Choose the device and target firmware first, then import existing JSON. Import uses the selected device's validator, not filename or button; mismatched type is rejected in the active panel. SP7UTO remains selected when importing a three-slot CA2RXU backup; append a profile, validate and export. Original remains unchanged.

PL: Podczas dodawania czwartego profilu generator kopiuje pierwszy niepusty komentarz APRS z istniejących profili, bez modyfikowania jego treści. Jeśli wszystkie komentarze są puste, nowy pozostaje pusty. Etykieta profilu kolejowego to `POCIAG` (ASCII); dotyczy także nowych konfiguracji. Pozostałe trzy profile nie są zmieniane. Komentarz i etykietę można następnie edytować.

EN: When appending the fourth profile, the generator copies the first non-empty APRS comment from the existing profiles verbatim. If all comments are empty, the new comment remains empty. The train profile label is `POCIAG` (ASCII), including new configurations. The three existing profiles remain unchanged. The comment and label can then be edited.

### Domyślny profil radiowy / Startup LoRa profile

PL: W sekcji kontroli RF dla SP7UTO wybierz Ostatnio używany (0), EU (1), PL (2), UK (3) lub US (4). Lista wyświetla rzeczywiste częstotliwości slotów z konfiguracji. `other.startupLoRaProfile` nie zmienia parametrów RF ani profili APRS. Stały wybór jest stosowany przy każdym restarcie; ręczna zmiana PRG działa do restartu. Brak pola w starszym JSON oznacza 0. Oryginalne CA2RXU nie obsługuje tego pola.

EN: SP7UTO RF overview offers Last used (0), EU (1), PL (2), UK (3), US (4), showing actual configured slot frequencies. `other.startupLoRaProfile` changes neither RF parameters nor APRS profiles. Fixed choice applies at every boot; manual PRG switching remains available until reboot. Missing legacy field means 0. Original CA2RXU does not support this field.

### Profile RF iGate / iGate RF profiles (SP7UTO)

PL: Cztery sloty EU, PL, UK i CUSTOM z osobnymi RX/TX, edytowalnymi nazwami i domyślnym wyborem. Wczytaj starszą kopię i użyj migracji SP7UTO lub przycisku Utwórz 4 profile RF: dotychczasowe RX/TX zostaną zachowane w aktywnym CUSTOM. Wybierz slot w sekcji LoRa, edytuj jego parametry i etykietę, a na końcu pozostaw wybrany profil startowy. Generator synchronizuje aktywne `lora` z `rfProfiles.selected` (1–4) i `profiles`. RX/TX enable oraz CAD są globalne, nie zmieniają się od samego wyboru slotu. Niespójny bank blokuje eksport. Oryginalne CA2RXU nie obsługuje banku. Zweryfikuj pasmo, moc, zgodność sprzętu i pozwolenie.

EN: Four named slots EU, PL, UK, CUSTOM with separate RX/TX. Migration or Initialize 4 RF profiles captures the existing active RX/TX in CUSTOM. Edit selected slot in LoRa, leave desired startup slot selected. Generator synchronizes active `lora` with `rfProfiles.selected` (1–4) and `profiles`. RX/TX enables and CAD remain global. Inconsistent banks block export; original CA2RXU does not support the bank. Verify band, power, hardware and authorization.
