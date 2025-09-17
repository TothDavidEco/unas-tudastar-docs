# Összehasonlítás box

> **Source:** https://unas.hu/tudastar/design/osszehasonlitas-box  
> **Crawled:** 2025-09-17T08:11:55.253Z

---

Összehasonlítás box Az összehasonlítás boxban megjelenhetnek a látogató által összehasonlításba helyezett termékek vagy egy link, ami felugró ablakban betölti az összehasonlítást.

Ehhez kapcsolódóan a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Termékkel kapcsolatos szekciójában található a Termék összehasonlítás hogyan működjön beállítás.

A sablonhoz tartozó fájl: box_compare_1.html compare_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban az összehasonlítás funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában található Termék funkciók használata beállítással módosíthatod.

{% if compare_disp %} .....

{% endif %} compare_box_disp Csak akkor igaz a feltétel, ha a látogató legalább egy terméket össze szeretne hasonlítani, azaz található termék az összehasonlítandó termékek között.

{% if compare_box_disp %} .....

{% endif %} products Az összehasonlításhoz hozzáadott termékek tömbjét adja vissza.

{% for product in products %} .....

{% endfor %} product.delete_onclick_value Az adott termék összehasonlításból történő törléséhez szükséges függvényhívást adja vissza.

{{ product.delete_onclick_value }} product.url Az adott termékre mutató link URL-t adja vissza.

{{ product.url }} product.img_url Az adott termékhez tartozó kép forrás URL-t adja vissza.

{{ product.img_url }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.title Az adott termékhez tartozó link title attribútumát adja vissza.

{{ product.title }} product.img_alt Az adott termék képének alt attribútumát adja vissza.

{{ product.img_alt }} product.img_disp Csak akkor igaz a feltétel, ha box változóval be van kapcsolva a képkezelés a termékeknél és az img_url mező nem üres.

{% if product.img_disp %} .....

{% endif %} product.img_exists Csak akkor igaz a feltétel, ha box változóval be van kapcsolva a képkezelés a termékeknél és van feltöltve valódi kép a termékhez (nem nincs-kép kép jelenik meg).

{% if product.img_exists %} .....

{% endif %} product_count Az összehasonlításban lévő termékek számát adja vissza.

{{ product_count }} text.comparison Az összehasonlítás funkció címét adja vissza.

{{ text.comparison }} Összehasonlítás

---

*Original source: [https://unas.hu/tudastar/design/osszehasonlitas-box](https://unas.hu/tudastar/design/osszehasonlitas-box)*
