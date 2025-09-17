# getCategory kérés

> **Source:** https://unas.hu/tudastar/api/kategoriak-getCategory-keres  
> **Crawled:** 2025-09-17T07:59:37.224Z

---

getCategory kérés GET kérésben határozhatod meg, milyen feltételek alapján szeretnéd a kategória információkat lekérni.

A GET kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer Kategória egyedi azonosítója.

Name string Kategória neve.

Parent integer Szülőkategória azonosítója.

TimeStart unix timestamp Az ebben a mezőben meghatározott időpont után módosult kategóriák listázása.

TimeEnd unix timestamp Az ebben a mezőben meghatározott időpont előtt módosult kategóriák listázása.

DateStart date Az ebben a mezőben meghatározott dátum után módosult kategóriák listázása, elvárt formátum: YYYY.MM.DD.

DateEnd date Az ebben a mezőben meghatározott dátum előtt módosult kategóriák listázása, elvárt formátum: YYYY.MM.DD.

ContentType enum A kéréshez meghatározható adatlekérési szint, alapértelmezetten NORMAL szintű lekérés történik.

Használható értékek minimal gyors lekérés, minimális kategória adatokkal normal normál kategória lista, a leggyakrabban használt adatokkal full teljes kategória lista, az összes kategória adattal.

Abban az esetben érdemes ezt használni, ha tényleg minden kategória adatra szükséged van.

LimitNum Meghatározhatod, hogy mennyi kategóriát szeretnél listázni.

LimitStart Ha nem az összes kategóriát szeretnéd a GET válaszban szerepeltetni, itt határozhatod meg, hogy hányadik kategóriától induljon a letöltés.

Pozitív egész szám, csak a LimitNum paraméterrel együtt használható.

History Lekérdezheted a kategória előzményeket.

Használható értékek yes no Lang string Meghatározhatod, hogy milyen nyelvű kategória adatokat szeretnél letölteni.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

Az adatszerkezet fejezetben külön badge jelöli a nyelvek szempontjából kezelt adatokat.

---

*Original source: [https://unas.hu/tudastar/api/kategoriak-getCategory-keres](https://unas.hu/tudastar/api/kategoriak-getCategory-keres)*
