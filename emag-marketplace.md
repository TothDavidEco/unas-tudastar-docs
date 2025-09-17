# eMAG Marketplace

> **Source:** https://unas.hu/tudastar/admin/piacterek-emag-marketplace  
> **Crawled:** 2025-09-17T08:10:24.871Z

---

eMAG Marketplace Az Unas webáruház rendszerben lehetőséged van kapcsolatot létesíteni az eMAG marketplace-szel API kapcsolaton keresztül.

Több hatékony funkció érhető el a rendszerben, melyek segítségével az áruházból adatokat tudsz áttölteni az eMAG rendszerébe illetve az eMAG-ból tudsz lekérni bizonyos adatokat.

Az alábbi funkciók érhetőek el jelenleg: 1.

Termékek, ajánlatok feltöltése az eMAG felületére.

Rendelések áttöltése az eMAG felületéről az UNAS rendszerébe.

Rendelés státusz frissítés az eMAG rendszerében.

A termékek áttöltése óránként történik meg, amit egy háttérfolyamat kezel.

Azon termékek kerülnek áttöltésre, melyeknél a Megjelenjen a termék az automata exportban opció aktív, illetve az Export, feed tiltás beállításnál nem szerepel az eMAG opció.

A rendelések áttöltése automatizált folyamat segítségével történik.

Az eMAG-on leadott rendelés a leadás pillanatától számítva nagyságrendileg 5-10 percen belül áttöltésre kerül a webáruház rendszerébe.

A bankkártyával történő vásárlás esetén a rendelés rögtön fizetett státuszba kerül, átutalás illetve utánvét fizetés esetén az adminisztrátor feladata a fizetés kezelése.

API beállítások Meghatározható, melyik országban használnád az eMAG Marketplace-t, ehhez a webáruházban az országot kell kiválasztanod, amely egyben a pénznemet is meghatározza.

A felhasználónév és jelszó a piactér funkciók esetében az azonosításhoz szükséges.

Az eMAG oldalán a bejelentkezéshez használt felhasználónév, jelszó párost kell itt is megadnod.

A Megrendelés visszahívási URL linket a Marketplace fiókban kell beállítanod, az URL segítségével történik a rendelések áttöltése a webáruházba.

Ezt az URL-t a Marketplace fiókban a Felhasználói fiókom / Profil menüben a Technikai részletek fülön tudod beállítani.

A Szerver IP cím mezőben található értékeket az EMAG felületén be kell állítani, csak utána fog tudni működni a kapcsolat a két rendszer között.

Megrendelés beállítások Három különböző rendelés státuszt kell beállítani az alábbiak szerint.

Feldolgozás alatt státuszba kerül a rendelés a Marketplace-ből történő áttöltés során.

Ennél a beállításnál eMAG megrendelés típusú rendelés státuszok közül lehet kiválasztani a használni kívánt megrendelés státuszt.

Futárnak átadva státuszba kell állítani a rendelést abban az esetben, ha a rendeléssel kapcsolatosan mindent leellenőriztél, a rendelés alapján a termékeket megfelelően összekészítetted és a választott futár szolgálatnak a rendelést átadtad.

Ennek hatására az eMAG Marketplacen is megváltozik a rendelés státusza, véglegesített vagyis "finished" státuszra.

Rendelés törölve státuszba akkor érdemes váltani a rendelést, ha eladói elállás történt.

Ebben az esetben a Marketplace fiókban található rendelést automatikusan frissíti a rendszer "canceled" státuszra.

Fizetési és szállítási beállítások A fizetési és szállítási módokat lehet összerendelni az eMAG rendszerében leadott rendelések esetében választott módokkal.

A fizetési módok közül három típust lehet összerendelni: utánvét, átutalás vagy online bankkártyás fizetés.

Szállítási módok esetében ki kell választanod a megfelelő szállítási módot, amit az eMAG Marketplaces rendelések esetén használsz az Unas webáruházban.

Termék beállítások EAN kód Kötelező paraméter az eMAG rendszerében.

