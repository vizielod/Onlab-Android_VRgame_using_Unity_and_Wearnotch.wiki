Tehát mostanra már mezei felhasználóként sikerült megismerjem a rendszer és a Notch app működését, ideje volt viharosabb vizekre evezni és megismerkedni a rendszerhez tartozó fejlesztői környezettel, ami esetemben mivel nem rendelkezem iOS-es készülékkel, az Android SDK volt.

Ezt az Demo app-ot a honlapra való belépés után a Developer menüpont alatt érjük el, ahol először egy rövid Áttekintő (Overview) fogad minket. Az oldalsó menü sávban viszont kiválaszthatjuk a fejlesztői környezetünkhöz tartozó átfogóbb, részletesebb leírást, dokumentációt. (https://wearnotch.com/developers/docs/sdk/android/)

Ez a dokumentáció leírja, hogy hogyan is tudjuk letölteni és beüzemelni az SDK-t a megfelelő fejlesztői környezetben (esetemben Android Studio):


Mivel az itt található lépések elég érthetően és egyértelműen leírják a Template app source menüpont alól letölthető app beüzemelését, ezért én csak röviden foglalom ezt össze:
Belépés után a Developer -> Dashboard alatt található Details gombra kattintva átkerülünk a saját fiókunkhoz tartozó különböző egyedi azonosítókat és leírásokat tartalmazó oldalra.
Innen töltsük le a Template App-ot a ‘Download it here’ -re kattintva

Csomagoljuk ki és futtassuk Android Studio-ból a Tutorial mappában található Android projektet. (Legalább 4.3-as verziójú Android Studio szükséges)
Lapozz a Credentials fülre, ahol az egyedi API kulcsod és hitelesítő adataid (Maven repository Credentials) találod.
Ha ezt sikerült megtalálni akkor nyisd meg az Android projektben a build.gradle fájlt (Project: Tutorial) - al jelöltet és a negyedik pontban található egyedi felhasználónevet és jelszót másold át a megfelelő helyekre.
Majd győződj meg arról, hogy a (Module: app) build.gradle-ben a dependencies-nél a compile-okat átírd implementation-re és, hogy legalább az 1.1.354-es vagy annál újabb (ideális esetben a legfrissebb) SDK verziód legyen.
Ha ez megvan akkor egy extra pro tipp, ami megkönnyíti a Demo alkalmazás használhatóságát: A MainFragment osztály DEFAULT_USER_LICENSE nevű privát statikus változójának add meg értékül az első lépés Dashboard alatt található Licenses fülnél lévő licensz kódot. Így nem kell minden egyes alkalmazás futtatáskor ezt ismét kézzel be írnod.
Ha sikerült az eddigi lépéseket végigcsinálni akkor Buildeld és futtasd az alkalmazást ha teheted saját készüléken és ne virtuálisan. Esetleges hiba esetén először próbálj egy Clean project-et, majd egy Rebuildet.

A fenti lépések alapján ha mindent jól csináltál, a Demo app-nak futnia kéne a telefonodon.

A Demo App is nagyjából azokat a funkciókat látja el mint a 2. pontban bemutatott felhasználói alkalmazás csak egy jóval egyszerűbb kezelőfelülettel, hogy a fejlesztést gyorsabbá és átláthatóbbá tegye.

A Demo alkalmazás első futtatásakor ismételten párosítanunk majd kalibrálnunk kell a Notch-okat. Annak ellenére, hogy ezt már a rendes applikációban megtettük. Ennek a lépéseit viszont nem részletezném  mivel a honlapon a a Developers -> Anrdoid SDK -> Android SDK Overview menüpont alatt követhetően és érthetően le van írva (https://wearnotch.com/developers/docs/sdk/android/)

A párosítást csak egyszer kell elvégeznünk mindaddig amíg esetleg a rendszer újra nem igényli ezt tőlünk vagy valamiért el nem dobja a korábban párosított eszközöket.

Viszont a Calibration -> Unchecked Init minden futtatás alkalmával szükséges, hogy inicializálja az épp bekapcsolt kütyüket. A Calibation -> Configure Calibration, Start Calibration, Get Calibration Data funkciókon viszont többnyire csak akkor szükségszerű újra végigmenni, ha más környezetben, más helységben foglalkozunk ismét az eszközzel, mivel ilyenkor újabb zavarótényezők interferálhatnak az eszközökkel és jobb teljesen újrakalibrálni őket.

Ugyanígy a STEADY alatt található funkciókat se szükséges minden egyes futtatás alkalmával újra végig nyomkodni. Elég csak akkor, ha új szenzorokat kapcsolunk be, vagy néhányat kikapcsoltunk és ezáltal a Steady pozicíó beállításai is változnak.

Tehát ha ugyan azokat, vagy ugyan azt az egy szenzort használjuk fejlesztés közben az adott napon, akkor futtatásonként az első alkalom után elég mindig csak a Calibration -> Unchecked Init illetve a Capture -> 3 Notch Init, Configure Real-Time, Start Real-Time funkciókat végigjárni (legalábbis abban az esetben, ha a Real-Time checkbox-ot bepipáljuk).
Ezek hatására ha mindent jól csináltunk akkor el is indul a valós idejű motion tracking a Demo app-ban, ami úgyszintén egy a Notch Pioneer alkalmazásnál leegyszerűsítettebb UI-n történik meg.
