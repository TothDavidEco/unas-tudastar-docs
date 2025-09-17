# Beágyazott breadcrumb

> **Source:** https://unas.hu/tudastar/design/beagyazott-breadcrumb  
> **Crawled:** 2025-09-17T08:14:04.392Z

---

Beágyazott breadcrumb A breadcrumb oldal a kategória útvonalat adja vissza.

Ez tulajdonképpen nem egy teljes értékű oldal, hiszen csak egy sávként jelenik meg legtöbb esetben az áruház vásárlói felületén.

Ez az elem kerül a [[ breadcrumb ]] mező helyére.

A sablonhoz tartozó fájl: embed_breadcrumb_1.html cat_main Csak akkor igaz a feltétel, ha van egyéb kategória a főkategórián kívül.

{% if cat_main %} .....

{% endif %} cat_main_url A fő kategóriára mutató link URL-t adja vissza.

{{ cat_main_url }} cat_sub_list Az aktuális kategóriáig vezető kategóriák tömbjét adja vissza.

{% for cat_sub in cat_sub_list %} .....

{% endfor %} cat_sub.url_disp Csak akkor igaz a feltétel, ha az adott kategóriához tartozik link.

Ez abban az esetben nem igaz, ha a látogató a termék lista oldalon áll, ekkor az aktuális kategóriára nem mutat link, hiszen erről van szó aktuálisan is.

{% if cat_sub.url_disp %} .....

{% endif %} cat_sub.url Az adott kategória link URL-ét adja vissza.

{{ cat_sub.url }} cat_sub.target Az adott kategória link target attribútumát adja vissza.

{{ cat_sub.target }} cat_sub.name Az adott kategória nevét adja vissza.

{{ cat_sub.name }} text.main_category A főkategória címkéjét adja vissza.

{{ text.main_category }} Főkategória

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-breadcrumb](https://unas.hu/tudastar/design/beagyazott-breadcrumb)*
