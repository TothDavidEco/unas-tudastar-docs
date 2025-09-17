# Vásárlók

> **Source:** https://unas.hu/tudastar/api/vasarlok  
> **Crawled:** 2025-09-17T07:59:50.849Z

---

Vásárlók Az áruházadban levő vásárlókat tudod kezelni, le lehet kérni a különböző regisztrált vásárlókhoz tartozó adatokat, de természetesen lehetőséged nyílik újak rögzítésére, valamint a meglévő adatok módosítására, akár törlésére is.

getCustomer A getCustomer végponttal listázhatók az áruházba regisztrált vásárlók, a kérésben meghatározott feltételeknek megfelelően.

Végpont: https://api.unas.eu/shop/getCustomer A getCustomer kérésben láthatod, hogy milyen módon lehet a vásárlókat listázni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Hívásonként egy vásárló lekérdezése esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Hívásonként több vásárló lekérdezése esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra setCustomer A setCustomer végpont használatával tudod a vásárlóidat létrehozni, módosítani illetve törölni a webáruházból.

Végpont: https://api.unas.eu/shop/setCustomer Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setCustomer kérést, melynek válaszát a setCustomer válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Maximum 100 vásárlót tartalmazó hívások esetén: PREMIUM 1000 hívás / óra VIP 3000 hívás / óra Több, mint 100 vásárlót tartalmazó hívások esetén esetén: PREMIUM 30 hívás / óra VIP 90 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/vasarlok](https://unas.hu/tudastar/api/vasarlok)*
