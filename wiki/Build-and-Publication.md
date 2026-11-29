# Kompilacja i publikacja / Build and publication

[Actions](https://github.com/sp7uto/LoRa_APRS_Tools/actions/workflows/shared-web-installer.yml)

PL: Ręczne uruchomienie z main, automatycznie po zmianach narzędzi oraz w poniedziałek 03:23 UTC. Workflow ustala konkretne commity obu repozytoriów, uruchamia testy generatora i instalatora, kompiluje 16 wariantów niezależnie, sprawdza tablice partycji i SHA-256. Publikacja atomowa tylko poprawnych pakietów. Jeśli nie ma żadnych, poprzedni katalog nie jest usuwany. Sprawdź numer uruchomienia i commit każdego obrazu. Testy przeglądarkowe są symulowane, bez USB.

EN: Manual main dispatch, automatic tooling changes and Mondays 03:23 UTC. Resolve source commits, test generator/installer, build 16 targets independently, validate partition tables and SHA-256, publish successful packages atomically. If none pass, previous catalog remains. Check run and source commit. Browser tests mock USB component; no physical flashing.
