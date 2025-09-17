# Beágyazott felugró termék utóajánlat

> **Source:** https://unas.hu/tudastar/design/beagyazott-felugro-termek-utoajanlat  
> **Crawled:** 2025-09-17T08:14:18.169Z

---

Beágyazott felugró termék utóajánlat Az utóajánlat funkcióhoz tartozó sablon.

A funkciót a Marketing / Utóajánlat menüpont alatt lehet az Utóajánlat használata kapcsolóval ki- és bekapcsolni, illetve az ott szereplő beállításokkal testre szabni.

A sablonhoz tartozó fájl: embed_product_postsale_1.html img_url A termékhez tartozó kép forrás URL-t adja vissza.

Ez alapértelmezetten az eredeti méretben adja vissza a fő termékképet, de a main_img_maxwidth és main_img_maxheight back-end változókkal felül lehet definiálni.

{{ backvar(main_img_maxwidth,300) }} {{ backvar(main_img_maxheight,300) }} ...

{{ img_url }} img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if img_retina_exists %} .....

{% endif %} img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ img_retina_url }} img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ img_retina_size }} img_alt A termékkép alt attribútum értékét adja vissza.

{{ img_alt }} price_disp Csak akkor igaz a feltétel, ha a termék alapára megjelenhet.

{% if price_disp %} .....

{% endif %} price_sale_disp Csak akkor igaz a feltétel, ha a termék akciós ára megjelenhet.

{% if price_sale_disp %} .....

{% endif %} postsale_price_disp Csak akkor igaz a feltétel, ha a termék "villámára" megjelenhet.

{% if postsale_price_disp %} .....

{% endif %} name A termék nevét adja vissza.

{{ name }} price A termék alapárát adja vissza.

{{ price }} price_sale A termék akciós árát adja vissza.

{{ price_sale }} postsale_price A termék "villámárát" adja vissza.

{{ postsale_price }} postsale_total_price A termékkel kiegészített megrendelés végösszeget adja vissza.

{{ postsale_total_price }} order_key Az aktuális megrendelés azonosítóját adja vissza.

{{ order_key }} sku_always A termék cikkszámát adja vissza, ami itt mindig megjelenik.

{{ sku_always }} text.base_price Az eredeti ár címke feliratát adja vissza.

{{ text.base_price }} Eredeti ár text.sale_price Az akciós ár címke feliratát adja vissza.

{{ text.sale_price }} Akciós ár text.postsale_price A "villám ár" címke feliratát adja vissza.

{{ text.postsale_price }} Villám ár text.postsale_info_text Az utóajánlathoz tartozó felhívó szöveget adja vissza.

{{ text.postsale_info_text }} FIGYELEM, ez egy különleges ajánlat, ha most nem él vele később már nem lesz elérhető! text.product_added_to_order A sikeres hozzáadás szövegét adja vissza.

{{ text.product_added_to_order }} Sikeresen hozzáadta a terméket rendeléséhez.

text.button_close A bezár gomb feliratát adja vissza.

{{ text.button_close }} Bezár text.button_not_want_it A "kihagyom az ajánlatot" gomb feliratát adja vissza.

{{ text.button_not_want_it }} Kihagyom az ajánlatot text.button_want_it Az "ezt is kérem" gomb feliratát adja vissza.

{{ text.button_want_it }} Ezt is kérem! text.base_price Az alapár címke feliratát adja vissza.

{{ text.base_price }} Alapár

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-felugro-termek-utoajanlat](https://unas.hu/tudastar/design/beagyazott-felugro-termek-utoajanlat)*
