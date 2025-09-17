# Belépés nagykereskedőként oldaltartalom

> **Source:** https://unas.hu/tudastar/design/belepes-nagykereskedokent-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:25.199Z

---

Belépés nagykereskedőként oldaltartalom A nagykereskedői beléptetés során egy belépő felület fogadja a látogatót, amin a belépésen és esetleges regisztráción valamint nyelvváltáson kívül nincs másra lehetőség.

A sablonban felhasználhatók a Oldaltartalmak > Belépés sablon mezői illetve van egyedi mező is, ami csak ennél a sablonnál jelenik meg.

A sablonhoz tartozó fájl: content_login_wholesale_1.html A nagykereskedői beléptető oldal azt a célt szolgálja, hogy a vásárló ne lássa az áruház felületét egészen addig, amíg be nem lépett az áruházba.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont Vásárló lapfül Belépés szekciójában van lehetőséged bekapcsolni a Belépés nélkül csak egy belépő ablak látszik beállítás segítségével.

Itt az Igen és azIgen, de regisztrálni lehessen opciókkal jelenik meg az áruháznál érkezéskor egy beléptető felület.

wholesale_reg Csak akkor igaz a feltétel, ha engedélyezve van a nagykereskedői beléptetés mellett a regisztráció.

Ezt a Beállítások / Alapbeállítások menüpont alatti Vásárló lapfül Belépés szekciójában szereplő Belépés nélkül csak egy belépő ablak látszik (A látogatók csak belépés után láthatják az áruházat, a keresőmotorok az áruházat nem térképezhetik fel) beállítással van lehetőséged vezérelni.

Itt az Igen, de regisztrálni lehessen opció engedélyezi a regisztrációt.

{% if wholesale_reg %} .....

{% endif %}

---

*Original source: [https://unas.hu/tudastar/design/belepes-nagykereskedokent-oldaltartalom](https://unas.hu/tudastar/design/belepes-nagykereskedokent-oldaltartalom)*
