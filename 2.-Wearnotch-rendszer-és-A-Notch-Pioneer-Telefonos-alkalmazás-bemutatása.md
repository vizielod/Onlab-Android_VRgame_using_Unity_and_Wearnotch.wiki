Az eszközt fejlesztő cég hivatalos neve Notch Interfaces Inc., egy amerikai startup, akiknek Budapesten is van egy kis irodájuk. Az eszköz megvásárolható a honlapról, viszont ennek elég borsós ára van, mivel 379 USD-be kerül egy 6 darab szenzort tartalmazó készlet.

A hétköznapi felhasználók számára a rendszer működését jól szemlélteti az alábbi videó:
https://www.youtube.com/watch?time_continue=12&v=_D3teoFb0ls
amiből az is kiderül, hogy az eszközök vízállók.

Sajnos a tapasztalatom az, hogy még eléggé pontatlan a rendszer. Ha az ember jól bekalibrálja az alkalmazáson keresztül a szenzorokat, akkor is nehéz egy mozdulatsort tökéletesen felvenni. Valamint többször crash-elt nálam a rendszer. Talán olykor túl érzékenyek a szenzorok és ez miatt már kis mozdulatokra is irreális testpozícióba kerül az alkalmazás kijelzőjén látható emberünk.

Mindezektől eltekintve érdekes dolgokat lehet már most művelni a szenzorok használatával.

Lássunk néhány alap adatot az eszközről:

![Wearnotch_1](https://github.com/vizielod/Onlab-Android_VRgame_using_Unity_and_Wearnotch/blob/master/img/Wearnotch_1.JPG)

Az alkalmazáson keresztül egyelőre maximum 18 szenzort, vagyis 3 szett Notch-ot tudunk párosítani és ezekkel végzett mozgásokat rögzíteni. Az alábbi illusztrációk mutatják, hogy hova helyezzük a szenzorokat annak függvényében, hogy hány darabbal dolgozunk épp. Továbbá az is definiálva van, ha például csak egyet használunk akkor annak mindenképp a mellkasra kell kerülnie. Az az úgynevezett master notch (master bone), három esetén a másik kettő a felkarokra és így tovább. Mindig pontosan meg van határozva, hogy adott számú szenzor esetén melyiket hova kell helyezni, melyik testrészre. Ezt a kis notch-ok a bennük található LED-ek különböző színben való világításával jelzik.

![Wearnotch_2](https://github.com/vizielod/Onlab-Android_VRgame_using_Unity_and_Wearnotch/blob/master/img/Wearnotch_2.JPG)

 Az alkalmazás pedig segít nekünk, hogy hogyan kalibráljuk be a rendszert, mik a pontos lépések, on-the-screen kiírja, hogy éppen melyik szenzort kalibrálja, hogyan, mennyi ideig kell rajta nyomva tartani a gombot, milyen színben kell világítson rajta a led, ha sikeres illetve ha sikertelen volt a párosítási és kalibrálási folyamat. Tehát összességében eléggé érthető és egyértelmű az eszköz beüzemelése. Ha első alkalommal kicsit több időt is ölel magába, másodjára már ebből a folyamatból sok lépés el is hagyható, mert automatikusan felismeri a notch-okat, csak esetlegesen az újra kalibrálásuk ajánlott, illetve minden felvétel készítés előtt a Steady (Vigyázz állás) pozíció felvétele, hogy pontosan tudja elhelyezni térben egymáshoz képest a notch-okat (A mellkasra rögzített notch-hoz képest nézi a többit és az öszesnek a kölünböző írányba való dőlési szögét monitorozza a mozgás folyamán).

A szükséges beállítások, párosítások és kalibrálás után a notch-ok különböző színben kezdenek világítani az alapján, hogy melyik testrészünkre kell őket felhelyezzük. Ezek alapján felhelyeztem magamra a pántok segítságável a szenzorokat és kipróbáltam a működésüket, rögzítettem pár mozgást (előrehajlás, karok oldalra emelése stb), amiket a rendszer először a szenzorok memóriájába tárol el, majd onnan átkerülnek az alkalmazásba ahonnan elmenthetjük őket a honlapon regisztrált fiókunkban, majd a Library fül alatt ezt később visszanézhetjük illetve letölthetjük a szükséges CSV, BVH vagy FBX formátumokban, attól függően, hogy mire szeretnénk ezt felhasználni.
