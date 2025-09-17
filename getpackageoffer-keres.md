# getPackageOffer kérés

> **Source:** https://unas.hu/tudastar/api/csomagajanlatok-getPackageOffer-keres  
> **Crawled:** 2025-09-17T08:03:59.136Z

---

getPackageOffer kérés getPackageOffer kérésben határozhatod meg, hogy milyen feltételek alapján szeretnéd az csomagajánlatokat lekérni.

A getPackageOffer kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

Id integer Azonosító alapján le tudsz kérni egy vagy több csomagajánlatot.

Ha többet szeretnél lekérdezni, akkor vesszővel elválasztva sorold fel az azonosítókat.

Active enum Az aktív vagy inaktív csomagajánlatokat tudod lekérni ennek segítségével.

Name string Konkrét név alapján kérhetsz le egy csomagajánlatot.

Lang string Lekérdezhetőek a csomagajánlat fordításai is.

Ha nincs lefordítva az ajánlathoz tartozó szöveges tartalom, akkor a webáruház alapnyelvén jelenik meg az ajánlat a válaszban.

Ezen attribútum használatával csak a szöveges tartalmak jelennek meg a válaszban!

---

*Original source: [https://unas.hu/tudastar/api/csomagajanlatok-getPackageOffer-keres](https://unas.hu/tudastar/api/csomagajanlatok-getPackageOffer-keres)*
