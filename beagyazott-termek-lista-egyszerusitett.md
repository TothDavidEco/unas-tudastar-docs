# Beágyazott termék lista - egyszerűsített

> **Source:** https://unas.hu/tudastar/design/beagyazott-termek-lista-egyszerusitett  
> **Crawled:** 2025-09-17T08:14:48.084Z

---

Beágyazott termék lista - egyszerűsített Ez a sablon a végtelen görgetés és az AJAX alapú szűrés megvalósításához szükséges.

Ennek segítségével csak a konkrét beágyazott termék lista kerül betöltésre a megfelelő elembe, nincsenek felesleges tartalmak amik megjelenhetnek.

Ez a beágyazott terméklista vagy tartalmaz tényleges termékeket vagy üres és ekkor csak az ehhez tartozó szöveg jelenik meg.

A sablonhoz tartozó fájl: embed_product_list_brief_1.html product_list A termék lista tartalmát adja vissza.

A termék lista a Beágyazott termék lista sablon alapján tölt be.

{{ product_list }} no_product Csak akkor igaz a feltétel, ha nincs termék ebben a beágyazott termék listában.

{% if no_product %} .....

{% endif %} text.no_product A nincs ilyen termék szöveget adja vissza.

{{ text.no_product }} Nincs ilyen termék

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-termek-lista-egyszerusitett](https://unas.hu/tudastar/design/beagyazott-termek-lista-egyszerusitett)*
