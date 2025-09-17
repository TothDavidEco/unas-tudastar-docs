# Beágyazott automatikus keresési javaslat

> **Source:** https://unas.hu/tudastar/design/beagyazott-automatikus-keresesi-javaslat  
> **Crawled:** 2025-09-17T08:14:02.143Z

---

Beágyazott automatikus keresési javaslat A keresés box alatt a megfelelő karakterszám leütése után megjelenő keresési javaslatokban szereplő kategóriák és termékek sablonja.

Az egyes kategóriák és termékek e szerint a sablon szerint jelennek meg.

A sablonhoz tartozó fájl: embed_autocomplete_result_1.html price_disp Csak akkor igaz a feltétel, ha nincs bejelentkezéshez kötve az árak megjelenítése vagy ahhoz van kötve, de van bejelentkezett vásárló az oldalon.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfülön lévő További beállítások szekcióban található Csak belépés után láthatók az árak beállítással lehet ki- és bekapcsolni.

{% if price_disp %} .....

{% endif %} category Csak akkor igaz a feltétel, ha egy kategóriáról van szó.

{% if category %} .....

{% endif %} product Csak akkor igaz a feltétel, ha egy termékről van szó.

{% if product %} .....

{% endif %} img_exists Csak akkor igaz a feltétel, ha az adott kategóriához vagy termékhez van feltöltve kép.

{% if img_exists %} .....

{% endif %} img_url Az adott termékhez vagy kategóriához feltöltött kép forrás URL-t adja vissza.

A termékképek alapértelmezetten 40x40-es méretben generálódnak le, de back-end változókkal felüldefiniálhatóak.

A megjelenő termékkép maximális szélességét a img_maxwidth, maximális magasságát a img_maxheight változóval lehet meghatározni.

{{ backvar(img_maxheight,50) }} {{ backvar(img_maxwidth,50) }} ...

{{ img_url }} img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez vagy kategóriához retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if img_retina_exists %} .....

{% endif %} img_retina_url Az adott termékhez vagy kategóriához tartozó retina kép forrás URL-t adja vissza.

{{ img_retina_url }} img_retina_size Az adott termékhez vagy kategóriához tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ img_retina_size }} img_alt Az adott termékhez vagy kategóriához feltöltött kép alt attribútum értékét adja vissza.

{{ img_alt }} name Az adott termék vagy kategória nevét adja vissza.

{{ name }} price_actual Az adott termék aktuális árát adja vissza.

{{ price_actual }} price_actual_gross Az adott termék aktuális bruttó árát adja vissza.

{{ price_actual_gross }} price_actual_net Az adott termék aktuális nettó árát adja vissza.

{{ price_actual_net }} price Az adott termék alapárát adja vissza.

{{ price }} price_sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós.

{% if price_sale_disp %} .....

{% endif %} price_sale Az adott termék akciós árát adja vissza.

{{ price_sale }} price_sale_net Az adott termék nettó akciós árát adja vissza.

{{ price_sale_net }} price_sale_gross Az adott termék bruttó akciós árát adja vissza.

{{ price_sale_gross }} price_sale_start Az adott termék akciója kezdetének a dátumát adja vissza.

{{ price_sale_start }} price_sale_end Az adott termék akciója végének a dátumát adja vissza.

{{ price_sale_end }} sale_have_end Csak akkor igaz a feltétel, ha az adott terméknek van az akciója végéhez dátum megadva.

{% if sale_have_end %} .....

{% endif %} sku Az adott termék cikkszámát adja vissza.

{{ sku }} text.search_autocomplete_category A kategória címke feliratát adja vissza.

{{ text.search_autocomplete_category }} (kategória)

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-automatikus-keresesi-javaslat](https://unas.hu/tudastar/design/beagyazott-automatikus-keresesi-javaslat)*
