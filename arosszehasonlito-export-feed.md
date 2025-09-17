# Árösszehasonlító export, Feed

> **Source:** https://unas.hu/tudastar/admin/arosszehasonlito-export-feed  
> **Crawled:** 2025-09-17T08:10:31.757Z

---

Árösszehasonlító export, Feed Különböző ár összehasonlító és egyéb ilyen jellegű oldalak mind saját formátumú adatbázist használnak.

Amennyiben itt bekapcsolod az automata export funkciót, akkor a lent megjelenő ár összehasonlító oldalak a saját formátumukban kérhetik le az áruházba feltöltött termékeid adatbázisát.

Így könnyedén megjelenhetnek termékeid más oldalakon is.

Ha megtaláltad a kívánt formátumot, akkor bekapcsolás után regisztrálnod szükséges az adott árösszehasonlító oldalra és a lent megjelenő URL-eket kell átadnod a külső oldalnak a lekéréshez.

Ezeket a külső feedeket az adott szolgáltató IP címeiről lehetséges elérni.

Minden formátumban maximum napi 10 lekérés lehetséges, ezen felüli kérések esetén a rendszerünk már nem generál adatbázist.

Ez a maximum napi frissítésű ár összehasonlító oldalak számára bőségesen elegendő, de megakadályozza az esetleges illetéktelen manipulációkat.

Ügynökségi IP: Bizonyos formátumok esetén használható az ügynökségi IP funkció.

Ez azt jelenti, hogy ha valaki más kezeli a hirdetéseid és hozzá szeretne férni a termék feedhez, akkor ha kitöltésre kerül ez a mező, akkor arról az IP címről ők is hozzáférnek az adatfájlhoz.

Ezzel könnyedén megvizsgálhatják az adatokat a hirdetés kezelőbe való feltöltés előtt.

Ügyfélszolgálat Ha valamilyen árösszehasonlító formátumot nem találsz, kérjük vedd fel a kapcsolatot ügyfélszolgálatunkkal! Speciális adatok Vannak olyan speciális adatok, amiket a kiválasztott árösszehasonlító oldal külön kérhet.

Ezeket rendszerünkben plusz adat vagy paraméter formájában kell létrehoznod.

Plusz adat vagy paraméter létrehozásáról részletesebben a Beállítások / Termék beállítások menüpontban olvashatsz.

Ilyen speciális adatok lehetnek például a Szállítási Idő, Szállítási Költség, Gyártó, Gyártói referencia, Garancia, Kategória azonosító.

Speciálisabb esetben (pl.

könyveknél) ilyen adatok lehetnek a Szerző, Kiadó, Kiadás éve, Oldalszám, ISBN.

A különböző ár összehasonlító oldalak más-más adatot várnak és fogadnak el, így nem minden paraméter használható minden feed formátum esetén.

Összegyűjtöttük azonban azokat a paramétereket, amelyek mindegyik szolgáltatónál működnek, csak a szolgáltató megnevezésével kell a paraméter nevét kibővíteni, amit a feed linkben is láthatsz (pl.

arukereso.hu Szállítási idő, vatera.hu Szállítási idő, argep.hu Szállítási idő stb.).

Használható közös paraméterek Szállítási költség, Szállítási idő, Gyártó, Export név, Export leírás, Export ár szorzó, Export ár, Export kategória, Export kép, EAN, Gender A speciális adatok létrehozásának folyamata: 1.

Létre kell hoznod a termék plusz adatokat vagy termék paramétereket a Beállítások / Termék beállítások menüpontban.

Minden egyes terméknél értéket kell adnod ezeknek a plusz adatoknak, paramétereknek, akár egyesével az adminisztrációs felületen vagy adatbázis export-import segítségével.

Minden egyes árösszehasonlító oldal más és más értéket vár pl.

a szállítási idő vagy szállítási költség értékének meghatározása során, erről minden esetben javasolt a külső oldallal egyeztetni.

Ha ezek a speciális adatok megadásra kerültek a termékeknél, akkor automatikusan bekerülnek az exportált adatbázisba.

Irány a funkció

---

*Original source: [https://unas.hu/tudastar/admin/arosszehasonlito-export-feed](https://unas.hu/tudastar/admin/arosszehasonlito-export-feed)*
