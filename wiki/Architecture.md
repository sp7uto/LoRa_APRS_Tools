# Architektura / Architecture

PL: Tools jest jedynym docelowym źródłem kodu generatora i programatora. Firmware pozostaje w repozytoriach iGate i Tracker, z własnymi testami. Tools pobiera przypięte commity gałęzi rozwojowych; nie zmienia ich. GitHub Pages publikuje main/docs, a web-installer-assets zawiera wyłącznie wygenerowane obrazy i katalog. Bez tokenów między repozytoriami: publiczny odczyt źródeł, zapis tylko we własnym repozytorium.

EN: Tools is the sole canonical home of the generator and installer. Firmware projects retain their own sources and CI. Tools resolves pinned development commits, without modifying firmware repos. Pages serves main/docs; web-installer-assets contains generated packages and catalog only. No cross-repo write tokens required.

[iGate](https://github.com/sp7uto/LoRa_APRS_iGate) · [Tracker](https://github.com/sp7uto/LoRa_APRS_Tracker)
