# Raktárkészlet statisztika

> **Source:** https://unas.hu/tudastar/admin/raktarkeszlet-statisztika  
> **Crawled:** 2025-09-17T08:05:36.235Z

---

Raktárkészlet statisztika Igény esetén listaszerű statisztikát kérhetsz le arról, hogy adott időpontra vagy időszakra vonatkozóan a raktárkészlet hogyan alakult.

A lekért statisztika tartalmazza az adott termék cikkszámát, nevét, ha van változata, akkor a változat megnevezését, a raktárkészlet változást az adott időszakra vagy időpontra vonatkozóan, illetve a beszerzési / eladási árat, amennyiben ez korábban definiálva lett a bevételezés során.

Az egyes mezők használatáról: Statisztika típusa - Itt alapvetően a lekérni kívánt statisztika típusát tudod meghatározni, ami vonatkozhat konkrét időpontra vagy valamilyen bővebb időszakra egyaránt.

Készletmozgás típusa - A készletmozgás egy adott áruházban tipikusan kétféle lehet, beszélhetünk bevételezésről és kivételezésről.

A statisztika lekérése során ennél bővebb beállításra is van lehetőség, kivét és bevét esetén specifikálható, hogy az megrendeléshez kapcsolódott-e vagy manuálisan lett változtatva, illetve igény esetén a teljes készlet mozgás is lekérhető (bevét+kivét).

Beszállító megnevezése - Ha ezt a mezőt kitöltöd, akkor a statisztika csak azon adatokat fogja listázni, amelyek készletmozgásánál a beírt beszállító volt definiálva.

Ha nem szeretnél itt szűrést, akkor ezt a mezőt hagyd üresen.

Ebben a mezőben csak egy beszállító adható meg.

Raktár megnevezése - Ha ezt a mezőt kitöltöd, akkor a statisztika csak azon adatokat fogja listázni, amelyek készletmozgásánál az itt meghatározott raktár volt definiálva.

Ha nem szeretnél itt szűrést, akkor ezt a mezőt hagyd üresen.

Ebben a mezőben csak egy raktárat lehet megadni.

Megjegyzés - Hasonlóan az előző pontokhoz, a megjegyzés mezőben megadott érték alapján is lehet szűkíteni a listát, egy érték megadása lehetséges.

Azonos cikkszámú és változatú raktármozgások összevonása - Igény esetén az azonos cikkszámú és változatú termékek raktármozgását össze lehet vonni, így ténylegesen egy adott cikkszámú vagy változatú tétel egy sort fog jelenteni a kinyert statisztikában.

Ellenkező esetben minden raktár mozgás külön sorban szerepel.

Kezdeti időpont - Amennyiben a statisztikát egy adott időszakra szeretnéd lekérni, akkor itt adható meg az intervallum kezdeti időpontja, pl.

2020.12.01., az óra és perc kitöltése nem kötelező.

Záró időpont - Amennyiben a statisztikát egy adott időszakra szeretnéd lekérni, akkor itt adható meg az intervallum záró időpontja, pl.

2020.12.31., az óra és perc kitöltése nem kötelező.

Időpont - Amennyiben a statisztikát egy adott időpontra szeretnéd lekérni, akkor itt lesz megadható a konkrét dátum (pl.

2020.12.31).

Ha minden szükséges szűrési feltételt beállítottál, akkor kattints jobb oldalt felül a Keresés gombra, ezt követően kilistázásra kerül a beállítások függvényében a raktárral kapcsolatos statisztika.

Az adott tétel sorában a Raktár gombra kattintva elnavigálhatsz az adott termék raktár kezelésének beállításaihoz.

Példa: Amennyiben egy adott cikkszámú termékből 2 db lett beszerezve és ezek beszerzési ára 10000 Ft/db, akkor a statisztikában az mínusz előjellel fog szerepelni összegezve a mennyiséget (-20000).

Az előjel azért mínusz, mert ez a vállalkozás számára kiadás.

Amikor ebből a termékből eladásra kerül 1 db 12000 Ft áron, akkor ez plusz előjellel fog megjelenni, hiszen ez bevétel lesz.

Ha az azonos cikkszámú és változatú raktármozgások összevonása opció bekapcsolásra kerül, akkor ennek a cikkszámú terméknek egyetlen értéke lesz a beszerzési / eladási ár oszlopban: -20000+12000=-8000.

Statisztika exportálása Ebben a menüpontban le tudod tölteni az előző pontban lekért táblázatot, ami tartalmazza az adott beállítások függvényében a raktárkészletre vonatkozó statisztikai adatokat.

Többféle formátumban tudod kimenteni az adatokat, igény esetén tömörítheted is azt.

Adatbázis mezők Cikkszám - A statisztikában érintett termék cikkszáma.

Termék Név - A statisztikában érintett termék megnevezése.

Választható Tulajdonság 1, Választható Tulajdonság 2, Választható Tulajdonság 3 - Amennyiben a termékhez van változat definiálva, úgy a változat megnevezése látható itt.

Készletmozgás - A statisztikában érintett termék tényleges készlet mozgása, ez lehet pozitív vagy negatív előjelű is.

Beszerzési Ár - Bevét esetén negatív előjelű, kivét esetén pozitív előjelű, ha az azonos cikkszámú és változatú termékek raktármozgása összevonásra kerül, akkor a bevét és kivét összege.

Beszállító - Ha állítottál be szűrést beszállítóra, akkor ennek a megnevezése.

Raktár neve - Ha állítottál be szűrést raktár névre vonatkozóan, akkor ide kerül a raktár megnevezése.

Megjegyzés - Ha volt szűrés / szűkítés megjegyzésre vonatkozóan, akkor ennek az értéke kerül ebbe a mezőbe.

Dátum - Az adott tétel esetén az utolsó raktár mozgás dátuma.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/raktarkeszlet-statisztika](https://unas.hu/tudastar/admin/raktarkeszlet-statisztika)*
