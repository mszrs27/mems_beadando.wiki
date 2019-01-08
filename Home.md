# Időszakos napfény monitorozó

## A program leírása:

A program ötlete az ember ébredéséhez köthető. Az ember fényre könyebben felébred, könyebben felkel,mint teljes sötétségben.(Például a nem teljesen leengedett redőny által beengedett fény is segít.) Ezáltal a napja is könyebben indul. Így egy olyan programot készítettünk , amely a reggeli esetlegesen nem elégséges fényt,  fokozatosan kipótolja egy lámpa segítségével.
A  programot eredetileg csak reggeli ébresztéshez gondoltuk, de használható egész napos fény szabályozásra is.(így akár komfort növelésre, és költség csokkentésre is).

## A program működése:

Egy előre beállított időpontban(cron.d) a program elkezdi a mérést és szabályozást.
A program állítható ideig fut.(alap esetben 15p)
A program úgy íródott, hogy egy ideálisnak vett szoba (csak egy irányból érkezik fény), fényviszonyait egy előre beállított szintig emelje, illetve ott tartsa. A fény szabályozást akár egy dimmelhető lámpával meg lehet oldani. A program ezt a lámpaszázalék kijelzésével jelzi.

## Logika:

Egy fényérzékelő szenzor, állítható időközönként méri a szobába beérkező fényt. Ez alapján ,ha szükséges elkezdi emelni a lámpának az értékét.
100 Lumenenként, illetve ha a cél és a mért érték különbsége kisebb ,mint 100 Lumen, akkor pontos értékkel növeli a lámpa értéket.

## A programhoz szükséges hardverek és szoftver komponensek

A szoftver elkészítéséhez több eszköz előzetes beszerzésére volt szükség, hogy ötletünket teljesen megtudjuk valósítani. 

### Szükséges hardverfeltételek
* Egy Rasberry Pi hardver
* Lux Sensor (TSL2561)
* Működőképes micro SD kártya (legalább 16gb, ajánlott class 10)
* Eredeti Rasberry töltő ajánlott a működéshez

### Szükséges szoftverek
* Python verzió jelenléte (Rasbian-on ez alapból elérhető volt)
* Visual Studio Code telepítése az eszközre
* Apache webszerver megléte

### Apache telepítése
Az Apache telepítéséhez ezek a kódok voltak szükségesek:

sudo apt install apache2

sudo chown -R pi:www-data /var/www/html/

sudo chmod -R 770 /var/www/html/

wget -O check_apache.html http://127.0.0.1 cat ./check_apache.html

sudo chown -R pi:www-data /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/lux_csv.html

sudo chmod -R 770 /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/lux_csv.html

sudo chown -R pi:www-data /var/www/html/Diagramm/amcharts/plugins/dataloader/dataloader.min.js

A weblapot és az csv-t az adatokkal a /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/ mappába kell helyezni a tökéletes működéshez.

A kész szoftver megjelenítéséhez ezt az oldalt kell megnyitni: 127.0.0.1/Diagramm/amcharts/plugins/dataloader/examples/lux_csv.html

### Felhasznált Python bővítmények

* Board

* Digitalio

* Busio

* Adafruit_tsl2561

* Csv

A szenzor által begyűjtött adatok CSV-be való exportálását végzi.

* Time

* Logging

* Datetime