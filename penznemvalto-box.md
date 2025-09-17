# Pénznemváltó box

> **Source:** https://unas.hu/tudastar/design/penznemvalto-box  
> **Crawled:** 2025-09-17T08:11:59.799Z

---

Pénznemváltó box A pénznemváltó boxban beállíthatod a vásárlói felületen megjelenő és a működés során használt pénznemet.

Ebben a listában csak azok a pénznemek jelennek meg, amelyeket az adminisztrációs felületen a Beállítások / Pénznemek, Árkijelzés / Pénznemek menüpont alatt hozzáadtál az áruházadhoz.

A box megjelenéséhez szükséges, hogy legalább kettő pénznem be legyen állítva, így azok között lehetőség van váltani.

A sablonhoz tartozó fájl: box_currency_1.html form_start A pénznemváltó működéséhez szükséges űrlap elem nyitó tag-et adja vissza.

{{ form_start }} form_end A pénznemváltó működéséhez szükséges űrlap elem lezáró tag-et adja vissza.

{{ form_end }} on_change A pénznemváltó működéséhez szükséges onchange eseményt adja vissza.

{{ on_change }} base_currency_selected Csak akkor igaz a feltétel, ha az áruházban beállított alapértelmezett pénznem van kiválasztva.

{% if base_currency_selected %} .....

{% endif %} base_currency_name Az áruházban alapértelmezettként beállított pénznem nevét adja vissza.

{{ base_currency_name }} currencies Az áruházban beállított pénznemek tömbjét adja vissza (az alapértelmezett pénznemet nem tartalmazza).

{% for currency in currencies %} .....

{% endfor %} currency.value Az adott pénznemhez tartozó értéket adja vissza, ami a pénznemváltó működésének szempontjából fontos.

{{ currency.value }} currency.name Az adott pénznem nevét adja vissza.

{{ currency.name }} currency.selected Csak akkor igaz a feltétel, ha az adott pénznem van jelenleg kiválasztva az áruházban.

{% if currency.selected %} .....

{% endif %} currency_change A pénznemváltó címét adja vissza.

{{ text.currency_change }} Pénznem váltás

---

*Original source: [https://unas.hu/tudastar/design/penznemvalto-box](https://unas.hu/tudastar/design/penznemvalto-box)*
