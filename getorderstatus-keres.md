# getOrderStatus kérés

> **Source:** https://unas.hu/tudastar/api/megrendeles-statuszok-getOrderStatus-keres  
> **Crawled:** 2025-09-17T08:02:07.540Z

---

getOrderStatus kérés getOrderStatus kérésben határozhatod meg, hogy milyen feltételek alapján szeretnéd a megrendelés státuszokat listázni.

A getOrderStatus kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer Az egyedi azonosítója alapján kérdezhetsz le egy státuszt.

Type enum Csak a meghatározott típusú rendelés státuszok fognak szerepelni a válaszban.

használható értékek open_normal Normál nyitott close_ok Sikeresen lezárult close_fault Sikertelenül lezárult open_prepare Feldolgozáson kívüli

---

*Original source: [https://unas.hu/tudastar/api/megrendeles-statuszok-getOrderStatus-keres](https://unas.hu/tudastar/api/megrendeles-statuszok-getOrderStatus-keres)*
