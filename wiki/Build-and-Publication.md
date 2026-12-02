# Kompilacja i publikacja / Build and publication

[Actions](https://github.com/sp7uto/LoRa_APRS_Tools/actions/workflows/shared-web-installer.yml)

PL: Ręczne uruchomienie z main, automatycznie po zmianach narzędzi oraz w poniedziałek 03:23 UTC. Workflow ustala konkretne commity obu repozytoriów, uruchamia testy generatora i instalatora, kompiluje 16 wariantów niezależnie, sprawdza tablice partycji i SHA-256. Publikacja wymaga powodzenia całej macierzy i obecności paczki dla każdego zadeklarowanego targetu. Błąd jednego z nich pozostawia poprzedni katalog. Po publikacji workflow odczytuje pliki factory i OTA według niezmiennego commitu i sprawdza ich SHA-256. Sprawdź numer uruchomienia i commit każdego obrazu. Testy przeglądarkowe są symulowane, bez USB.

EN: Manual main dispatch, automatic tooling changes and Mondays 03:23 UTC. Resolve source commits, test generator/installer, build 16 targets independently, validate partition tables and SHA-256, publish only when the full matrix succeeds and every declared target has a package. A single failure retains the previous catalog. After publication the workflow reads both factory and OTA files at the immutable commit and verifies their SHA-256 values. Check run and source commit. Browser tests mock USB component; no physical flashing.

PL: Pull request do main uruchamia kontrole generatora, układu flash i przeglądarki. Kompilacja obrazów i publikacja następują w osobnym przebiegu po scaleniu zmian objętych filtrem ścieżek. [Zmiana polityki publikacji](https://github.com/sp7uto/LoRa_APRS_Tools/pull/2).

EN: Pull requests to main run generator, layout and browser checks. A separate workflow run builds and publishes after qualifying paths are merged. [Publication policy change](https://github.com/sp7uto/LoRa_APRS_Tools/pull/2).
