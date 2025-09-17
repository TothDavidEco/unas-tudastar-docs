# getProductParameter kérés

> **Source:** https://unas.hu/tudastar/api/termek-parameterek-getProductParameter-keres  
> **Crawled:** 2025-09-17T07:59:21.347Z

---

getProductParameter kérés getProductParameter kéréssel listázhatod az áruházban meglévő termék paramétereket.

A kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

Id integer A termék paraméter egyedi azonosítója.

Type enum Meghatározhatod, hogy milyen típusú termék paraméterek jelenjenek meg a GET válaszban.

Használható értékek text Szabad szavas textmore Szabad szavas, többértékű (TAG) enum Értékkészlet enummore Értékkészlet, többértékű num Szám interval Intervallum color Szín color_text Szín és szöveg link Link linkblank Link, új ablakban megnyitva link_text Szöveges link html HTML icon Ikon iconmore Ikon, többértékű pic Kép piclink Kép fájlkezelőből piclinktext Kép fájlkezelőből alternatív szöveggel date Dátum cust_input_text Szövegbeviteli mező a termék részletek oldalon cust_input_select Legördülő menü a termék részletek oldalon cust_input_file Fájlfeltöltő mező a termék részletek oldalon Lang string Adott paraméterhez mentett vásárló felületi nyelvhez kötött tartalom.

Ha nem létezik a kívánt nyelven tartalom, akkor az alap nyelvű szöveg jelenik meg a GET válaszban.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

Az adatszerkezet fejezetben külön badge jelöli a nyelvek szempontjából kezelt adatokat.

---

*Original source: [https://unas.hu/tudastar/api/termek-parameterek-getProductParameter-keres](https://unas.hu/tudastar/api/termek-parameterek-getProductParameter-keres)*
