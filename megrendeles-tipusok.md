# Megrendelés típusok

> **Source:** https://unas.hu/tudastar/api/megrendeles-tipusok  
> **Crawled:** 2025-09-17T08:03:09.212Z

---

Megrendelés típusok A webáruházban a megrendelések különböző típusúak lehetnek.

A beállítható típusokat ezekkel a végpontokkal lehet létrehozni, módosítani, törölni.

Nem összekeverendő a megrendelés státuszokkal, melyek API dokumentációja itt érhető el! Egy konkrét megrendelés típusát lekérdezni és módosítani a getOrder és setOrder végpont segítségével lehet! getOrderType A getOrderType végponttal listázhatók az áruházban megtalálható megrendelés típusok, a kérésben meghatározott feltételeknek megfelelően.

Végpont: https://api.unas.eu/shop/getOrderType A getOrderType kérésben láthatod, hogy milyen módon lehet az megrendelés típusokat lekérdezni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: PREMIUM 30 hívás / óra VIP 90 hívás / óra setOrderType A setOrderType végpont segítségével tudod a megrendelés típusokat létrehozni, módosítani illetve törölni a webáruházadból.

Végpont: https://api.unas.eu/shop/setOrderType Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setOrderType kérést, melynek válaszát a setOrderType válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: PREMIUM 30 hívás / óra VIP 90 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/megrendeles-tipusok](https://unas.hu/tudastar/api/megrendeles-tipusok)*
