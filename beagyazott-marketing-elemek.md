# Beágyazott marketing elemek

> **Source:** https://unas.hu/tudastar/design/beagyazott-marketing-elemek  
> **Crawled:** 2025-09-17T08:14:24.988Z

---

Beágyazott marketing elemek A marketing elemek oldal tulajdonképpen egy köztes oldal, amely keretet ad az egyes marketinggel kapcsolatos tartalmaknak.

Ez az oldal AJAX használatával kerül betöltésre.

Ilyen elemek a termék részletek vagy kosár oldalon megjelenő úgynevezett cross-sale, up-sale ajánlók és az ajándék szekciók, de ilyen jellegű a terméket kosárba helyezve felugró ugyancsak ilyen célt szolgáló ablak is.

Továbbá ide tartozik a termék részletek oldalán megjelenő csomagban olcsóbb termékek listája, illetve az utóajánlat, mely nem terméklistát jelenít meg, hanem csak egy konkrét terméket.

A sablonhoz tartozó fájl: embed_marketing_1.html Fontos! Az up-sale, cross-sale, csomagban olcsóbb és ajándék jellegű terméklistákat a embed_product_list_marketing_1.html sablon, a felugró ablakos terméklistákat pedig a embed_product_list_marketing_popup_1.html sablon szolgálja ki.

Az utóajánlathoz a embed_product_postsale_1.html sablon tartozik.

slide_direction A slide_direction back-end változóban meg lehet adni, hogy az adott marketing célú terméklistában a termék kosárba tétele esetén a termék eltűnési animációja milyen irányba történjen.

{{ backvar(slide_direction,left) }} ...

up | left popup_disp Csak akkor igaz a feltétel, ha az adott marketing elem felugró ablak típusú.

{% if popup_disp %} .....

{% endif %} page_disp Csak akkor igaz a feltétel, ha az adott marketing elem oldalba ágyazott.

{% if page_disp %} .....

{% endif %} up_disp Csak akkor igaz a feltétel, ha up-sale típusú a megjelenő elem.

{% if up_disp %} .....

{% endif %} up_product_list Az up-sale elemhez tartozó terméklistát adja vissza egyben.

{{ up_product_list }} cross_disp Csak akkor igaz a feltétel, ha cross-sale típusú a megjelenő elem.

{% if cross_disp %} .....

{% endif %} cross_product_list Az cross-sale elemhez tartozó terméklistát adja vissza egyben.

{{ cross_product_list }} bundle_disp Csak akkor igaz a feltétel, ha csomagban olcsóbb típusú a megjelenő elem.

{% if bundle_disp %} .....

{% endif %} bundle_product_list A csomagban olcsóbb elemhez tartozó terméklistát adja vissza.

{{ bundle_product_list }} gift_disp Csak akkor igaz a feltétel, ha az ajándék vagy mennyiségfüggő akció funkciók valamelyike aktív az áruházban.

Ezeket a Marketing / Kedvezmények / Ajándéktermékek és Marketing / Kedvezmények / Mennyiségfüggő akciók menüpontok alatt rendre az Ajándéktermék használata és Mennyiségfüggő akció használata kapcsolókkal van lehetőséged ki- és bekapcsolni.

{% if gift_disp %} .....

{% endif %} gifts Az ajándékok tömbjét adja vissza.

Ezekből több is lehet, mert több szabály alapján is kaphat a vásárló ajándékot.

Ezeket a szabályokat a Marketing / Kedvezmények / Ajándéktermékek menüpont alatt az egyes ajándékok módosításánál és a Beállítások lapfül alatt van lehetőséged módosítani.

{% for gift in gifts %} .....

{% endfor %} gift.id Az adott ajándék azonosítóját adja vissza.

{{ gift.id }} gift.by_cart_total Csak akkor igaz a feltétel, ha az adott ajándék kosár végösszegtől függ.

{% if gift.by_cart_total %} .....

{% endif %} gift.by_product Csak akkor igaz a feltétel, ha az adott ajándék egy termékhez kapcsolódik.

{% if gift.by_product %} .....

{% endif %} gift.on_product_details Csak akkor igaz a feltétel, ha az adott ajándék termék részletek oldalon jelenik meg.

{% if gift.on_product_details %} .....

{% endif %} gift.product_list Az adott ajándékhoz tartozó terméklistát adja vissza.

{{ gift.product_list }} gift.base_product_name Az adott ajándék alapjául szolgáló termék nevét adja vissza.

{{ gift.base_product_name }} postsale_disp Csak akkor igaz a feltétel, ha utóajánlat típusú a megjelenő elem {% if postsale_disp %} .....

{% endif %} postsale_art Az utóajánlatban szereplő terméket adja vissza egyben.

{{ postsale_art }} text.up_sale_text Az up-sale szekció fejléc szövegét adja vissza.

{{ text.up_sale_text }} Az alábbi terméket ajánljuk a választott helyett text.cross_sale_text A cross-sale szekció fejléc szövegét adja vissza.

{{ text.cross_sale_text }} Az alábbi terméket ajánljuk még kiegészítőként text.cheaper_in_bundle A csomagtermékek rész fejlécének a szövegét adja vissza.

{{ text.cheaper_in_bundle }} Csomagban olcsóbb text.choose_gift A kosár végösszeghez tartozó ajándék fejléc szövegét adja vissza.

{{ text.choose_gift }} Kérjük válasszon ajándékot text.choose_gift_for_product Az adott termékhez tartozó ajándék fejléc szövegét adja vissza.

{{ text.choose_gift_for_product }} Kérjük válasszon ajándékot ehhez a termékhez text.gift_for_this_product A termék részletek oldalon megjelenő ajándék fejléc szövegét adja vissza.

{{ text.gift_for_this_product }} Ajándék ehhez a termékhez text.special_offer Az utóajánlat fejléc szövegét adja vissza.

{{ text.special_offer }} Különleges ajánlat

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-marketing-elemek](https://unas.hu/tudastar/design/beagyazott-marketing-elemek)*
