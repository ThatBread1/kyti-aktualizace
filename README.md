# Kyti – aktualizace

Veřejné místo, odkud si **Kyti TV** a **Kyti launcher** stahují nové verze
(Nastavení → Aktualizace). Zdrojový kód tu není, jen hotové podepsané APK.

| Soubor | Aplikace |
|---|---|
| `kyti-tv.json` + `kyti-tv/` | Kyti TV (`cz.kinodoma.app`) |
| `kyti-home.json` + `kyti-home/` | Kyti launcher (`com.gathin.tvhome`) |

Každý `.json` obsahuje `versionCode`, `versionName`, `url`, `sha256`, `size` a `notes`.
Aplikace nabídne aktualizaci, jen když je `versionCode` vyšší než nainstalovaná verze,
a nainstaluje ji, jen když sedí kontrolní součet `sha256`.
Nová verze se zveřejňuje skriptem `tools/publish-update.sh` v repu `kyti-tv`.
