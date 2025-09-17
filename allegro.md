# Allegro

> **Source:** https://unas.hu/tudastar/admin/piacterek-allegro  
> **Crawled:** 2025-09-17T08:10:29.470Z

---

Allegro Az Allegro Közép-Európa egyik legnagyobb online piactere, amely különösen népszerű Lengyelországban, de jelen van más európai országokban is.

Több mint 22 millió aktív vásárlóval és 250 millió termékajánlattal rendelkezik, így kiváló lehetőséget biztosít a nemzetközi terjeszkedésre.

Az alábbi funkciók érhetőek el jelenleg: 1.

Termékek feltöltése az Allegro felületére.

Megrendelések áttöltése az Allegro felületéről az UNAS rendszerébe.

Megrendelések státuszának frissítése.

A megrendelések áttöltése automatizált folyamat segítségével történik.

Az Allegro rendszerében leadott rendelések ütemezve, óránként kerülnek áttöltésre a webáruház rendszerébe.

Fontos, hogy csak a bekapcsolástól számítva töltünk át új rendeléseket, visszamenőleg nem.

Nézzük lépésről lépésre a beállításokat.

Regisztráció, jogosultság megerősítés Első lépésként regisztrálj egy üzleti fiókot az Allegro oldalán.

Az Allegro hozzáadásakor első alkalommal hozzájárulást / jogosultságot kell adnod az alkalmazásnak, ehhez meg kell nyomni a Jogosultság megerősítés gombot, majd végig kell navigálni az azonosítási folyamaton.

További fontos beállítások a működéshez: 1.

Adj hozzá egy visszaküldési feltételt az Allgro admin felületén.

A visszaküldési feltétel neve default legyen, ezt fogja használni az integráció.

Adj hozzá egy szállítási árlistát az Allgro admin felületén.

A szállítási árlista neve default legyen, ezt fogja használni az integráció.

Adj hozzá egy panaszfeltételt az Allgro admin felületén.

Ennek is szintén default legyen a neve.

Megrendelés beállítások Az Allegro rendszerében többféle státusza lehet a rendeléseknek, ezeket kell összerendelned az áruházadban lévő rendelés státuszokkal.

Fizetési és szállítási beállítások A fizetési és szállítási módokat lehet összerendelni az Allegro rendszerében leadott rendelések esetében választott módokkal.

A fizetési módok közül több típust is össze lehet rendelni: utánvét, előre utalás, bankkártyás fizetés stb.

Szállítási mód esetében ki kell választanod a megfelelő szállítási módot, amit az Allegro rendelések esetén használsz az Unas webáruházban.

Termék beállítások Az itt megjelenő paraméterek mindegyike kötelező az Allegro esetén, így ezeket rendeld össze saját termék paramétereiddel.

Globális árszorzó Ebben a mezőben megadhatsz egy globális árszorzót minden termékre vonatkozóan, így fix árréssel árulhatod a termékeket az Allegro felületén.

10%-al magasabb áron akarod árulni a termékeket, akkor 1.1 értéket írj ebbe a mezőbe.

Allegro árszorzó Ebbe a mezőbe párosíthatsz egy paramétert, így minden terméknél különböző árszorzót használhatsz.

Allegro termék azonosító Ha a termék még nem létezik az Allegro oldalán, akkor az ottani elbírálást követően kap egy termék azonosítót, ez fog belekerülni ebbe a paraméterbe termék szinten.

Adott terméknél ebbe a paraméterbe nem kell értéket adnod, ez automatikusan fog bekerülni a termékhez.

Allegro ajánlat azonosító Ha a termék már létezik az Allegro oldalán, akkor egy ajánlat azonosítót fog adni az Allegro ehhez a termékhez, és ez fog beíródni paraméter értékként.

Adott terméknél ebbe a paraméterbe nem kell értéket adnod, ez automatikusan fog bekerülni a termékhez.

Allegro felelős gyártó Ebbe a mezőbe tudod kiválasztani azt a paramétert , amibe rögzítetted termék szinten a felelős gyártó megnevezését.

Az hogy milyen értéket küldhetsz az Allegro felé, és milyen gyártó megnevezések érhetőek el náluk, ebben ők fognak tudni segíteni.

Allegro termék név Ha más néven akarod a terméket beküldeni, mint ami a termék esetén a normál termék név, akkor paraméterben rögzítheted ezt, és amelyik terméknél ez kitöltésre kerül ott ezt küldjük az Allegro felé.

Allegro biztonsági információ Ha biztonsági információs adatokat akarsz beküldeni, akkor célszerű erre egy szabadszavas paramétert létrehozni, abba kitölteni az adatokat termék szinten (pl.

adatlap) és akkor ezt is továbbítjuk az Allegro felé az adatküldés során.

Allegro ajánlat név Ha ajánlatot küldesz be az Allegro rendszerébe, akkor az ajánlat nevét megadhatod egy paraméterben, és ez kerül átküldésre a név mezőbe az Allegro felé.

EAN kód Az Allegro EAN kód alapján azonosítja a termékeket, ez esetben a termékekhez egy választott termék paramétert kell létrehozni, termék szinten értékkel feltölteni, és itt a listából kiválasztani.

Beállítások mentése és törlése A beállítások mentését követően megjelenik két plusz lapfül, a kategória összerendelés illetve a termék paraméter összerendelés, és külön aktiválhatóak a termékekhez és a megrendelésekhez kapcsolódó funkciók.

A beállítások törlésével minden beállított adat, kategória összerendelés illetve paraméter összerendelés törlésre kerül.

Törlés után nincs lehetőség visszaállítani ezeket az adatokat.

Ha átmenetileg szeretnéd kikapcsolni, akkor a termék funkció és a megrendelés funkció használatának kikapcsolásával deaktiválható a kapcsolat.

Kategória összerendelés A termékek áttöltésének feltétele a kategória összerendelés.

Ahhoz, hogy össze lehessen rendelni a saját kategóriákat az Allegro kategóriákkal, első lépésben le kell kérdezni ezeket a kategóriákat az Allegro rendszeréből, amely az Kategóriák lekérdezése gombra kattintva végezhető el.

Így láthatóvá válik két plusz információ: Következő adatlekérési lehetőség időpontja illetve az Utoljára lekért kategóriák száma.

A kategória adatok lekérdezését követően lehetőség van arra, hogy az áruházbeli kategóriákat összerendeld az Allegro kategóriákkal.

Először ki kell választanod egy áruházi kategóriát, majd egy Allegro kategóriát, végül a Hozzáad gombra kell kattintanod.

Alternatív kategóriák használata kategória megfeleltetésnél - Ha a termék alap kategóriája nincsen összerendelve Allegro kategóriával, akkor ezzel a beállítással vizsgáljuk az alternatív kategóriákat is.

Ha több alternatív kategóriát is összerendelt, akkor az első amit megtalálunk azzal a kategóriával lesz küldve a termék.

Termék paraméter összerendelés A termékek áttöltésének további feltétele a paraméterek összerendelése.

Első lépésként válaszd ki a korábban összerendelt kategóriát, ekkor láthatóvá válik az Allegro paraméter (karakterisztika).

Ez fogja mutatni neked, hogy mely paramétereket kell összerendelned az adott kategória esetén a saját áruházi paramétereiddel.

Az infó oszlopban látható lesz, hogy melyek a kötelezők, azokat mindenképpen ki kell töltened, a többi az opcionális.

Minden egyes összerendelt kategória esetén ezt el kell végezned.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/piacterek-allegro](https://unas.hu/tudastar/admin/piacterek-allegro)*
