# fizz.hu

> **Source:** https://unas.hu/tudastar/admin/piacterek-fizz  
> **Crawled:** 2025-09-17T08:10:27.172Z

---

fizz.hu Az Unas webáruház rendszerben lehetőséged van kapcsolatot létesíteni a fizz.hu rendszerével API kapcsolaton keresztül.

Több hatékony funkció érhető el a rendszerben, melyek segítségével az áruházból adatokat tudsz áttölteni a fizz.hu rendszerébe illetve a rendszerükből tudsz lekérni bizonyos adatokat.

Az alábbi funkciók érhetőek el jelenleg: 1.

Termékek feltöltése a fizz.hu felületére.

Megrendelések áttöltése a fizz.hu felületéről az UNAS rendszerébe.

Megrendelések státuszának frissítése.

A termékek áttöltése óránként történik meg, amit egy háttérfolyamat kezel.

A megrendelések áttöltése automatizált folyamat segítségével történik.

A fizz.hu rendszerében leadott rendelések ütemezve, óránként kerülnek áttöltésre a webáruház rendszerébe.

A bankkártyával történő vásárlás esetén ha az sikeres volt, a rendelés rögtön fizetett státuszba kerül, utánvétes fizetés esetén az adminisztrátor feladata a fizetés kezelése.

API beállítások A fizz.hu ID key és fizz.hu API key a piactér funkciók esetében az azonosításhoz szükséges.

Ezeket a fizz.hu biztosítja számodra, ha még nem kaptál ilyen adatokat vedd fel velük a kapcsolatot.

Megrendelés beállítások Első lépésként add meg a várható szállítási időt, pl.

Ez az aktuális naphoz képest fogja a 3 nappal későbbi dátumot átadni a fizz.hu felé.

A fizz.hu rendszerében többféle státusza lehet a rendeléseknek, ezeket kell összerendelned az áruházadban lévő rendelés státuszokkal.

Folyamatban státuszba kerül a rendelés a fizz.hu oldalról történő áttöltés során.

Teljesítve státuszba kell állítani a rendelést abban az esetben, ha a rendeléssel kapcsolatosan mindent leellenőriztél, a rendelés alapján a termékeket megfelelően összekészítetted és a választott futár szolgálatnak a rendelést átadtad, és ők sikeresen kézbesítették a vásárlónak.

Megrendelés visszamondása kezdeményezve státuszba akkor kell állítani a rendelést, ha vagy kereskedői vagy vásárlói oldalról ez a visszamondási folyamat kezdeményezésre került.

Megrendelés visszavonva vásárló által státuszba akkor érdemes váltani a rendelést, ha vásárlói elállás történt.

Megrendelés visszavonva kereskedő által státuszba akkor érdemes váltani a rendelést, ha eladói elállás történt.

Sikertelen fizetés státuszba akkor kerül a rendelés, ha a vásárló bankkártyás fizetést választott, leadta a rendelését, a kártyás fizetés sikertelen volt.

Sikertelen kézbesítés státuszba kell állítani a rendelést abban az esetben, ha a futárszolgálat nem tudta kézbesíteni a vásárlónak a megrendelést.

Megrendelés meghiúsult státuszba akkor kell állítani a rendelést, ha valamilyen ok miatt a megrendelés meghiúsult.

A megrendelés státuszok kezelése esetén kétirányú a kapcsolat, tehát bármelyik oldalon változik a státusz az szinkronizálásra kerül a beállításoknak megfelelően.

Fizetési és szállítási beállítások A fizetési és szállítási módokat lehet összerendelni a fizz.hu rendszerében leadott rendelések esetében választott módokkal.

A fizetési módok közül két típust lehet összerendelni: utánvét vagy bankkártyás fizetés.

Bankkártyás fizetés csak a SimplePay rendszerén keresztül tud működni, így az áruházadban is kell hogy legyen ilyen speciális fizetési mód.

Szállítási módok esetében ki kell választanod a megfelelő szállítási módot, amit a fizz.hu rendelések esetén használsz az Unas webáruházban.

Termék beállítások Az itt megjelenő paraméterek mindegyike kötelező a fizz.hu esetén, így ezeket rendeld össze saját termék paramétereiddel.

Globális árszorzó Ebben a mezőben megadhatsz egy globális árszorzót minden termékre vonatkozóan, így fix árréssel árulhatod a termékeket a Fizz felületén.

10%-al magasabb áron akarod árulni a termékeket, akkor 1.1 értéket írj ebbe a mezőbe.

