# Raktárkészlet

> **Source:** https://unas.hu/tudastar/api/raktarkeszlet  
> **Crawled:** 2025-09-17T07:58:38.060Z

---

Raktárkészlet Az áruházban az egyes termékekhez rögzített, azoknál kezelt készlet információt tudod az API ezen végpontjain keresztül módosítani illetve lekérni.

Tudsz új készlet bejegyzést rögzíteni, meglévőt módosítani, valamint információt lekérni az aktuális állapotról.

getStock Az alábbi végpont visszaadja a kérésében meghatározott feltételeknek megfelelő raktárkészlet adatokat.

Végpont: https://api.unas.eu/shop/getStock A getStock kérésben láthatod, hogy milyen módon lehet a készletinformációkat listázni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Hívásonként egy termék lekérdezése esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Hívásonként több termék lekérdezése esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra setStock A setStock végpont segítségével különböző készlet információ változásokat szúrhatsz be a webáruházadhoz, valamint meglévő készlet bejegyzéseket tudsz módosítani.

Végpont: https://api.unas.eu/shop/setStock Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setStock kérést, melynek a válaszát a setStock válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Maximum 100 terméket tartalmazó hívások esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Több, mint 100 terméket tartalmazó hívások esetén esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/raktarkeszlet](https://unas.hu/tudastar/api/raktarkeszlet)*