Az EAN kód értéke lehet a termék normál áruházi cikkszáma vagy meghatározható külön termék paraméter segítségével is.

Cikkszám használata esetén a termékeket ennek megfelelően kell létrehoznod és a cikkszám lehetőséget kell kiválasztani a legördülő listából a termék beállításokban.

Egyéb esetben a termékekhez egy választott termék paramétert kell létrehozni és beállítani, illetve a listából választani.

Gyártó A Marketplaceben kötelező adat a termék gyártója, amit a termékekhez termék paraméter segítségével lehet beállítani.

Az erre a célra létrehozott gyártó termék paramétert kell kiválasztanod a legördülő listából.

Garancia A termékekre vonatkozó garancia adat szintén egy termék paraméter, amit termékenként kell beállítani és a legördülő listából kiválasztani.

Feldolgozási idő A rendelés feldolgozási idejére vonatkozóan tudod rögzíteni termék szinten az értéket ebben a paraméterben.

eMAGtól érkező termék azonosító Ha a termék még nem létezik az eMAG oldalán, akkor az ottani elbírálást követően kap egy termék azonosítót, ez fog belekerülni ebbe a paraméterbe termék szinten.

Adott terméknél ebbe a paraméterbe nem kell értéket adnod, ez automatikusan fog bekerülni a termékhez.

Fontos! Ha több piactérre is beállítasz kapcsolatot, akkor saját termék azonosító paramétert használj mindegyikhez! Küszöb értékek Az ár érvényesítés minimum és maximum küszöb az eladót védi több szempontból is a Marketplacen történő értékesítéskor.

Termék létrehozásakor van lehetőséged beállítani ezt a küszöb értéket.

Az eMAG Marketplace-en már szereplő termékekhez lehetőséged van ajánlatokat csatolni.

A minimum és maximum ár érvényesítési küszöb a túlárazástól illetve a veszteséges értékesítéstől védi a kereskedőt.

Két beállítás is elérhető ehhez a küszöb értékhez: egyrészt egy globális érték, ami alapvetően minden termékre egységesen vonatkozik, másrészt termékenként akár külön is beállíthatók küszöb értékek, amely a globális értéket automatikusan felülírja, így a termékhez beállított termék paraméter érték jut érvényre.

Példa A küszöb érték paraméterben %-ot lehet megadni, ha pl.

10%-ot akarsz használni, akkor paraméter értékben a terméknél 10 legyen tárolva.

Beállítások mentése és törlése A beállítások mentését követően megjelenik két plusz lapfül, a kategória összerendelés illetve a termék paraméter összerendelés, és külön aktiválhatóak a termékekhez és a megrendelésekhez kapcsolódó funkciók.

A beállítások törlésével minden beállított adat, kategória összerendelés illetve paraméter összerendelés törlésre kerül.

Törlés után nincs lehetőség visszaállítani ezeket az adatokat.

Ha átmenetileg szeretnéd kikapcsolni a funkciót, akkor az eMAG Marketplace használata csúszka segítségével inaktiválhatod azt.

Kategória összerendelés A termékek áttöltésének feltétele a kategória összerendelés.

Ahhoz, hogy össze lehessen rendelni a saját kategóriákat az eMAG kategóriákkal, első lépésben le kell kérdezni ezeket a kategóriákat az eMAG-tól, amely az eMAG adatok lekérdezése gombra kattintva végezhető el.

Így az eMAG fülön láthatóvá válik két plusz információ: Következő adatlekérési lehetőség időpontja illetve az Utoljára lekért kategóriák száma.

A kategória adatok lekérdezését követően lehetőség van arra, hogy az áruházbeli kategóriákat összerendeld az eMAG kategóriákkal.

Először ki kell választanod egy áruházi kategóriát, majd egy eMAG kategóriát, végül a Hozzáad gombra kell kattintanod.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/piacterek-emag-marketplace](https://unas.hu/tudastar/admin/piacterek-emag-marketplace)*
