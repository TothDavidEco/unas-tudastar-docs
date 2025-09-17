# getOrder kérés

> **Source:** https://unas.hu/tudastar/design/js-api-order-request  
> **Crawled:** 2025-09-17T08:15:19.912Z

---

getOrder kérés A getOrder kérés segítségével lekérheted az aktuális munkamenetben utoljára leadott rendelés adataid.

A getOrder kérés válasz formátumáról az adatszerkezet fejezetben olvashatsz.

<script> UNAS.getOrder(function(result) { // TODO },{lang:'[lang]'}); </script> Fontos! Csak akkor kapunk választ a kérésre, ha az aktuális munkamenetben volt leadva rendelés! lang enum A megrendelés nyelvét vezérli.

Ha nem adod meg, úgy alapértelmezetten a vásárló nyelvén adja vissza a rendelés adatait, amilyen nyelven leadta azt.

Használható értékek base A webáruházban beállított alap nyelv.

customer A nyelv, amin a vásárló leadta a megrendelést.

---

*Original source: [https://unas.hu/tudastar/design/js-api-order-request](https://unas.hu/tudastar/design/js-api-order-request)*
