# setProductDB kérés

> **Source:** https://unas.hu/tudastar/api/termekek-setProductDB-keres  
> **Crawled:** 2025-09-17T07:59:12.310Z

---

setProductDB kérés A végpont segítségével tudsz feltölteni adatbázis használatával, tömegesen termék adatokat, így módosítva vagy létrehozva termékeket az áruházban.

Url string Az importálandó termékadatbázis eléréséhez szükséges teljes URL.

DB base64 encoded string Az importálandó adatbázis base64 encode-olva.

Akkor használható, ha nincs URL a setProductDB kérésben.

DelType enum A termék adatbázis importálása előtt mely adatok törlődjenek.

Használható értékek no Semmi se törlődjön product Csak a termékek törlődjenek all A termékek és a kategóriák teljes törlése inverse Fordított import folyamat, az adatbázisban szereplő termékek törlődnek.

Lang string Meghatározhatod, milyen nyelven szeretnéd visszatölteni a szöveges adatokat.

A nem szöveges adatokat és a kategória neveket a rendszer figyelmen kívül hagyja.

A nyelv ISO 639-1 szabvány szerinti két karakteres kódját kell használnod (pl.: hu, en, de).

---

*Original source: [https://unas.hu/tudastar/api/termekek-setProductDB-keres](https://unas.hu/tudastar/api/termekek-setProductDB-keres)*
