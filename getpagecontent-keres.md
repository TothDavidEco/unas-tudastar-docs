# getPageContent kérés

> **Source:** https://unas.hu/tudastar/api/tartalmi-elemek-getPageContent-keres  
> **Crawled:** 2025-09-17T08:01:17.018Z

---

getPageContent kérés A getPageContent kérésben határozhatod meg, milyen feltételek alapján szeretnéd lekérni a tartalmi elemeket.

A getPageContent kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer A tartalmi elem egyedi azonosítója.

Type enum A tartalmi elem típusa, csak az itt megjelölt típusú tartalmi elemek szerepelnek majd GET válaszban.

Használható értékek product_offer Termék ajánló form Űrlap image_gallery Képgaléria blog Blog normal Normál Lang string Meghatározhatod, hogy milyen nyelvű tartalmi elemeket szeretnél letölteni.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

PageId integer Plusz oldal egyedi azonosítója.

Csak azok a tartalmi elemek jelennek meg, amelyeket ehhez a plusz oldalhoz rendeltél az áruházadban.

LimitNum integer Ha nem az összes tartalmi elemet szeretnéd letölteni, akkor itt határozhatod meg, hogy hány elem jelenjen meg maximum.

LimitStart integer Ha nem az összes tartalmi elemet szeretnéd letölteni, akkor itt határozhatod meg, hogy hányadik elemtől induljon a tartalmi elemek lekérdezése.

A mezőben pozitív egész számot várunk és csak a LimitNum paraméterrel együtt használható.

---

*Original source: [https://unas.hu/tudastar/api/tartalmi-elemek-getPageContent-keres](https://unas.hu/tudastar/api/tartalmi-elemek-getPageContent-keres)*
