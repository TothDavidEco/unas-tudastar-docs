# getCart kérés

> **Source:** https://unas.hu/tudastar/design/js-api-cart-request  
> **Crawled:** 2025-09-17T08:15:13.179Z

---

getCart kérés A getCart kéréssel tudod lekérdezni az aktuális munkamenetben a kosár tartalmát.

A többi JavaScript hívással ellentétben ennek nincs rendes megfelelője a normál API-nál, hiszen futásidőben ez az adat csak lokálisan elérhető.

<script> UNAS.getCart(function(result) { // TODO }); </script> lang string Meghatározhatod, hogy milyen nyelvű termék adatokat szeretnél letölteni.

A nyelvet az ISO 639-1 szabvány szerinti két karakteres kóddal kell meghatározni (pl.: hu, en, de).

---

*Original source: [https://unas.hu/tudastar/design/js-api-cart-request](https://unas.hu/tudastar/design/js-api-cart-request)*
