# Beágyazott termék lista - marketing célú

> **Source:** https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu  
> **Crawled:** 2025-09-17T08:14:52.580Z

---

Beágyazott termék lista - marketing célú A marketing célú termék lista sablonjában a Beágyazott elemek > Termék lista sablon mezőit teljes mértékig fel lehet használni, illetve emellett vannak olyan mezők, amelyek csak ebben a sablonban adnak vissza értéket.

A sablonhoz tartozó fájl: embed_product_list_marketing_1.html product.popup_redirect_to_details Csak akkor igaz a feltétel, ha az adott termék valamilyen oknál fogva nem helyezhető kosárba egy lépésben, csak a hozzá tartozó termék részletek oldalról.

{% if product.popup_redirect_to_details %} .....

{% endif %} product.popup_button_text Az adott terméknél megjelenő gomb feliratát adja vissza.

Ez függ attól, hogy milyen felugró ablakban jelenik meg a termék és mit lehet tenni az adott gombbal.

{{ product.popup_button_text }} product.popup_cart_onclick Az adott terméknél megjelenő gomb onclick attribútum értékét adja vissza.

{{ product.popup_cart_onclick }} text.gift_on_details_sub_text A termék részletek oldalán lévő ajándék szekció alcímét adja vissza.

{{ text.gift_on_details_sub_text }} Ha kosárba helyezi a terméket, akkor a kosár oldalon az alábbi termékek közül választhat ajándékot:

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu](https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu)*
