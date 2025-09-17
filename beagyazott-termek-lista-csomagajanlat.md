# Beágyazott termék lista - csomagajánlat

> **Source:** https://unas.hu/tudastar/design/beagyazott-termek-lista-csomagajanlat  
> **Crawled:** 2025-09-17T08:14:45.839Z

---

Beágyazott termék lista - csomagajánlat A csomagajánlat termék lista sablonjában a Beágyazott elemek > Termék lista sablon mezőit teljes mértékig fel lehet használni, illetve emellett vannak olyan mezők, amelyek csak ebben a sablonban adnak vissza értéket.

A sablonhoz tartozó fájl: embed_package_offer_items_1.html package_offer_id Az adott csomagajánlat azonosítóját adja vissza.

{{ package_offer_id }} package_offer_items Az adott csomagajánlathoz tartozó termékek tömbjét adja vissza.

Ez a tömb csak a csomagajánlathoz kapcsolódó adatokat tartalmazza.

{% for product in package_offer_items %} .....

{% endfor %} product.quantity Az adott termék darabszámát adja vissza, hogy a csomagajánlatban hány darab szerepel.

{{ product.quantity }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.discount Az adott termékhez tartozó kedvezmény mértékét(összeg vagy százalék)/kedvezményes árát adja vissza.

Ezt az adott csomagajánlat adatlapján lehet beállítani a Árképzés típusa beállítással.

{{ product.discount }}

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-termek-lista-csomagajanlat](https://unas.hu/tudastar/design/beagyazott-termek-lista-csomagajanlat)*
