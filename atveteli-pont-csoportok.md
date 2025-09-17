# Átvételi pont csoportok

> **Source:** https://unas.hu/tudastar/api/atveteli-pont-csoportok  
> **Crawled:** 2025-09-17T08:03:25.075Z

---

Átvételi pont csoportok Az áruházban található szállítási módokhoz tartozhatnak bizonyos esetekben szállítási pontok, melyeket csoportokba sorolunk.

Logikailag külön egységet jelentenek a webáruházban ezek a csoportok, így az API-n keresztül is külön lehet kezelni őket.

Így a getDeliveryPointGroup végponttal tudsz átvételi pont csoportokat lekérdezni, míg a setDeliveryPointGroup használatával lehet létrehozni vagy módosítani pontcsoportot a webáruházban.

getDeliveryPointGroup Az alábbi végpont visszaadja a kérésében meghatározott feltételeknek megfelelő átvételi pont csoportokat.

Végpont: https://api.unas.eu/shop/getDeliveryPointGroup A getDeliveryPointGroup kérésben láthatod, hogy milyen módon lehet a csoportokat listázni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Hívásonként egy átvételi pont lekérdezése esetén: PREMIUM 500 hívás / óra VIP 1500 hívás / óra Hívásonként több átvételi lekérdezése esetén: PREMIUM 5 hívás / óra VIP 15 hívás / óra setDeliveryPointGroup A setDeliveryPointGroup végpont segítségével átvételi pontokat tudsz a webáruházadban létrehozni, módosítani illetve törölni.

Végpont: https://api.unas.eu/shop/setDeliveryPointGroup Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setDeliveryPoint kérést, melynek a válaszát a setDeliveryPoint válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: Maximum 100 átvételi pontot tartalmazó hívások esetén: PREMIUM 500 hívás / óra VIP 1500 hívás / óra Több, mint 100 átvételi pontot tartalmazó hívások esetén esetén: PREMIUM 5 hívás / óra VIP 10 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/atveteli-pont-csoportok](https://unas.hu/tudastar/api/atveteli-pont-csoportok)*
