# Kategóriák

> **Source:** https://unas.hu/tudastar/api/kategoriak  
> **Crawled:** 2025-09-17T07:59:34.953Z

---

Kategóriák Áruházadban a termékek legalább egy kategóriában kell, hogy szerepeljenek.

A kategóriák a termékektől teljesen független logikai egységek, saját névvel, képpel, szövegelemekkel stb.

Az itt látható végpontok használatával az API-n keresztül ezen kategóriákat tudod kezelni: a többi entitáshoz hasonlóan létrehozni, módosítani, törölni tudod őket.

getCategory Az getCategory végpont visszaadja a kérésben meghatározott feltételeknek megfelelő kategóriák adatait.

Végpont: https://api.unas.eu/shop/getCategory A getCategory kérésben láthatod, hogy milyen módon lehet a kategóriákat listázni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Hívásonként egy kategória lekérdezése esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Hívásonként több kategória lekérdezése esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra setCategory A setCategory végpont segítségével különböző kategóriákat hozhatsz létre.

Ezen felül ezzel tudod módosítani illetve törölni a kategóriákat.

Végpont: https://api.unas.eu/shop/setCategory Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setCategory kérést, melynek válaszát a setCategory válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Maximum 100 kategóriát tartalmazó hívások esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Több, mint 100 kategóriát tartalmazó hívások esetén esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/kategoriak](https://unas.hu/tudastar/api/kategoriak)*