Fizz árszorzó Ebbe a mezőbe párosíthatsz egy paramétert, így minden terméknél különböző árszorzót használhatsz.

Fizz normál nettó alap ár Ebbe a mezőbe párosíthatsz egy paramétert, melynek lényege, hogy termék szinten megadhatsz paraméterben egy nettó alap árat, ami továbbítva van a piactér felé.

Fizz.hu termék azonosító Ha a termék még nem létezik a fizz.hu oldalán, akkor az ottani elbírálást követően kap egy termék azonosítót, ezt fog belekerülni ebbe a paraméterbe termék szinten.

Adott terméknél ebbe a paraméterbe nem kell értéket adnod, ez automatikusan fog bekerülni a termékhez.

Fontos! Ha több piactérre is beállítasz kapcsolatot, akkor saját termék azonosító paramétert használj mindegyikhez! Fizz.hu kereskedői termékváltozat azonosító Ha a termék már létezik a fizz.hu oldalán, akkor egy kereskedői termék változat azonosítót fog adni a fizz.hu ehhez a termékhez, és ez fog beíródni paraméter értékként.

Adott terméknél ebbe a paraméterbe nem kell értéket adnod, ez automatikusan fog bekerülni a termékhez.

Fizz.hu szállítási költség Ebbe a paraméterbe kell megadnod, hogy a fizz.hu oldalára milyen szállítási költség érték kerüljön át, ez fog megjelenni adott terméknél a külső fél oldalán.

Az adatot forintban kell megadni pl.

1500 Fizz.hu szállítási idő Ebbe a paraméterbe kell megadnod, hogy a fizz.hu oldalára milyen szállítási idő érték kerüljön át, ez fog megjelenni adott terméknél a külső fél oldalán.

Az adatot napban kell megadni, pl.

3 EAN kód A fizz.hu EAN kód alapján azonosítja a termékeket, ez esetben a termékekhez egy választott termék paramétert kell létrehozni, termék szinten értékkel feltölteni, és itt a listából kiválasztani.

Garancia A termékekre vonatkozó garancia adat szintén egy termék paraméter, amit termékenként kell beállítani és a legördülő listából kiválasztani.

Itt külön tudod kezelni ezt a garancia paramétert természetes személyekre és jogi személyekre.

Az adatot hónapban kell megadni pl.

24 Beállítások mentése és törlése A beállítások mentését követően megjelenik két plusz lapfül, a kategória összerendelés illetve a termék paraméter összerendelés, és külön aktiválhatóak a termékekhez és a megrendelésekhez kapcsolódó funkciók.

A beállítások törlésével minden beállított adat, kategória összerendelés illetve paraméter összerendelés törlésre kerül.

Törlés után nincs lehetőség visszaállítani ezeket az adatokat.

Ha átmenetileg szeretnéd kikapcsolni, akkor a termék funkció és a megrendelés funkció használatának kikapcsolásával deaktiválható a kapcsolat.

Kategória összerendelés A termékek áttöltésének feltétele a kategória összerendelés.

Ahhoz, hogy össze lehessen rendelni a saját kategóriákat a fizz.hu kategóriákkal, első lépésben le kell kérdezni ezeket a kategóriákat a fizz.hu rendszeréből, amely az Kategóriák lekérdezése gombra kattintva végezhető el.

Így láthatóvá válik két plusz információ: Következő adatlekérési lehetőség időpontja illetve az Utoljára lekért kategóriák száma.

A kategória adatok lekérdezését követően lehetőség van arra, hogy az áruházbeli kategóriákat összerendeld a fizz.hu kategóriákkal.

Először ki kell választanod egy áruházi kategóriát, majd egy fizz.hu kategóriát, végül a Hozzáad gombra kell kattintanod.

Termék paraméter összerendelés A termékek áttöltésének további feltétele a paraméterek összerendelése.

Első lépésként válaszd ki a korábban összerendelt kategóriát, ekkor láthatóvá válik a fizz.hu paraméter (karakterisztika).

Ez fogja mutatni neked, hogy mely paramétereket kell összerendelned az adott kategória esetén a saját áruházi paramétereiddel.

Az infó oszlopban látható lesz, hogy melyek a kötelezők, azokat mindenképpen ki kell töltened, a többi az opcionális.

Minden egyes összerendelt kategória esetén ezt el kell végezned.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/piacterek-fizz](https://unas.hu/tudastar/admin/piacterek-fizz)*
