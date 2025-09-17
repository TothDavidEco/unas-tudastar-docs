# Kosár box

> **Source:** https://unas.hu/tudastar/design/kosar-box  
> **Crawled:** 2025-09-17T08:11:46.207Z

---

Kosár box A kosár boxban jelennek meg a már kosárba tett termékek.

A box automatikusan frissül, ha új termék kerül bele.

A sablonhoz tartozó fájl: box_cart_1.html ajax_disp Csak akkor igaz a feltétel, ha a kosár box ajax-osan lett betöltve.

Ez azért fontos, mert alapvetően az oldal betöltésekor betölt a kosár box is, azonban ha terméket teszünk a kosárban és úgy van beállítva az áruház, akkor frissül a kosár box tartalma ajax-osan, és abban az esetben a kosár box egyes részeire nincs szükség.

{% if ajax_disp %} .....

{% endif %} logged_in Csak akkor igaz a feltétel, ha be van lépve a vásárló az áruházba.

{% if logged_in %} .....

{% endif %} products A kosárba helyezett termékek tömbjét adja vissza.

{% for product in products %} .....

{% endfor %} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.url Az adott termékre mutató link URL-t adja vissza.

{{ product.url }} product.qty Az adott termék kosárban lévő mennyiségét adja vissza.

{{ product.qty }} product.unit Az adott termék mennyiségi egységét adja vissza.

{{ product.unit }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha az adott termékhez tartozik [1|2|3].

változat érték.

{% if product.variant_[1|2|3]_disp %} .....

{% endif %} product.variant_[1|2|3]_title Az adott termék [1|2|3].

változatának nevét adja vissza.

{{ product.variant_[1|2|3]_title }} product.variant_[1|2|3]_value Az adott termék [1|2|3].

változatának értékét adja vissza.

{{ product.variant_[1|2|3]_value }} product.img_allowed Csak akkor igaz a feltétel, ha kiemelés paraméterként megvan adva.

{% if product.img_allowed %} .....

{% endif %} product.img_exists Csak akkor igaz a feltétel, ha valódi kép van feltöltve az adott termékhez.

{% if product.img_exists %} .....

{% endif %} product.img_disp Csak akkor igaz a feltétel, ha az adott termék img_url mezője nem üres.

{% if product.img_disp %} .....

{% endif %} product.img_alt Az adott termék képének alt attribútumát adja vissza.

{{ product.img_alt }} product.img_url Az adott termék képhez tartozó forrás URL-t adja vissza.

{{ product.img_url }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.price Az adott termék árát adja vissza.

{{ product.price }} product.total_price Az adott termék összegzett árát (termék darabszám * termék ár) adja vissza.

{{ product.total_price }} product.delete_url Az adott termék kosárból való törléséhez használatos URL-t adja vissza.

{{ product.delete_url }} product.delete_onclick Az adott termék kosárból való törlésére szolgáló onclick attribútumot adja vissza.

{{ product.delete_onclick }} product.is_package_offer_item Csak akkor igaz a feltétel, ha az adott termék egy csomagtermék része.

{% if product.is_package_offer_item %} .....

{% endif %} product.type Az adott termék típusát adja vissza.

Ez jelenleg csak a csomagajánlat tétele esetében ad vissza értéket package_offer.

{{ product.type }} disable_checkout_button Csak akkor igaz a feltétel, ha valamelyik ajándékszabály érvényre jut, ezért mindenképp csak a kosár oldalra engedjük lépni a vásárlót, hogy találkozzon vele.

{% if disable_checkout_button %} .....

{% endif %} cart_url A kosár oldalra mutató URL-t adja vissza.

{{ cart_url }} order_url A megrendelés folytatására szolgáló URL-t adja vissza.

{{ order_url }} total_product_count A kosárban lévő tételek számát, más megközelítésben a termék típusok száma adja vissza.

{{ total_product_count }} total_product_qty A kosárban lévő termékek számát, azaz a tényleges darabszámot adja vissza.

{{ total_product_qty }} total_product_num_len A kosárban lévő tételek, azaz a termék típusok számának helyi érték számát adja vissza.

{{ total_product_num_len }} cart_empty Csak akkor igaz a feltétel, ha a kosárban nincs egyetlen termék sem, tehát a kosár üres.

{% if cart_empty %} .....

{% endif %} total_price A kosárban lévő termékek végösszegét adja vissza.

{{ total_price }} shipping_free_alert_box_disp Csak akkor igaz a feltétel, ha van alapértelmezett szállítási mód beállítva az áruházban vagy a vásárló a munkamenet során már választott szállítási módot, így valamelyik alapján tud kalkulálni a rendszer.

{% if shipping_free_alert_box_disp %} .....

{% endif %} shipping_free_text Az ingyenes szállítással kapcsolatos információt adja vissza.

Ez lehet felhívó szöveg, hogy vásároljon még X összegért az ingyenes szállításhoz vagy már azt írja, hogy a megrendelést ingyenesen kiszállítjuk.

{{ shipping_free_text }} quick_order_enable Csak akkor igaz a feltétel, ha legalább egy termék van a kosárban és a gyorsrendelés funkció aktív.

Ezt a funkciót a Beállítások / Vásárlási folyamat / Gyorsrendelés menüpont alatt lehet aktiválni.

{% if quick_order_enable %} .....

{% endif %} quick_order_button_onclick A gyorsrendelés elindításához szükséges gomb onclick attribútumát adja vissza.

{{ quick_order_button_onclick }} text.quick_order A gyorsrendelés gomb feliratát adja vissza.

{{ text.quick_order }} Gyorsrendelés text.total_amount A végösszeg sorának feliratát adja vissza.

{{ text.total_amount }} Összesen text.cart_is_empty Az üres kosárhoz tartozó szöveget adja vissza.

{{ text.cart_is_empty }} A kosár üres.

text.click_here_to_purchase Az üres kosár vásárlásra ösztönző linkjének feliratát adja vissza.

{{ text.click_here_to_purchase }} Vásárláshoz kattintson ide! text.delete A törlés gombhoz tartozó szöveget adja vissza.

{{ text.delete }} Töröl text.button_checkout A pénztárhoz gomb feliratát adja vissza.

{{ text.button_checkout }} Pénztárhoz text.button_go_to_cart A kosár megtekintése gomb feliratát adja vissza.

{{ text.button_go_to_cart }} Kosár megtekintése text.cart A kosár box címét adja vissza.

{{ text.cart }} Kosár

---

*Original source: [https://unas.hu/tudastar/design/kosar-box](https://unas.hu/tudastar/design/kosar-box)*
