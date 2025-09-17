# getPage kérés

> **Source:** https://unas.hu/tudastar/api/plusz-menuk-oldalak-getPage-keres  
> **Crawled:** 2025-09-17T08:01:01.073Z

---

getPage kérés getPage kérésben határozhatod meg, milyen feltételek alapján szeretnéd lekérni a plusz menüket, oldalakat.

A getPage kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer Az oldal egyedi azonosítója.

Lang string Meghatározhatod, hogy milyen nyelvű oldalakat szeretnél letölteni.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

ContentId integer Az ebben a mezőben szereplő tartalmi elemhez tartozó oldalakat, menüpontokat kérdezheted le.

Ehhez a tartalmi elem egyedi azonosítóját kell használnod.

ParentId integer Ha a tartalmak hierarchikusan kerültek kiépítésre, a szülő elemre hivatkozva lekérheted az alá tartozó gyerek elemeket, ehhez a szülő elem egyedi azonosítóját használd.

LimitNum integer Amennyiben csak bizonyos számú oldalt szeretnél lekérni, itt adhatod meg a limit értéket.

LimitStart integer Meghatározhatod, hogy hányadik oldaltól induljon az oldalak, menük lekérése.

Darabszámot, azaz pozitív egész számot várunk ebbe a mezőbe és csak a LimitNum paraméterrel együtt használható.

---

*Original source: [https://unas.hu/tudastar/api/plusz-menuk-oldalak-getPage-keres](https://unas.hu/tudastar/api/plusz-menuk-oldalak-getPage-keres)*
