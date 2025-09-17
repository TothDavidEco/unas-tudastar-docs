# getDeliveryPointGroup kérés

> **Source:** https://unas.hu/tudastar/api/atveteli-pont-csoportok-getDeliveryPointGroup-keres  
> **Crawled:** 2025-09-17T08:03:27.331Z

---

getDeliveryPointGroup kérés getDeliveryPointGroup kérésben határozhatod meg, milyen feltételek alapján szeretnéd az átvételi pontokat lekérni.

A getDeliveryPointGroup kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

A kérésben szereplő feltételek kombinálhatók.

Id integer string Átvételi pont csoport azonosítója.

Name string Átvételi pont csoport neve.

Type enum Átvételi pont csoport típusa.

Ezzel a paraméterrel szűrhető, hogy saját vagy külső féltől származó átvételi pont csoportok jelenjenek meg a GET válaszban.

Használható értékek own Saját átvételi pontok thirdparty Külső féltől származó átvételi pontok

---

*Original source: [https://unas.hu/tudastar/api/atveteli-pont-csoportok-getDeliveryPointGroup-keres](https://unas.hu/tudastar/api/atveteli-pont-csoportok-getDeliveryPointGroup-keres)*
