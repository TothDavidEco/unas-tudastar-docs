# Átvételi pontok

> **Source:** https://unas.hu/tudastar/api/atveteli-pontok  
> **Crawled:** 2025-09-17T08:03:40.900Z

---

Átvételi pontok Az átvételi pont csoportok létrehozása illetve kezelése önmagában nem elegendő.

Szükség van az áruházban ezen csoportok alá átvételi pontokat létrehozni, módosítani és esetleg törölni, hogy a vásárlóid mindig az aktuális átvételi pontok közül tudjanak választani a megrendelési folyamat során.

getDeliveryPoint Az alábbi végpont visszaadja a kérésében meghatározott feltételeknek megfelelő átvételi pontokat.

Végpont: https://api.unas.eu/shop/getDeliveryPoint A getDeliveryPoint kérésben láthatod, hogy milyen módon lehet a átvételi pontokat listázni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Hívásonként egy átvételi pont lekérdezése esetén: PREMIUM 500 hívás / óra VIP 1500 hívás / óra Hívásonként több átvételi lekérdezése esetén: PREMIUM 5 hívás / óra VIP 15 hívás / óra setDeliveryPoint A setDeliveryPoint végpont segítségével átvételi pontokat tudsz a webáruházadban létrehozni, módosítani illetve törölni.

Végpont: https://api.unas.eu/shop/setDeliveryPoint Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setDeliveryPoint kérést, melynek a válaszát a setDeliveryPoint válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Maximum 100 átvételi pontot tartalmazó hívások esetén: PREMIUM 500 hívás / óra VIP 1500 hívás / óra Több, mint 100 átvételi pontot tartalmazó hívások esetén esetén: PREMIUM 5 hívás / óra VIP 10 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/atveteli-pontok](https://unas.hu/tudastar/api/atveteli-pontok)*
