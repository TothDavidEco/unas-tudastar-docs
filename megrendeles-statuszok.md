# Megrendelés státuszok

> **Source:** https://unas.hu/tudastar/api/megrendeles-statuszok  
> **Crawled:** 2025-09-17T08:02:05.262Z

---

Megrendelés státuszok A webáruházban a megrendelések különböző státuszban lehetnek.

A beállítható státuszokat ezekkel a végpontokkal lehet létrehozni, módosítani, törölni.

Egy konkrét megrendelés státuszát lekérdezni és módosítani a getOrder és setOrder végpont segítségével lehet! getOrderStatus A getOrderStatus végponttal listázhatók az áruházban megtalálható megrendelés státuszok, a kérésben meghatározott feltételeknek megfelelően.

Végpont: https://api.unas.eu/shop/getOrderStatus A getOrderStatus kérésben láthatod, hogy milyen módon lehet az megrendelés státuszokat lekérdezni, amire az adatszerkezetnek megfelelő választ kapod.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: PREMIUM 30 hívás / óra VIP 90 hívás / óra setOrderStatus A setOrderStatus végpont segítségével tudod a megrendelés státuszokat létrehozni, módosítani illetve törölni a webáruházadból.

Végpont: https://api.unas.eu/shop/setOrderStatus Az adatszerkezet fejezetben láthatod, hogy milyen módon lehet összeállítani a setOrderStatus kérést, melynek válaszát a setOrderStatus válasz fejezetben találod meg.

A Limitációk pontban leírtakon felül ennél a végpontnál az alábbi limitek élnek: PREMIUM 30 hívás / óra VIP 90 hívás / óra

---

*Original source: [https://unas.hu/tudastar/api/megrendeles-statuszok](https://unas.hu/tudastar/api/megrendeles-statuszok)*
