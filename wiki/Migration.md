# Migracja / Migration

PL: Faza 1: skopiowanie narzędzi i testów do Tools. Faza 2: aktywacja Pages, publikacja firmware i Wiki, weryfikacja publicznych adresów. Faza 3: przekierowania starych adresów, aktualizacja obu Wiki, usunięcie zdublowanych centralnych workflow. Nie kasować starej infrastruktury przed potwierdzeniem nowej. Zachować własne CI firmware i historię commitów. Nie modyfikować oryginalnego firmware CA2RXU.

EN: Phase 1 copy tools/tests. Phase 2 activate Pages/Wiki, publish and verify catalog and public URLs. Phase 3 redirect old addresses, update both Wikis and remove duplicate central workflows. Retain old infrastructure until new tools verified. Keep firmware-specific CI and Git history; do not modify upstream firmware.

## Potwierdzenie / Verification

Tools CI [46215129166](https://github.com/sp7uto/LoRa_APRS_Tools/actions/runs/46215129166): 16/16 packages and atomic catalog publication, generator and installer tests passed. Pages and Wiki deployment succeeded. Physical flash testing pending. Legacy Pages redirects depend on each project's Pages deployment; legacy asset history is retained for rollback.
