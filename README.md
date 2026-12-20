# Switchback: Swedish kart tracks for Kart Racing Pro

48 Swedish kart circuits for [Kart Racing Pro](https://www.kartracing-pro.com), generated from open map data.

![All circuits](overview.png)

## Install

**[Download Switchback KRP Track Builder](https://github.com/kivimartin/krp-sweden-tracks/releases/download/v0.5.0/Switchback-KRP-Track-Builder.exe)**, put it anywhere you like, such as the desktop, and open it. Tick the tracks you want and press Install selected.

Each time you open it, it updates itself and every track you installed.

Kart Racing Pro does not have to be installed yet. Tracks installed before the game are completed the first time you open the app with the game in place.

## Build tracks yourself

Press **Build tracks...** in the app, tick the tracks you want, and choose summer or snow. With a free [Geotorget](https://geotorget.lantmateriet.se) account, the builder can measure real height from Lantmäteriet's lidar. Your login is kept in Windows' Credential Manager and sent only to Lantmäteriet. The first start downloads about 600 MB.

Windows may say "Windows protected your PC" the first time, because the app is new and has no paid certificate. Choose **More info**, then **Run anyway**.

## Read this first

These are early builds, **not yet test-driven in the game**. They compile with PiBoSo's own tools and pass geometry checks, but a track may still fail to load or drive badly. Please report it in [Issues](https://github.com/kivimartin/krp-sweden-tracks/issues).

Every track has its real layout; the rest is assumed for now.

- Flat, with no elevation or banking.
- Width is assumed (8 m, or 6.5 m for short circuits) unless the map states it.
- Kerbs, tyre barriers, start line, grid and pit positions are placed by rule.
- Buildings, fences and woods stand where OpenStreetMap shows them. Their heights, and single trees in a wood, are estimated.
- Driving direction is assumed clockwise unless the map states it.
- No groove or drying-line simulation.

## Tracks

| Track | Place | Length | Direction | Width |
|---|---|---|---|---|
| Arnemossen kartbana | Arnemossen, Götene kommun | 466 m | assumed | assumed |
| Bergringen | Svenstavik, Bergs kommun | 938 m | assumed | assumed |
| Blåkulla Gokart | Laholm, Laholms kommun | 720 m | assumed | assumed |
| Borlänge hyrkart (Amsberg) | Amsberg, Borlänge kommun | 455 m | from map | from map |
| Borlänge kartbana (Amsberg) | Amsberg, Borlänge kommun | 826 m | from map | from map |
| Bredviksbanan | Tösse, Åmåls kommun | 566 m | from map | assumed |
| Bölse kartbana | Bölse, Falkenbergs kommun | 302 m | assumed | assumed |
| Enköping kartbana | Enköping, Enköpings kommun | 767 m | assumed | from map |
| Fallet kartbana | Fallet, Kristinehamns kommun | 836 m | assumed | assumed |
| Furumon kartbana | Furumon, Skara kommun | 300 m | from map | assumed |
| Fäbodarna kartbana | Fäbodarna, Skellefteå kommun | 810 m | from map | assumed |
| Getterum kartbana | Getterum, Borgholms kommun | 364 m | assumed | assumed |
| Glabo Gokart & Paintball | Bocketorp, Borgholms kommun | 364 m | assumed | assumed |
| Grängesberg västra kartbana | Grängesberg västra, Ludvika kommun | 638 m | assumed | assumed |
| Göteborgs Gokartcenter | Göteborg, Göteborgs Stad | 998 m | assumed | assumed |
| Hagaslätt Karting / Växjö Hyrkart | Hovmantorp, Lessebo kommun | 826 m | assumed | assumed |
| Hällan kartbana | Hällan, Umeå kommun | 1210 m | assumed | assumed |
| Järfälla gokartbana | Villastaden, Järfälla kommun | 833 m | assumed | assumed |
| Jönköping kartbana | Jönköping, Jönköpings kommun | 1002 m | assumed | assumed |
| Karlskrona kartbana | Karlskrona, Karlskrona kommun | 594 m | assumed | assumed |
| Kart Ring Klippan | Östra Ljungby, Klippans kommun | 993 m | from map | assumed |
| Kiruna kartbana | Kiruna kommun | 1033 m | assumed | assumed |
| Knösta kartbana | Knösta, Hudiksvalls kommun | 512 m | assumed | assumed |
| Lockarps gocartsbana | Oxie, Malmö kommun | 1207 m | assumed | assumed |
| Lovsjö kartbana | Lovsjö, Jönköpings kommun | 714 m | assumed | assumed |
| Luleå kartbana | Luleå, Luleå kommun | 681 m | from map | assumed |
| Malsta kartbana | Malsta, Norrtälje kommun | 435 m | assumed | assumed |
| Mora hyrkart | Mora, Mora kommun | 832 m | assumed | assumed |
| Norra Stenarmen kartbana | Norra Stenarmen, Piteå kommun | 499 m | assumed | assumed |
| Rättviks gokartbana | Rättvik, Rättviks kommun | 1212 m | assumed | assumed |
| Rörken | Jälla, Uppsala kommun | 1250 m | from map | assumed |
| Skogstorps Motorarena | Kläckeberga, Kalmar kommun | 1157 m | assumed | assumed |
| Slammermoren kartbana | Slammermoren, Piteå kommun | 242 m | assumed | assumed |
| SMK Västerås Karting | Västerås, Västerås kommun | 813 m | assumed | assumed |
| Stackbo kartbana | Stackbo, Gävle kommun | 774 m | assumed | assumed |
| Storfors kartbana | Storfors, Storfors kommun | 399 m | from map | assumed |
| Torparsvängen | Linköping, Linköpings kommun | 985 m | assumed | assumed |
| Trollringen | Lycksele kommun | 722 m | from map | assumed |
| Uddevalla kartbana | Uddevalla distrikt, Uddevalla kommun | 1097 m | assumed | assumed |
| Upplands Väsby kartbana | Upplands Väsby, Upplands Väsby kommun | 400 m | assumed | assumed |
| Varbergs Gokart | Trönninge, Varbergs kommun | 431 m | assumed | assumed |
| Vibble kartbana | Vibble, Gotlands kommun | 195 m | from map | assumed |
| Vuollerim Kartingring | Jokkmokks kommun | 1028 m | assumed | assumed |
| Västervik kartbana | Västervik, Västerviks kommun | 556 m | assumed | assumed |
| Åsum ring | Kristianstad, Kristianstads kommun | 1249 m | from map | assumed |
| Örebro kartbana | Örebro, Örebro kommun | 725 m | assumed | assumed |
| Örebro kartbana | Örebro, Örebro kommun | 295 m | assumed | assumed |
| Ös-We Ring Gokartstadion | Gullbacken, Sigtuna kommun | 658 m | assumed | assumed |

## Snow versions

Ploughed snowbanks, buried kerbs and winter light. KRP has no real snow surface, so grip is an approximation.

- Åsum ring (loose snow)
- Åsum ring (snow)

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

## Data and safety

The app accepts only a track list signed with the publisher's key, and checks every download against it. It takes the pit stall model from your own game, because that file belongs to PiBoSo.

`venues/` holds the source data for each circuit. [INDEX.md](INDEX.md) shows which venues can be upgraded to measured height and width.

Credits and licences: [LICENSES.md](LICENSES.md). Layouts and surroundings © OpenStreetMap contributors, ODbL 1.0.
