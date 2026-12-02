# LoRa APRS Tools — SP7UTO Edition

**Shared tools for the CA2RXU-derived iGate and Tracker forks · GPL-3.0**

[Configuration Generator](https://sp7uto.github.io/LoRa_APRS_Tools/config-generator/) · [Web Installer](https://sp7uto.github.io/LoRa_APRS_Tools/web-installer/) · [Tools Wiki](https://github.com/sp7uto/LoRa_APRS_Tools/wiki) · [Build status](https://github.com/sp7uto/LoRa_APRS_Tools/actions)

## Polski

To niezależne repozytorium jest docelowym miejscem wspólnych narzędzi. Nie przechowuje kodu firmware. iGate i Tracker zachowują własne repozytoria, testy i Wiki.

- Generator konfiguracji JSON: oryginalne CA2RXU i eksperymentalne forki SP7UTO, import i migracja, lokalna walidacja.
- Programator USB: 16 środowisk, dokładny model i wariant, kontrola obrazu SHA-256, wymagane potwierdzenie kopii zapasowej.
- Centralny workflow: odczyt konkretnych commitów obu gałęzi rozwojowych, kompilacja i kontrola rzeczywistej tablicy partycji, publikacja kompletu sprawdzonych obrazów na osobnej gałęzi web-installer-assets. Błąd jednego targetu zachowuje poprzedni katalog.
- GitHub Pages: main /docs. Wdrożenie Pages i publikację Wiki potwierdzają przebiegi Actions. Testy sprzętowe są nadal otwarte.

Pełne flashowanie może skasować całą pamięć. Nie używaj obrazu eksperymentalnego na jedynym działającym urządzeniu bez dwóch zgodnych kopii całego flash i kopii JSON. SHA-256 to kontrola integralności, nie podpis cyfrowy ani test sprzętowy.

## English

Independent canonical home for shared tooling, not firmware source. iGate and Tracker retain their separate firmware repositories, CI and Wikis. JSON generator supports original CA2RXU and experimental SP7UTO configurations with explicit schema migration. Web Installer covers 16 build targets, exact board selection, SHA-256 and backup confirmation. Central CI resolves pinned source commits, checks actual compiled partition tables, publishes the complete set on web-installer-assets. A failed board build preserves the previous catalog. Pages uses main /docs; Pages deployment and Wiki publication have succeeded. Board validation remains open.

Factory installation may erase all flash. Verify two matching full flash backups and JSON before use. SHA-256 is integrity checking, not a signature or hardware certification.

## Projects / Projekty

- [LoRa APRS iGate](https://github.com/sp7uto/LoRa_APRS_iGate/tree/feature/wifi-network-management) · [Wiki](https://github.com/sp7uto/LoRa_APRS_iGate/wiki)
- [LoRa APRS Tracker](https://github.com/sp7uto/LoRa_APRS_Tracker/tree/feature/tracker-enhancements) · [Wiki](https://github.com/sp7uto/LoRa_APRS_Tracker/wiki)
- [Upstream iGate](https://github.com/richonguzman/LoRa_APRS_iGate) · [Upstream Tracker](https://github.com/richonguzman/LoRa_APRS_Tracker)

## Provenance / Pochodzenie

Migrated without firmware modifications from iGate development commit [a533806](https://github.com/sp7uto/LoRa_APRS_iGate/commit/a5338069851323ab13d32200331b51cab86c318c). Credit: Ricardo Guzmán CA2RXU, SP7UTO, ESP Web Tools (ESPHome/Open Home Foundation), SQ2CPA and SP2ATJ for acknowledged APRS contributions. See upstream licenses and attribution in source.
