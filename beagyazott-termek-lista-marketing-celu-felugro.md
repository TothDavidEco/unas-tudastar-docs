# Beágyazott termék lista - marketing célú felugró

> **Source:** https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu-felugro  
> **Crawled:** 2025-09-17T08:14:54.865Z

---

Beágyazott termék lista - marketing célú felugró A marketing célú felugró termék lista sablonjában a Beágyazott elemek > Termék lista sablon mezőit teljes mértékig fel lehet használni, illetve emellett vannak olyan mezők, amelyek csak ebben a sablonban adnak vissza értéket.

A sablonhoz tartozó fájl: embed_product_list_marketing_popup_1.html product.popup_redirect_to_details Csak akkor igaz a feltétel, ha az adott termék valamilyen oknál fogva nem helyezhető kosárba egy lépésben, csak a hozzá tartozó termék részletek oldalról.

{% if product.popup_redirect_to_details %} .....

{% endif %} product.popup_button_text Az adott terméknél megjelenő gomb feliratát adja vissza.

Ez függ attól, hogy milyen felugró ablakban jelenik meg a termék és mit lehet tenni az adott gombbal.

{{ product.popup_button_text }} product.popup_cart_onclick Az adott terméknél megjelenő gomb onclick attribútum értékét adja vissza.

{{ product.popup_cart_onclick }}

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu-felugro](https://unas.hu/tudastar/design/beagyazott-termek-lista-marketing-celu-felugro)*
