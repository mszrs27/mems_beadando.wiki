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

### Szükséges szoftverek
* Python verzió jelenléte (Rasbian-on ez alapból elérhető volt)
* Visual Studio Code telepítése az eszközre
* Regisztráció a www.plot.ly oldalon

### Felhasznált Python bővítmények
* Pandas

A számítógépes programozás során a Pandas egy szoftverkönyvtár, amely az adatkezeléshez és elemzéshez a Python programozási nyelvhez van írva. Különösen adatstruktúrákat és műveleteket kínál a numerikus táblák és az idősorok kezeléséhez. Ez egy szabad szoftver, amely a három záradékú BSD licenc alatt kerül kiadásra. A név a "paneladatok" kifejezésből származik, az adatállományok ökonometriai kifejezéséből, amely ugyanazon egyének több időszakra vonatkozó megfigyeléseit tartalmazza. A CSV fájlból az adatok beolvasását végzi.

* Numpy

A NumPy a Pythonnal végzett tudományos számítás alapvető csomagja. Egy korábbi verzió fejlesztésekor használt szoftverkönyvtár, aminek a használatára nem volt szükség, de mivel egy nagyon ismert könyvtárról van szó, ezért szükségesnek éreztük a megjelenítését a listán, használata nélkül nem sikerült volna a projekt. Hiányát végül a Pandas pótolta. 

* Plotly

A Plotly a grafikon megrajzolásához felelős szoftver. Nem csak egy külön szoftverkönyvtár, weboldal és különböző interaktív statisztikák vizualitásához is használható.

* Board

* Digitalio

* Busio

* Adafruit_tsl2561

* Csv

A szenzor által begyűjtött adatok CSV-be való exportálását végzi.

* Time

* Logging

* Datetime