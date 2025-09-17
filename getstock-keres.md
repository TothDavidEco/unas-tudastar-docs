# getStock kérés

> **Source:** https://unas.hu/tudastar/api/raktarkeszlet-getStock-keres  
> **Crawled:** 2025-09-17T07:58:40.354Z

---

getStock kérés GET kérésben határozhatod meg, milyen feltételek alapján szeretnéd a raktárkészlet információkat lekérni.

A GET kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer A termék egyedi azonosítója.

Ha ezt használod, akkor az Sku értéket figyelmen kívül hagyjuk.

Sku string A termék cikkszáma.

Vesszővel elválasztva több cikkszám is megadható, így több termék is lekérdezhető.

Variant1, Variant2, Variant3 string Meghatározhatod, hogy a termék közös raktárkészletét szeretnéd-e visszakapni a getStock válaszban vagy ha változatonként kezeled a raktárkészletet, akkor egy konkrét változat kombináció készletét kérdezheted le.

LimitNum integer Ha nem az összes termék raktárkészletét szeretnéd letölteni, akkor ebben a mezőben meghatározhatod, hogy mennyi termék készlete kerüljön letöltésre.

LimitStart integer Ha nem az összes termék raktárkészletét szeretnéd letölteni, akkor ebben a mezőben meghatározhatod, hányadik terméktől induljon a raktárkészlet lekérés.

Pozitív egész számot várunk, csak a LimitNum paraméterrel együtt használható.

TimeStart unix timestamp A mezőben meghatározott időbélyeg után bekövetkezett készletmozgások jelennek meg a válaszban.

Fontos, hogy csak azon termékek szerepelnek a válaszban, melyeknél volt készletmozgás az adott időszakban!

---

*Original source: [https://unas.hu/tudastar/api/raktarkeszlet-getStock-keres](https://unas.hu/tudastar/api/raktarkeszlet-getStock-keres)*
