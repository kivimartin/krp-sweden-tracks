# Swedish kart tracks for Kart Racing Pro

47 Swedish kart circuits for [Kart Racing Pro](https://www.kartracing-pro.com), generated from open map data.

![All circuits in this release](overview.png)

**[Download from Releases](https://github.com/kivimartin/krp-sweden-tracks/releases)**

## Read this first

These are early builds, **not yet test-driven in the game**. They compile cleanly with PiBoSo's own tools and pass geometry checks, but a track may still fail to load or drive badly. Reports are welcome in [Issues](https://github.com/kivimartin/krp-sweden-tracks/issues).

Every track is at tier T1: the layout is real, the rest is assumed.

- Flat, with no elevation or banking.
- Width is assumed (8 m, or 6.5 m for short circuits) unless the map states it.
- Kerbs, start line, grid and pit positions are placed by rule.
- Driving direction is assumed clockwise unless the map states it.
- No groove or drying-line simulation.

## Install

1. Download `install.ps1` and the track zips you want into one folder.
2. Right-click the folder, open a terminal there and run:
   ```
   powershell -ExecutionPolicy Bypass -File install.ps1
   ```

The script has not been tested on Windows yet. By hand: unzip into `Documents\PiBoSo\Kart Racing Pro\mods\tracks\`, then copy `tracks/essay/stall.edf` out of the game's `tracks.pkz` (it is a ZIP file) into each track folder.

## Tracks

| Track | Place | Length | Direction | Width | File |
|---|---|---|---|---|---|
| Arnemossen kartbana | Arnemossen, Götene kommun | 466 m | assumed | assumed | `arnemossen-kartbana.zip` |
| Bergringen | Svenstavik, Bergs kommun | 938 m | assumed | assumed | `bergringen.zip` |
| Blåkulla Gokart | Laholm, Laholms kommun | 720 m | assumed | assumed | `blakulla-gokart.zip` |
| Bredviksbanan | Tösse, Åmåls kommun | 566 m | from map | assumed | `bredviksbanan.zip` |
| Bölse kartbana | Bölse, Falkenbergs kommun | 302 m | assumed | assumed | `bolse-kartbana.zip` |
| Enköping kartbana | Enköping, Enköpings kommun | 767 m | assumed | from map | `enkoping-kartbana.zip` |
| Fallet kartbana | Fallet, Kristinehamns kommun | 836 m | assumed | assumed | `fallet-kartbana.zip` |
| Furumon kartbana | Furumon, Skara kommun | 300 m | from map | assumed | `furumon-kartbana.zip` |
| Fäbodarna kartbana | Fäbodarna, Skellefteå kommun | 810 m | from map | assumed | `fabodarna-kartbana.zip` |
| Getterum kartbana | Getterum, Borgholms kommun | 364 m | assumed | assumed | `getterum-kartbana.zip` |
| Glabo Gokart & Paintball | Bocketorp, Borgholms kommun | 364 m | assumed | assumed | `glabo-gokart-paintball.zip` |
| Grängesberg västra kartbana | Grängesberg västra, Ludvika kommun | 638 m | assumed | assumed | `grangesberg-vastra-kartbana.zip` |
| Göteborgs Gokartcenter | Göteborg, Göteborgs Stad | 998 m | assumed | assumed | `goteborgs-gokartcenter.zip` |
| Hagaslätt Karting / Växjö Hyrkart | Hovmantorp, Lessebo kommun | 826 m | assumed | assumed | `hagaslatt-karting-vaxjo-hyrkart.zip` |
| Hällan kartbana | Hällan, Umeå kommun | 1210 m | assumed | assumed | `hallan-kartbana.zip` |
| Järfälla gokartbana | Villastaden, Järfälla kommun | 833 m | assumed | assumed | `jarfalla-gokartbana.zip` |
| Jönköping kartbana | Jönköping, Jönköpings kommun | 1002 m | assumed | assumed | `jonkoping-kartbana.zip` |
| Karlskrona kartbana | Karlskrona, Karlskrona kommun | 594 m | assumed | assumed | `karlskrona-kartbana.zip` |
| Kart Ring Klippan | Östra Ljungby, Klippans kommun | 993 m | from map | assumed | `kart-ring-klippan.zip` |
| Kiruna kartbana | Kiruna kommun | 1033 m | assumed | assumed | `kiruna-kartbana.zip` |
| Knösta kartbana | Knösta, Hudiksvalls kommun | 512 m | assumed | assumed | `knosta-kartbana.zip` |
| Koppslagårdarna kartbana | Koppslagårdarna, Borlänge kommun | 455 m | from map | from map | `koppslagardarna-kartbana.zip` |
| Lockarps gocartsbana | Oxie, Malmö kommun | 1207 m | assumed | assumed | `lockarps-gocartsbana.zip` |
| Lovsjö kartbana | Lovsjö, Jönköpings kommun | 714 m | assumed | assumed | `lovsjo-kartbana.zip` |
| Luleå kartbana | Luleå, Luleå kommun | 681 m | from map | assumed | `lulea-kartbana.zip` |
| Malsta kartbana | Malsta, Norrtälje kommun | 435 m | assumed | assumed | `malsta-kartbana.zip` |
| Mora hyrkart | Mora, Mora kommun | 832 m | assumed | assumed | `mora-hyrkart.zip` |
| Norra Stenarmen kartbana | Norra Stenarmen, Piteå kommun | 499 m | assumed | assumed | `norra-stenarmen-kartbana.zip` |
| Rättviks gokartbana | Rättvik, Rättviks kommun | 1212 m | assumed | assumed | `rattviks-gokartbana.zip` |
| Rörken | Jälla, Uppsala kommun | 1250 m | from map | assumed | `rorken.zip` |
| Skogstorps Motorarena | Kläckeberga, Kalmar kommun | 1157 m | assumed | assumed | `skogstorps-motorarena.zip` |
| Slammermoren kartbana | Slammermoren, Piteå kommun | 242 m | assumed | assumed | `slammermoren-kartbana.zip` |
| SMK Västerås Karting | Västerås, Västerås kommun | 813 m | assumed | assumed | `smk-vasteras-karting.zip` |
| Stackbo kartbana | Stackbo, Gävle kommun | 774 m | assumed | assumed | `stackbo-kartbana.zip` |
| Storfors kartbana | Storfors, Storfors kommun | 399 m | from map | assumed | `storfors-kartbana.zip` |
| Torparsvängen | Linköping, Linköpings kommun | 985 m | assumed | assumed | `torparsvangen.zip` |
| Trollringen | Lycksele kommun | 722 m | from map | assumed | `trollringen.zip` |
| Uddevalla kartbana | Uddevalla distrikt, Uddevalla kommun | 1097 m | assumed | assumed | `uddevalla-kartbana.zip` |
| Upplands Väsby kartbana | Upplands Väsby, Upplands Väsby kommun | 400 m | assumed | assumed | `upplands-vasby-kartbana.zip` |
| Varbergs Gokart | Trönninge, Varbergs kommun | 431 m | assumed | assumed | `varbergs-gokart.zip` |
| Vibble kartbana | Vibble, Gotlands kommun | 195 m | from map | assumed | `vibble-kartbana.zip` |
| Vuollerim Kartingring | Jokkmokks kommun | 1028 m | assumed | assumed | `vuollerim-kartingring.zip` |
| Västervik kartbana | Västervik, Västerviks kommun | 556 m | assumed | assumed | `vastervik-kartbana.zip` |
| Åsum ring | Kristianstad, Kristianstads kommun | 1249 m | from map | assumed | `asum-ring.zip` |
| Örebro kartbana | Örebro, Örebro kommun | 725 m | assumed | assumed | `orebro-kartbana.zip` |
| Örebro kartbana | Örebro, Örebro kommun | 295 m | assumed | assumed | `orebro-kartbana-orebro.zip` |
| Ös-We Ring Gokartstadion | Gullbacken, Sigtuna kommun | 658 m | assumed | assumed | `os-we-ring-gokartstadion.zip` |

## Not included yet

- Flotsbro Downhill Cars: no closed loop in OpenStreetMap
- Hedemora Gokart: two separate circuits are mapped; the kart circuit must be picked by hand
- Lidköping kartbana: the loop crosses itself (bridge or bad data)
- Linköping kartbana: road squeezed to 3.2 m: the centreline needs correcting first
- Linköpings Go-karthall: road squeezed to 3.2 m: the centreline needs correcting first
- Norrköping kartbana: the real circuit crosses itself; only its pit loop was found
- Raceland Gokart: several tracks share the site; the kart circuit must be picked by hand
- Trösen: the loop found belongs to the car circuit beside the kart track
- Västerås kartbana: road squeezed to 1.4 m: the centreline needs correcting first

## Data

`venues/` holds the source data for each circuit: centreline, settings and the list of sources. [INDEX.md](INDEX.md) shows which venues have good lidar and aerial photos, and so can be upgraded to measured height and width.

Credits and licences: [LICENSES.md](LICENSES.md). Layouts © OpenStreetMap contributors, ODbL 1.0.
