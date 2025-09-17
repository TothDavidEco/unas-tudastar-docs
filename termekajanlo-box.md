# Termékajánló box

> **Source:** https://unas.hu/tudastar/design/termek-ajanlo-box  
> **Crawled:** 2025-09-17T08:12:13.882Z

---

Termékajánló box A termékajánló boxban az adminisztrációs felületen beállított termékek jelennek meg marketing célból a látogatók számára.

Ezt az ajánlót a Beállítások / Kinézet, Arculat / Ajánlók, TOP termékek menüpont alatt a Termék ajánló box lapfülön tudod bekapcsolni és testre szabni.

A sablonhoz tartozó fájl: box_product_ref_1.html box_name Az adott ajánló nevét adja vissza (ref, last, top).

{{ box_name }} products_disp Csak akkor igaz a feltétel, ha legalább egy termék van az ajánlóban, ami megjelenhet.

{% if products_disp %} .....

{% endif %} products A termékajánlóba beállított termékek tömbjét adja vissza.

{% for product in products %} .....

{% endfor %} product.img_exists Csak akkor igaz a feltétel, ha az adott termékhez van feltöltve kép.

{% if product.img_exists %} .....

{% endif %} product.img_url Az adott termékhez tartozó kép forrás URL-t adja vissza.

Alapértelmezetten 100x100-as méretben adja vissza, de ez felüldefiniálható: a kép maximális szélességét a img_maxwidth, a maximális magasságát a img_maxheight back-end változóval lehet beállítani.

{{ backvar(img_maxwidth,200) }} {{ backvar(img_maxheight,200) }} ...

{{ product.img_url }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.img_alt Az adott termékhez tartozó kép alt attribútumát adja vissza.

{{ product.img_alt }} product.url Az adott termékre mutató link URL-t adja vissza.

{{ product.url }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós, nincs belépéshez kötve az árak megjelenítése vagy belépéshez kötött ármegjelenítés van és belépett a látogató illetve a termék nem "Érdeklődjön" státuszú.

{% if product.sale_disp %} .....

{% endif %} product.sale_percent Az adott termék akciójának százalékos mértékét adja vissza.

{{ product.sale_percent }} product.new_disp Csak akkor igaz a feltétel, ha az adott termék egy új státuszú termék.

{% if product.new_disp %} .....

{% endif %} product.price_disp Csak akkor igaz a feltétel, ha nincs belépéshez kötve az árak megjelenítése vagy belépéshez kötött ármegjelenítés van és belépett a látogató illetve a termék nem "Érdeklődjön" státuszú.

{% if product.price_disp %} .....

{% endif %} product.price_sale_disp Csak akkor igaz a feltétel, ha van akciós ár megadva az adott termékhez, nincs belépéshez kötve az árak megjelenítése vagy belépéshez kötött ármegjelenítés van és belépett a látogató illetve a termék nem "Érdeklődjön" státuszú.

{% if product.price_sale_disp %} .....

{% endif %} product.price Az adott termék alap árát adja vissza.

{{ product.price }} product.price_sale Az adott termék akciós árát adja vissza.

{{ product.price_sale }} product.price_unit_disp Csak akkor igaz a feltétel, ha az adminisztrációs felületen az adott termékajánlónál be van állítva a termék egységárának megjelenítése.

Ezt a Beállítások / Kinézet, Arculat / Ajánlók, TOP termékek menüpont alatt az adott termékajánló lapfülén a Termék egységár megjelenítése másodlagos egység alapján kapcsolóval van lehetőséged ki- és bekapcsolni.

{% if product.price_unit_disp %} .....

{% endif %} product.price_unit Az adott termék másodlagos egység alapján számolt egységárát adja vissza.

{{ product.price_unit }} text.unit_price Az egységárhoz tartozó szöveget adja vissza.

{{ text.unit_price }} Egységár text.status_new Az új státuszhoz tartozó logó szövegét adja vissza.

{{ text.status_new }} Új text.last_seen_products Az utoljára megnézett termékek box címét adja vissza.

{{ text.last_seen_products }} Utoljára megnézett

---

*Original source: [https://unas.hu/tudastar/design/termek-ajanlo-box](https://unas.hu/tudastar/design/termek-ajanlo-box)*
