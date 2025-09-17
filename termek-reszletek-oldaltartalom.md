# Termék részletek oldaltartalom

> **Source:** https://unas.hu/tudastar/design/termek-reszletek-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:43.715Z

---

Termék részletek oldaltartalom A termék részletek oldal az egyik legösszetettebb oldal, amin szinte a termékhez tartozó összes információ megjelenik.

A termék részletek oldal sablon alapjául szolgáló PHP fájl szolgálja ki a termék adatlapjának nyomtatása és felugró termék részletek ablak sablonokat is.

A sablonhoz tartozó fájl: content_product_details_1.html start_script A termék részletek oldal működéséhez szükséges szkriptet adja vissza.

{{ start_script }} product_form_start A termék részletek oldal működéséhez szükséges form nyitó tag-et adja vissza.

{{ product_form_start }} product_form_end A termék részletek oldal működéséhez szükséges form lezáró tag-et adja vissza.

{{ product_form_end }} price_currency_type Az aktuálisan beállított pénznemet adja vissza (pl.

{{ price_currency_type }} price_currency_code Az aktuálisan beállított pénznem kódját adja vissza (pl.

HUF vagy USD).

{{ price_currency_code }} cat_name A termék végkategóriájának a nevét adja vissza.

{{ cat_name }} cat_url A termék végkategóriájának az URL.jét adja vissza.

{{ cat_url }} cat_id A termék végkategóriájának az azonosítóját adja vissza.

{{ cat_id }} cat_main_id A termék főkategóriájának (első szintű kategóriájának) az azonosítóját adja vissza.

{{ cat_main_id }} cat_main_name A termék főkategóriájának (első szintű kategóriájának) a nevét adja vissza.

{{ cat_main_name }} param_icon_width Az ikon típusú paramétereknél megjelenő kép szélességét adja vissza.

{{ param_icon_width }} param_icon_height Az ikon típusú paramétereknél megjelenő kép magasságát adja vissza.

{{ param_icon_height }} name A termék nevét adja vissza.

{{ name }} logged_in Csak akkor igaz a feltétel, ha be van lépve a vásárló az áruházba.

{% if logged_in %} .....

{% endif %} reviews_highlighted_disp Csak akkor igaz a feltétel, ha aktív a beépített termékvéleményezés funkció az áruházban és a kiemelt helyen szereplő értékelés beállítás aktív.

A beépített termékvéleményezést a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfül A látogatók írhatnak véleményt a termékekről? beállításának Igen, a beépített funkció segítségével opciójával lehet bekapcsolni.

A kiemelt helyen történő megjelenítést a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön a Termék értékelés kiemelt helyen beállítással lehet aktiválni.

{% if reviews_highlighted_disp %} .....

{% endif %} social_media_disp Csak akkor igaz a feltétel, ha a megosztási lehetőségek vagy kedvelések közül legalább egy aktív.

{% if social_media_disp %} .....

{% endif %} social_share_disp Csak akkor igaz a feltétel, ha a megosztási lehetőségek közül legalább egy aktív.

{% if social_share_disp %} .....

{% endif %} social_shares A megosztási típusok tömbjét adja vissza.

{% for type in social_shares %} .....

{% endfor %} type.name Az adott megosztási típus nevét adja vissza.

{{ type.name }} type.onclick Az adott megosztási típus onclick attribútum értékét adja vissza.

{{ type.onclick }} facebook_like_disp Csak akkor igaz a feltétel, ha be van kapcsolva a Facebook kedvelés funkció.

Ezt a Beállítások / Külső kapcsolatok / Közösségi média menüpont alatt a Facebook TETSZIK gomb a termék részletek oldalon beállítással lehet ki- és bekapcsolni.

{% if facebook_like_disp %} .....

{% endif %} facebook_like_content A Facebook kedvelés funkcióhoz tartozó tartalmat adja vissza.

{{ facebook_like_content }} sale_disp Csak akkor igaz a feltétel, ha akciós a termék és ténylegesen olcsóbb a termék, mint eredetileg.

{% if sale_disp %} .....

{% endif %} sale_percent Az akció mértékét adja vissza százalékosan.

{{ sale_percent }} sale_amount A termék akciója általi kedvezmény összegét adja vissza.

{{ sale_amount }} new_disp Csak akkor igaz a feltétel, ha a termék új státuszú.

{% if new_disp %} .....

{% endif %} stock_disp Csak akkor igaz a feltétel, ha be van kapcsolva a raktárkijelzés, a terméknél is be van kapcsolva a raktár funkció és van megjelenítendő tartalom a raktárkészlettel kapcsolatosan.

A raktárkijelzést a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Raktárkészlet kijelzése beállítással lehet módosítani.

{% if stock_disp %} .....

{% endif %} stock_interval_text_exists Csak akkor igaz a feltétel, ha raktárkészleten lévő mennyiség beleesik egy definiált intervallumba.

Ilyen intervallumokat a Termékek / Raktárkezelés / Raktárkészlet intervallumok menüpont alatt lehet definiálni.

{% if stock_interval_text_exists %} .....

{% endif %} Fontos! A raktárkészlet intervallumok funkció csak VIP csomagban érhető el! stock_available Csak akkor igaz a feltétel, ha raktáron van a termék.

{% if stock_available %} .....

{% endif %} no_stock_but_buyable_disp Csak akkor igaz a feltétel, ha nincs raktáron a termék, de ennek ellenére vásárolható.

{% if no_stock_but_buyable_disp %} .....

{% endif %} stock_text_only Csak akkor igaz a feltétel, ha raktárkezelésnél a „VAN” - „NINCS” beállítás aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lepfül Termék megjelenések szekciójában lévő Raktárkészlet kijelzése beállítás Igen, látható legyen a termékeknél a "VAN" vagy a "NINCS" felirat értékével állíthatod be.

{% if stock_text_only %} .....

{% endif %} unit A termék mennyiségi egységét adja vissza.

{{ unit }} stock A termék raktárkészletét adja vissza.

Ez a változattal rendelkező termékeknél változatonkénti raktárkezelés esetén egyben kerül átadásra.

{{ stock }} prev_next_disp Csak akkor igaz a feltétel, ha van léptető az egyes termékek között.

{% if prev_next_disp %} .....

{% endif %} button_prev_onclick Az előző termékre léptető gomb onclick attribútum értékét adja vissza.

{{ button_prev_onclick }} button_next_onclick A következő termékre léptető gomb onclick attribútum értékét adja vissza.

{{ button_next_onclick }} Fontos! A fő termékképre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a main_img_resize_ratio back-end változóval.

A kis méretű fő termékképre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a main_img_thumbnail_resize_ratio back-end változóval.

Az alternatív termékképekre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a alt_img_resize_ratio back-end változóval.

A kis méretű alternatív termékképekre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a alt_img_thumbnail_resize_ratio back-end változóval.

Ezek a back-end változók felülírják a globális design beállítást az adott oldalra vonatkozóan.

alt_images_disp Csak akkor igaz a feltétel, ha legalább egy alternatív kép fel van töltve a termékhez.

{% if alt_images_disp %} .....

{% endif %} img_original_disp Csak akkor igaz a feltétel, ha az eredeti termékkép szélessége vagy magassága nagyobb, mint a legenerált termékképé vagy a force_img_original back-end változóval mindenképp visszaadja azt a rendszer.

{{ backvar(force_img_original,1) }} ...

{% if img_original_disp %} .....

{% endif %} img_original_url A termék eredeti méretű főképének forrás URL-ét adja vissza.

{{ img_original_url }} img_original_width A termék eredeti méretű főképének szélességét adja vissza pixelben.

{{ img_original_width }} img_original_height A termék eredeti méretű főképének magasságát adja vissza pixelben.

{{ img_original_height }} img_url A termék főképének forrás URL-ét adja vissza.

Ez alapértelmezetten az eredeti méretben adja vissza a fő termékképet, de a main_img_maxwidth és main_img_maxheight back-end változókkal felül lehet definiálni.

{{ backvar(main_img_maxwidth, 500) }} {{ backvar(main_img_maxheight, 500) }} ...

{{ img_url }} img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termék főképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if img_retina_exists %} .....

{% endif %} img_retina_url A termék főképéhez tartozó retina kép forrás URL-t adja vissza.

{{ img_retina_url }} img_retina_size A termék főképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ img_retina_size }} img_alt A termék főképéhez tartozó alt attribútum értékét adja vissza.

{{ img_alt }} img_thumbnail_url A termék kis méretű főképének forrás URL-ét adja vissza.

Ez csak abban az esetben ad vissza értéket, ha a main_img_thumbnail_maxwidth és main_img_thumbnail_maxheight back-end változókkal meghatározta a maximális méreteket.

{{ backvar(main_img_thumbnail_maxwidth, 50) }} {{ backvar(main_img_thumbnail_maxheight, 50) }} ...

{{ img_thumbnail_url }} img_thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termék kis méretű főképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if img_thumbnail_retina_exists %} .....

{% endif %} img_thumbnail_retina_url A termék kis méretű főképéhez tartozó retina kép forrás URL-t adja vissza.

{{ img_thumbnail_retina_url }} img_thumbnail_retina_size A termék kis méretű főképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ img_thumbnail_retina_size }} alt_images Az alternatív képek tömbjét adja vissza.

{% for alt_img in alt_images %} .....

{% endfor %} alt_img.original_disp Csak akkor igaz a feltétel, ha az eredeti alternatív termékkép szélessége vagy magassága nagyobb, mint a legenerált alternatív termékképé vagy a force_img_original back-end változóval mindenképp visszaadja a rendszer azt.

{{ backvar(force_img_original,1) }} ...

{% if alt_img.original_disp %} .....

{% endif %} alt_img.original_url Az adott alternatív termékkép eredeti méretű forrás URL-t adja vissza.

{{ alt_img.original_url }} alt_img.original_width Az adott alternatív termékkép eredeti szélességét adja vissza pixelben.

{{ alt_img.original_width }} alt_img.original_height Az adott alternatív termékkép eredeti magasságát adja vissza pixelben.

{{ alt_img.original_height }} alt_img.url Az adott alternatív termékkép forrás URL-t adja vissza.

Ez alapértelmezetten az eredeti méretben adja vissza a fő termékképet, de a alt_img_maxwidth és alt_img_maxheight back-end változókkal felül lehet definiálni.

{{ backvar(alt_img_maxwidth,500) }} {{ backvar(alt_img_maxheight,500) }} ...

{{ alt_img.url }} alt_img.retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az adott alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img.retina_exists %} .....

{% endif %} alt_img.retina_url Az adott alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img.retina_url }} alt_img.retina_size Az adott alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img.retina_size }} alt_img.thumbnail_url Az adott alternatív termékkép kis méretű forrás URL-ét adja vissza.

Ez csak abban az esetben ad vissza értéket, ha a alt_img_thumbnail_maxwidth és alt_img_thumbnail_maxheight back-end változókkal meghatározta a maximális méreteket.

{{ backvar(alt_img_thumbnail_maxwidth, 50) }} {{ backvar(alt_img_thumbnail_maxheight, 50) }} ...

{{ alt_img.thumbnail_url }} alt_img.thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az adott kis méretű alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img.thumbnail_retina_exists %} .....

{% endif %} alt_img.thumbnail_retina_url Az adott kis méretű alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img.thumbnail_retina_url }} alt_img.thumbnail_retina_size Az adott kis méretű alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img.thumbnail_retina_size }} alt_img_[X]_url Az [X].

sorszámú alternatív termékkép forrás URL-t adja vissza.

Ez alapértelmezetten az eredeti méretben adja vissza a fő termékképet, de a alt_img_maxwidth és alt_img_maxheight back-end változókkal felül lehet definiálni.

{{ backvar(alt_img_maxwidth,500) }} {{ backvar(alt_img_maxheight,500) }} ...

{{ alt_img_[X]_url }} alt_img_[X]_original_url Az [X].

sorszámú alternatív termékkép eredeti méretű forrás URL-t adja vissza.

{{ alt_img_[X]_original_url }} alt_img_[X]_original_width Az [X].

sorszámú alternatív termékkép eredeti szélességét adja vissza.

{{ alt_img_[X]_original_width }} alt_img_[X]_original_height Az [X].

sorszámú alternatív termékkép eredeti magasságát adja vissza.

{{ alt_img_[X]_original_height }} alt_img_[X]_thumbnail_url Az [X].

sorszámú kis méretű alternatív termékkép forrás URL-t adja vissza.

Ez csak abban az esetben ad vissza értéket, ha a alt_img_thumbnail_maxwidth és alt_img_thumbnail_maxheight back-end változókkal meghatározta a maximális méreteket.

{{ backvar(alt_img_thumbnail_maxwidth, 50) }} {{ backvar(alt_img_thumbnail_maxheight, 50) }} ...

{{ alt_img_[X]_thumbnail_url }} alt_img_[X]_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az [X].

sorszámú alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img_[X]_retina_exists %} .....

{% endif %} alt_img_[X]_retina_url Az [X].

sorszámú alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img_[X]_retina_url }} alt_img_[X]_retina_size Az [X].

sorszámú alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img_[X]_retina_size }} alt_img_[X]_thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az [X].

sorszámú kis méretű alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img_[X]_thumbnail_retina_exists %} .....

{% endif %} alt_img_[X]_thumbnail_retina_url Az [X].

sorszámú kis méretű alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img_[X]_thumbnail_retina_url }} alt_img_[X]_thumbnail_retina_size Az [X].

sorszámú kis méretű alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img_[X]_thumbnail_retina_size }} short_desc_disp Csak akkor igaz a feltétel, ha a terméknél van megadott rövid leírás.

{% if short_desc_disp %} .....

{% endif %} short_desc A termékhez tartozó rövid leírást adja vissza.

{{ short_desc }} params_spec_disp Csak akkor igaz a feltétel, ha a terméknek van legalább egy olyan paramétere, ami kiemelt helyen szerepel.

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpontban az adott paramétert szerkesztve a Termék oldalon megjelenhet beállításnál a Kiemelt helyen opcióval lehet beállítani.

{% if params_spec_disp %} .....

{% endif %} params_spec A termékhez tartozó kiemelt paraméterek tömbjét adja vissza.

{% for param_spec in params_spec %} .....

{% endfor %} param_spec.id Az adott kiemelt paraméter azonosítóját adja vissza.

{{ param_spec.id }} param_spec.title Az adott kiemelt paraméter nevét adja vissza.

{{ param_spec.title }} param_spec.value Az adott kiemelt paraméter értékét adja vissza.

{{ param_spec.value }} param_spec.desc_disp Csak akkor igaz a feltétel, ha az adott kiemelt paraméterhez tartozik leírás.

{% if param_spec.desc_disp %} .....

{% endif %} param_spec.desc Az adott kiemelt paraméter leírását adja vissza.

{{ param_spec.desc }} param_spec.type Az adott kiemelt paraméter típusát adja vissza.

{{ param_spec.type }} product_type_style_select Csak akkor igaz a feltétel, ha a terméktípusok választó lehetőség legördülő menüként jelenik meg.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Termékkel kapcsolatos szekciójában lévő Termék Típus kiválasztás stílusa beállítás Hagyományos legördülő menüs kiválasztás opciójával lehet aktiválni.

{% if product_type_style_select %} .....

{% endif %} product_types_disp Csak akkor igaz a feltétel, ha a termék összevonásban szerepel.

{% if product_types_disp %} .....

{% endif %} product_type_params A termék összevonásban szereplő paraméterek tömbjét adja vissza.

{% for param in product_type_params %} .....

{% endfor %} param.id Az adott összevonásban használt paraméter azonosítóját adja vissza.

{{ param.id }} param.desc_disp Csak akkor igaz a feltétel, ha az adott összevonásban használt paraméterhez tartozik leírás.

{% if param.desc_disp %} .....

{% endif %} param.desc Az adott összevonásban használt paraméter leírását adja vissza.

{{ param.desc }} param.type Az adott összevonásban használt paraméter típusát adja vissza.

{{ param.type }} param.title Az adott összevonásban használt paraméter nevét adja vissza.

{{ param.title }} param.value_act Az adott összevonásban használt paraméter aktuálisan kiválasztott (aktív) értékét adja vissza.

{{ param.value_act }} param.value_attributes Az adott paraméter érték attribútumainak tömbjét adja vissza.

{% for value_attribute in param.value_attributes %} .....

{% endfor %} value_attribute.selected Csak akkor igaz a feltétel, ha az adott paraméter értékei közül ez az érték van kiválasztva.

Az aktuálisan betöltött termék részletek oldal, az adott értékkel rendelkezik ennél a paraméternél.

{% if value_attribute.selected %} .....

{% endif %} value_attribute.value_orig Az adott paraméter érték alapnyelvnél megadott értékét adja vissza.

Ez a típuskezelés szempontjából fontos, mert többnyelvű áruház esetén az alapnyelven megadott érték szerint történik a kezelése, mivel üresen nem lehet hagyni a mezőt alapnyelv esetén.

{{ value_attribute.value_orig }} value_attribute.value Az adott paraméter érték aktuálisan beállított nyelvnél megadott értékét adja vissza.

{{ value_attribute.value }} value_attribute.title Az adott paraméter értékhez tartozó feliratot adja vissza.

{{ alue_attribute.title }} value_attribute.url Az adott paraméter értékhez URL-t adja vissza.

{{ alue_attribute.url }} value_attribute.base_type Csak akkor igaz a feltétel, ha az adott paraméter értékei közül ez az érték szerepel az alapterméknél.

{% if value_attribute.base_type %} .....

{% endif %} value_attribute.exists Csak akkor igaz a feltétel, ha az adott paraméter érték mögött létező termék van.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Termékkel kapcsolatos szekciójában lévő Termék összevonás esetén ne csak a választható értékek látszódjanak beállítással lehet befolyásolni.

{% if value_attribute.exists %} .....

{% endif %} sku_id A cikkszám alapján generált azonosítót adja vissza.

{{ sku_id }} variants_disp Csak akkor igaz a feltétel, ha legalább egy változat be van kapcsolva a terméknél.

{% if variants_disp %} .....

{% endif %} variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha az [1|2|3].

változat be van kapcsolva a terméknél.

{% if variant_1_disp %} .....

{% endif %} variant_[1|2|3]_title Az [1|2|3].

változat nevét adja vissza.

{{ variant_1_title }} variant_[1|2|3]_hidden Az [1|2|3].

változathoz tartozó hidden elemet adja vissza.

{{ variant_1_hidden }} variant_[1|2|3]_options Az [1|2|3].

változathoz tartozó opciók tömbjét adja vissza.

{% for option in variant_1_options %} .....

{% endfor %} option.disabled Csak akkor igaz a feltétel, ha az adott opció le van tiltva.

Ez abban az esetben fordul elő, ha nincs raktáron az adott változat.

{% if option.disabled %} .....

{% endif %} option.value Az adott opció value attribútum értékét adja vissza.

{{ option.value }} option.selected Csak akkor igaz a feltétel, ha az adott opció van kiválasztva.

{% if option.selected %} .....

{% endif %} option.name Az adott opció nevét adja vissza.

{{ option.name }} variants_hidden A változatkezeléshez szükséges hidden elemeket adja vissza.

{{ variants_hidden }} plus_service_disp Csak akkor igaz a feltétel, ha be van kapcsolva a plusz szolgáltatások funkció és van plusz szolgáltatás definiálva a termékhez.

A funkciót a Beállítások / Termék beállítások / Plusz szolgáltatások menüpont alatt a Szeretné használni ezt a funkciót? kapcsolóval lehet ki- és bekapcsolni.

{% if plus_service_disp %} .....

{% endif %} plus_service_can_choose_none_disp Csak akkor igaz a feltétel, ha kötelező választani valamelyik plusz szolgáltatást, anélkül nem kerülhet kosárba.

Ezt a Beállítások / Termék beállítások / Plusz szolgáltatások menüpont alatt a Beállítások lapfülön található Plusz szolgáltatás működése beállítás vezérli.

{% if plus_service_can_choose_none_disp %} .....

{% endif %} plus_services A termékhez kapcsolt plusz szolgáltatások tömbjét adja vissza.

{% for service in plus_services %} .....

{% endfor %} service.checked Csak akkor igaz a feltétel, ha az adott plusz szolgáltatás az aktuálisan választott.

{% if service.checked %} .....

{% endif %} service.id Az adott plusz szolgáltatás azonosítóját adja vissza.

{{ service.id }} service.name Az adott plusz szolgáltatás nevét adja vissza.

{{ service.name }} service.price Az adott plusz szolgáltatás árát adja vissza.

{{ service.price }} login_needed Csak akkor igaz a feltétel, ha bejelentkezéshez kötött az árak megjelenítése és nincs belépett vásárló.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Csak belépés után láthatók az árak beállítással lehet módosítani.

{% if login_needed %} .....

{% endif %} prices_disp Csak akkor igaz a feltétel, ha az árak megjelenítésre kerülnek.

{% if prices_disp %} .....

{% endif %} price_disp Csak akkor igaz a feltétel, ha a normál ár megjelenítésre kerül.

{% if price_disp %} .....

{% endif %} price_line_through Csak akkor igaz a feltétel, ha akciós ár mellett a normál ár áthúzásra kerül.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Akció esetén normál ár megjelenítése beállítás segítségével lehet állítani.

{% if price_line_through %} .....

{% endif %} price A termék normál árát adja vissza.

{{ price }} price_sale_disp Csak akkor igaz a feltétel, ha a termék akciós.

{% if price_sale_disp %} .....

{% endif %} price_sale A termék akciós árát adja vissza.

{{ price_sale }} sale_text_disp Csak akkor igaz a feltétel, ha a termék akciós és be van kapcsolva az akció kezdete és vége megjelenítése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Akció esetén jelenjen meg az akció kezdete és vége beállítással van lehetőség ki- és bekapcsolni.

{% if sale_text_disp %} .....

{% endif %} sale_start A termék akciójának kezdetéhez tartozó dátumot adja vissza.

Ez lehet beállított dátum vagy az utolsó módosítás dátuma.

{{ sale_start }} sale_have_end Csak akkor igaz a feltétel, ha a terméknél az akcióhoz van megadva lejárati dátum.

{% if sale_have_end %} .....

{% endif %} sale_end A termék akciójának végéhez tartozó dátumot adja vissza.

{{ sale_end }} price_unit_disp Csak akkor igaz a feltétel, ha van másodlagos egységár beállítva a termékhez és be van kapcsolva a másodlagos egységár kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Termék egységár megjelenítése másodlagos egység alapján beállítással van lehetőség ki- és bekapcsolni.

{% if price_unit_disp %} .....

{% endif %} price_unit A termékhez tartozó másodlagos egységárat adja vissza.

{{ price_unit }} point_highlighted_disp Csak akkor igaz a feltétel, ha a vásárlásért járó pontok rész kiemelt helyen jelenik meg.

Ezt a Marketing / Pontgyűjtés menüpont alatt a Pontok megjelenítése kiemelt helyen, az ár alatt beállítással lehet ki- és bekapcsolni.

{% if point_highlighted_disp %} .....

{% endif %} sale_countdown_disp Csak akkor igaz a feltétel, ha be van kapcsolva az akció visszaszámláló részletek oldalon és a termék akciójához tartozik lejárati dátum.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Visszaszámláló a terméknél az akció lejárati dátumáig beállítással lehet módosítani.

{% if sale_countdown_disp %} .....

{% endif %} sale_countdown_animation_disp Csak akkor igaz a feltétel, ha a visszaszámláló animált.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Visszaszámláló a terméknél az akció lejárati dátumáig beállítás Igen, animált opciójával lehet aktiválni.

{% if sale_countdown_animation_disp %} .....

{% endif %} sale_countdown_date_end A visszaszámláló működéséhez szükséges akció lejárati dátumát adja vissza.

{{ sale_countdown_date_end }} sale_countdown_date_start A visszaszámláló működéséhez szükséges akció induló dátumát adja vissza.

{{ sale_countdown_date_start }} quick_order_enable Csak akkor igaz a feltétel, ha üres még a kosár, a termék kosárba helyezhető és a gyorsrendelés funkció aktív.

Ezt a funkciót a Beállítások / Vásárlási folyamat / Gyorsrendelés menüpont alatt lehet aktiválni.

{% if quick_order_enable %} .....

{% endif %} quick_order_button_onclick A gyorsrendelés gomb onclick attribútumát adja vissza.

{{ quick_order_button_onclick }} cart_disp Csak akkor igaz a feltétel, ha a kosár rész megjelenik.

{% if cart_disp %} .....

{% endif %} can_add_to_cart_disp Csak akkor igaz a feltétel, ha kosárba tehető a termék.

{% if can_add_to_cart_disp %} .....

{% endif %} cart_unit_disp Csak akkor igaz a feltétel, ha be van kapcsolva a mennyiségi egység kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Mennyiség egység megjelenítése kapcsolóval lehet ki- és bekapcsolni.

{% if cart_unit_disp %} .....

{% endif %} cart_input_id A kosár inputjához tartozó id attribútum értékét adja vissza.

{{ cart_input_id }} cart_input_value_number A kosár inputjához tartozó value attribútum értékét adja vissza.

{{ cart_input_value_number }} cart_input_data_step A kosár inputjához tartozó data-step és step attribútumok értékét adja vissza.

{{ cart_input_data_step }} cart_input_data_min A kosár inputjához tartozó data-min attribútum értékét adja vissza.

{{ cart_input_data_min }} cart_input_data_max A kosár inputjához tartozó data-max attribútum értékét adja vissza.

{{ cart_input_data_max }} cart_target A kosár gombhoz tartozó target attribútum értékét adja vissza.

{{ cart_target }} cart_analytics_event A kosár gombhoz tartozó analitikai eseményt adja vissza.

{{ cart_analytics_event }} cart_onclick_value A kosár gomb onclick attribútumának az értékét adja vissza.

{{ cart_onclick_value }} subscribe_disp Csak akkor igaz a feltétel, ha be van kapcsolva bármelyik termék értesítő és lehetőség van valamelyikre való feliratkozásra.

Ezeket a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül alatt a További beálíltások szekció Feliratkozás termék értesítőre beállításával lehet be- és kikapcsolni.

{% if subscribe_disp %} .....

{% endif %} subscribe_button_onclick A termék feliratkozás gomb onclick attribútum értékét adja vissza.

{{ subscribe_button_onclick }} subscribe_button_id A termék feliratkozás gomb id attribútum értékét adja vissza.

{{ subscribe_button_id }} functions_disp Csak akkor igaz a feltétel, ha a termékekhez tartozó funkciók közül legalább egy aktív.

{% if functions_disp %} .....

{% endif %} favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if favourites_disp %} .....

{% endif %} favourite_text Az adott terméknél a kedvencekhez adás vagy törlés a kedvencek közül szöveget adja vissza annak megfelelően, hogy az adott termék már szerepel e a kedvencek között.

{{ favourite_text }} favourites_checked Csak akkor igaz a feltétel, ha a termék már hozzá van adva a kedvencek listájához.

{% if favourites_checked %} .....

{% endif %} favourite_onclick A termék kedvencekhez adáshoz és törléshez gomb onclick attribútum értékét adja vissza.

{{ favourite_onclick }} compare_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban az összehasonlítás funkció.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lehet bekapcsolni a Termék funkciók használata beállítás Összehasonlítom jelölőnégyzetével.

{% if compare_disp %} .....

{% endif %} compare_checked Csak akkor igaz a feltétel, ha a termék már szerepel az összehasonlításban.

{% if compare_checked %} .....

{% endif %} compare_onclick A termékhez tartozó összehasonlítás gomb onclick attribútum értékét adja vissza.

{{ compare_onclick }} recommend_disp Csak akkor igaz a feltétel, ha be van kapcsolva az ajánlom funkció.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lehet bekapcsolni a Termék funkciók használata beállítás Ajánlom ismerősömnek jelölőnégyzetével.

{% if recommend_disp %} .....

{% endif %} recommend_onclick Az ajánlom ismerősömnek funkcióhoz tartozó gomb onclick attribútum értékét adja vissza.

{{ recommend_onclick }} print_disp Csak akkor igaz a feltétel, ha be van kapcsolva a nyomtatás funkció.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lehet bekapcsolni a Termék funkciók használata beállítás Kinyomtatom jelölőnégyzetével.

{% if print_disp %} .....

{% endif %} print_onclick Az nyomtatás funkcióhoz tartozó gomb onclick attribútum értékét adja vissza.

{{ print_onclick }} question_disp Csak akkor igaz a feltétel, ha a kérdés a termékről funkció be van kapcsolva.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lehet bekapcsolni a Termék funkciók használata beállítás Kérdés a termékről jelölőnégyzetével.

{% if question_disp %} .....

{% endif %} question_onclick Az kérdés a termékről funkcióhoz tartozó gomb onclick attribútum értékét adja vissza.

{{ question_onclick }} inquire_disp Csak akkor igaz a feltétel, ha az adott termék érdeklődjön státuszú.

{% if inquire_disp %} .....

{% endif %} inquire_onclick Az érdeklődjön gomb onclick attribútum értékét adja vissza.

{{ inquire_onclick }} gift_disp Csak akkor igaz a feltétel, ha az ajándéktermék funkció aktív az áruházban.

Ezt a Marketing / Kedvezmények / Ajándéktermékek menüpont alatt az Ajándéktermék szabályok lapfülön lévő Ajándéktermék használata kapcsolóval lehet beállítani.

{% if gift_disp %} .....

{% endif %} gift_script_ajax_url Az ajándéktermékek rész betöltéséért felelős AJAX hívás URL-t adja vissza.

{{ gift_script_ajax_url }} bundle_products_disp Csak akkor igaz a feltétel, ha csomagban is vásárolható a termék.

{% if bundle_products_disp %} .....

{% endif %} bundle_products_script_ajax_url A csomagtermékek rész betöltéséért felelős AJAX hívás URL-t adja vissza.

{{ bundle_products_script_ajax_url }} cross_disp Csak akkor igaz a feltétel, ha be van állítva, hogy a kiegészítő termékek kiemelt helyen, keresztértékesítési lehetőségként jelenjenek meg.

{% if cross_disp %} .....

{% endif %} cross_script_ajax_url A keresztértékesítési rész betöltéséért felelős AJAX hívás URL-t adja vissza.

{{ cross_script_ajax_url }} credit_disp Csak akkor igaz a feltétel, ha legalább egy hitel típusú fizetési mód be van kapcsolva az áruházban.

{% if credit_disp %} .....

{% endif %} cetelem_disp Csak akkor igaz a feltétel, ha be van kapcsolva a Cetelem áruhitel speciális fizetési mód megjelenése termék részletek oldalon.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Cetelem speciális fizetési mód beállításainál a Megjelenjen a termék részletek oldalon a hitel kalkulátor kapcsolóval lehet állítani.

{% if cetelem_disp %} .....

{% endif %} cetelem_content A Cetelem áruhitelhez kapcsolódó tartalmat adja vissza.

{{ cetelem_content }} cofidis_disp Csak akkor igaz a feltétel, ha be van kapcsolva a Cofidis áruhitel speciális fizetési mód megjelenése termék részletek oldalon.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Bankkártyás, Speciális fizetési módok menüpont alatt a Cofidis speciális fizetési mód beállításainál a Megjelenjen a termék részletek oldalon a hitel kalkulátor kapcsolóval lehet állítani.

{% if cofidis_disp %} .....

{% endif %} cofidis_content A Cofidis áruhitelhez tartozó tartalmat adja vissza.

{{ cofidis_content }} shop_id Az áruház egyedi azonosítóját adja vissza.

{{ shop_id }} long_desc_disp Csak akkor igaz a feltétel, ha a termék részletes tulajdonságok mezője ki van töltve.

{% if long_desc_disp %} .....

{% endif %} long_desc A termék részletes tulajdonságait adja vissza.

{{ long_desc }} qty_discount_disp Csak akkor igaz a feltétel, ha tartozik mennyiségi kedvezmény a termékhez.

{% if qty_discount_disp %} .....

{% endif %} qty_discount_rows A termékhez tartozó mennyiségi kedvezmény sorainak tömbjét adja vissza.

{% for row in qty_discount_rows %} .....

{% endfor %} row.from Az adott kedvezmény sor "tól" értékét adja vissza.

{{ row.from }} row.to_disp Csak akkor igaz a feltétel, ha az adott kedvezmény sornál nincs megadva "ig" érték.

{% if row.to_disp %} .....

{% endif %} row.to Az adott kedvezmény sor "ig" értékét adja vissza.

{{ row.to }} row.no_discount Csak akkor igaz a feltétel, ha az adott kedvezmény sornál nincs tényleges kedvezmény.

{% if row.no_discount %} .....

{% endif %} row.percent Csak akkor igaz a feltétel, ha az adott kedvezmény sornál százalékos a kedvezmény mértéke.

{% if row.percent %} .....

{% endif %} row.discount_amount Az adott kedvezmény sor kedvezmény mértékét adja vissza, mely vagy százalék érték vagy összeg.

{{ row.discount_amount }} row.discount_price Az adott kedvezmény sorhoz tartozó kedvezményes termék árat adja vissza.

{{ row.discount_price }} products_in_bundle_disp Csak akkor igaz a feltétel, ha a termék csomagtermék.

{% if products_in_bundle_disp %} .....

{% endif %} additional_products_disp Csak akkor igaz a feltétel, ha a termékhez van rendelve kiegészítő termék.

Amennyiben a kiegészítő termékek alapján a keresztértékesítési beállítást bekapcsolta a termék részletek oldalon, úgy ez a feltétel hamissá válik, hiába vannak hozzáadva kiegészítő termékek, csak az egyik funkció jelenhet meg.

{% if additional_products_disp %} .....

{% endif %} similar_products_disp Csak akkor igaz a feltétel, ha a termékhez van rendelve hasonló termék.

{% if similar_products_disp %} .....

{% endif %} data_disp Csak akkor igaz a feltétel, ha tartozik a termékhez megjelenítendő adat.

{% if data_disp %} .....

{% endif %} reviews_disp Csak akkor igaz a feltétel, ha be van kapcsolva a termékvéleményezés funkció.

A funkciót a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfül A látogatók írhatnak véleményt a termékekről? beállításhoz tartozó Igen, a beépített funkció segítségével opció segítségével lehet bekapcsolni.

{% if reviews_disp %} .....

{% endif %} custom_sections A termékhez beállított további lapfülek tömbjét adja vissza.

{% for section in custom_sections %} .....

{% endfor %} section.content_disp Csak akkor igaz a feltétel, ha van tartalma az adott további lapfülnek.

{% if section.content_disp %} .....

{% endif %} section.num Az adott további lapfül sorszámát adja vissza.

{{ section.num }} section.title Az adott további lapfül címét adja vissza.

{{ section.title }} section.content Az adott további lapfül tartalmát adja vissza.

{{ section.content }} custom_section_[1|2|3]_disp Csak akkor igaz a feltétel, ha az [1|2|3].

további lapfülnek van tartalma.

{% if custom_section_1_disp %} .....

{% endif %} custom_section_[1|2|3]_title Az [1|2|3].

további lapfül címét adja vissza.

{{ custom_section_1_title }} custom_section_[1|2|3]_content Az [1|2|3].

további lapfül tartalmát adja vissza.

{{ custom_section_1_content }} status_[1|2|3]_disp Csak akkor igaz a feltétel, ha a terméknél be van állítva az [1|2|3].

termék státusz.

{% if status_1_disp %} .....

{% endif %} status_[1|2|3]_link_disp Csak akkor igaz a feltétel, ha a terméknél be van állítva az [1|2|3].

termék státusz és be van kapcsolva a státuszhoz tartozó speciális kategória.

Ezt úgy kapcsolhatod be, ha a Termékek / Speciális kategóriák kezelése menüpont alatt az adott speciális kategóriát kiválasztva a legördülő menüben a Kategória megjelenés beállításnál a URL-en elérhető opciót bejelölöd.

{% if status_1_link_disp %} .....

{% endif %} status_[1|2|3] Az [1|2|3].

termék státusz nevét adja vissza.

{{ status_1 }} params_disp Csak akkor igaz a feltétel, ha a terméknek van legalább egy olyan paramétere, ami normál helyen jelenik meg.

Ezt a Beállítások / Termék beállítások / Termék paraméterek menüpontban az adott paramétert szerkesztve a Termék oldalon megjelenhet beállításnál a Igen opcióval lehet beállítani.

{% if params_disp %} .....

{% endif %} params A termékhez tartozó normál paraméterek tömbjét adja vissza.

{% for param in params %} .....

{% endfor %} param.id Az adott normál paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott normál paraméter nevét adja vissza.

{{ param.title }} param.value Az adott normál paraméter értékét adja vissza.

{{ param.value }} param.desc_disp Csak akkor igaz a feltétel, ha az adott normál paraméterhez tartozik leírás.

{% if param.desc_disp %} .....

{% endif %} param.desc Az adott normál paraméter leírását adja vissza.

{{ param.desc }} param.type Az adott normál paraméter típusát adja vissza.

{{ param.type }} sku_disp Csak akkor igaz a feltétel, ha engedélyezve van az áruházban a cikkszámok megjelenítése.

A beállítás a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Cikkszám szekciójában található Cikkszámok elrejtése néven található.

{% if sku_disp %} .....

{% endif %} sku Az adott termékhez tartozó cikkszámot adja vissza.

{{ sku }} products_in_bundle A csomagtermékben szereplő termékek ciklusa.

A csomagban lévő termékek megjelenő számát lehet korlátozni a products_in_bundle_max_count back-end változó segítségével.

{{ backvar(products_in_bundle_max_count,99) }} ...

{% for product in products_in_bundle %} .....

{% endfor %} product.only_in_bundle Csak akkor igaz a feltétel, ha az adott termék csak csomagban vásárolható.

{% if product.only_in_bundle %} .....

{% endif %} product.url Az adott termék részletek oldalára mutató URL-t adja vissza.

{{ product.url }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.img_url Az adott termék képének forrás URL-ét adja vissza.

Alapértelmezetten 100x100-as képet ad vissza, de a products_in_bundle_img_maxwidth és products_in_bundle_img_maxheight back-end változókkal felül lehet definiálni ezt.

{{ backvar(products_in_bundle_img_maxwidth,160) }} {{ backvar(products_in_bundle_img_maxheight,160) }} ...

{{ product.img_url }} product.img_alt Az adott termék képének alt attribútum értékét adja vissza.

{{ product.img_alt }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.price_disp Csak akkor igaz a feltétel, ha az adott termék ára megjelenik.

{% if product.price_disp %} .....

{% endif %} product.price Az adott termék árát adja vissza.

{{ product.price }} product.price_sale Az adott termék akciós árát adja vissza.

{{ product.price_sale }} product.unit Az adott termék mennyiségi egységét adja vissza.

{{ product.unit }} product.sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós.

{% if product.sale_disp %} .....

{% endif %} [additional|similar]_products A kiegészítő/hasonló termékek tömbjét adja vissza.

Itt back-end változókkal meghatározhatja, hogy hány darab jelenjen meg maximum, függetlenül attól, hogy az adminisztrációs felületen mennyi kiegészítő/hasonló terméket adott hozzá.

{{ backvar(additional_product_max_count_auto,99) }} {{ backvar(similar_product_max_count_auto,99) }} ...

{% for product in additional_products %} .....

{% endfor %} product.url Az adott termék részletek oldalára mutató URL-t adja vissza.

{{ product.url }} product.name Az adott termék nevét adja vissza.

{{ product.name }} product.img_url Az adott termék képének forrás URL-t adja vissza.

Ez alapértelmezetten az eredeti méretben adja vissza a termékképet, de back-end változókkal felül lehet definiálni, mind a kiegészítő, mind a hasonló termékek esetében külön-külön.

{{ backvar(similar_product_img_maxwidth,300) }} {{ backvar(similar_product_img_maxheight,300) }} {{ backvar(additional_product_img_maxwidth,220) }} {{ backvar(additional_product_img_maxheight,220) }} ...

{{ product.img_url }} product.img_alt Az adott termék képének alt attribútum értékét adja vissza.

{{ product.img_alt }} product.sku Az adott termék cikkszámát adja vissza.

{{ product.sku }} product.price_disp Csak akkor igaz a feltétel, ha az adott termék ára megjelenik.

{% if product.price_disp %} .....

{% endif %} product.price Az adott termék árát adja vissza.

{{ product.price }} product.unit Az adott termék mennyiségi egységét adja vissza.

{{ product.unit }} product.sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós.

{% if product.sale_disp %} .....

{% endif %} product.sale_percent Az adott termék akciója általi kedvezmény mértékét adja vissza százalék értékben.

{{ product.sale_percent }} product.new_disp Csak akkor igaz a feltétel, ha az adott termék új státuszú.

{% if product.new_disp %} .....

{% endif %} product.stock_disp Csak akkor igaz a feltétel, ha az adott terméknél be van kapcsolva a raktárkezelés és a [kiegészítő|hasonló] termékek raktár kijelzése a enable_additional_products_stock és/vagy enable_similar_products_stock back-end változók megadásával szintén aktív.

{{ backvar(enable_similar_products_stock,1) }} {{ backvar(enable_additional_products_stock,1) }} ...

{% if product.stock_disp %} .....

{% endif %} product.stock_available Csak akkor igaz a feltétel, ha raktáron van az adott termék.

{% if product.stock_available %} .....

{% endif %} product.no_stock_but_buyable_disp Csak akkor igaz a feltétel, ha nincs raktáron az adott termék, de ennek ellenére vásárolható.

{% if product.no_stock_but_buyable_disp %} .....

{% endif %} product.price_sale_disp Csak akkor igaz a feltétel, ha az adott termékhez tartozik akciós ár.

{% if product.price_sale_disp %} .....

{% endif %} product.price_sale Az adott termék akciós árát adja vissza.

{{ product.price_sale }} Fontos! A kiegészítő/hasonló termékek és csomagban szereplő termékek betöltésének a módja megváltozott.

Korábban a termék részletek oldallal együtt került betöltésre, azonban az átalakítás eredményeként ezen szekciók AJAX betöltés eredményeként jelennek meg.

A régi megoldás is elérhető a továbbiakban, viszont a központi sablonjainkat az új megoldásra módosítottuk! additional_products_ajax_url A kiegészítő termékek AJAX-os betöltéséhez szükséges URL-t adja vissza.

Ez csak akkor ad vissza értéket, ha az AJAX-os betöltési mód aktiválva van a ajax_additional_products back-end változóval.

{{ backvar(ajax_additional_products,1) }} ...

{{ additional_products_ajax_url }} similar_products_ajax_url A hasonló termékek AJAX-os betöltéséhez szükséges URL-t adja vissza.

Ez csak akkor ad vissza értéket, ha az AJAX-os betöltési mód aktiválva van a ajax_similar_products back-end változóval.

{{ backvar(ajax_similar_products,1) }} ...

{{ similar_products_ajax_url }} products_in_bundle_ajax_url A csomagban szereplő termékek AJAX-os betöltéséhez szükséges URL-t adja vissza.

Ez csak akkor ad vissza értéket, ha az AJAX-os betöltési mód aktiválva van a ajax_bundle_product back-end változóval.

{{ backvar(ajax_bundle_product,1) }} ...

{{ products_in_bundle_ajax_url }} data_[1|2|3]_disp Csak akkor igaz a feltétel, ha meg van adva [1|2|3].

termék plusz adat.

{% if data_1_disp %} .....

{% endif %} data_[1|2|3]_title Az [1|2|3].

termék plusz adat nevét adja vissza.

{{ data_1_title }} data_[1|2|3]_value Az [1|2|3].

termék plusz adat értékét adja vissza.

{{ data_1_value }} point_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban a pontgyűjtő rendszer és a termék vásárlása után jár pont.

A funkciót a Marketing / Pontgyűjtés menüpont alatt a Pontgyűjtés használata kapcsolóval lehet beállítani.

{% if point_disp %} .....

{% endif %} point A termék után járó pontokat adja vissza.

{{ point }} min_qty_disp Csak akkor igaz a feltétel, ha van minimálisan vásárolható mennyiség beállítva a termékhez és egynél nagyobb értéket vesz fel.

{% if min_qty_disp %} .....

{% endif %} min_qty A minimálisan vásárolható mennyiséget adja vissza.

{{ min_qty }} unit_step_disp Csak akkor igaz a feltétel, ha van megadva lépésköz a terméknél és az nem "1".

{% if unit_step_disp %} .....

{% endif %} unit_step A termékhez tartozó lépésközt adja vissza, példák összefűzve a minimális mennyiségtől indulva.

{{ unit_step }} link_disp Csak akkor igaz a feltétel, ha a terméknél megadásra került "Gyártó vagy termék weboldal".

{% if link_disp %} .....

{% endif %} link_url A termékhez megadott "Gyártó vagy termék weboldal"-hoz tartozó URL-t adja vissza.

{{ link_url }} link_text A termékhez megadott "Gyártó vagy termék weboldal"-hoz tartozó szöveget adja vissza.

{{ link_text }} weight_disp Csak akkor igaz a feltétel, ha be van kapcsolva a tömeg kijelzés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék tömegének megjelenítése kapcsolóval lehet beállítani.

{% if weight_disp %} .....

{% endif %} weight A termék tömegét adja vissza.

{{ weight }} retargeting_div_product_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válassza ki mely oldalakat szeretné egyedivé tenni résznél a Termék részletek oldal aktív.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting sorában megjelenő Hozzáad gombra kattintva majd a működéséhez szükséges adatokat megadva lehet kezelni.

{% if retargeting_div_product_disp %} .....

{% endif %} retargeting_div_product A Retargeting működéséhez szükséges div tag-et adja vissza, amennyiben a termék raktáron van.

{{ retargeting_div_product }} stock_disabled Csak akkor igaz a feltétel, ha a raktárkezelés ki van kapcsolva a terméknél.

{% if stock_disabled %} .....

{% endif %} retargeting_div_out_of_stock A Retargeting működéséhez szükséges div tag-et adja vissza, amennyiben nincs raktáron a termék.

{{ retargeting_div_out_of_stock }} reviews_layout_num A termék véleményezésnek beállított sablon sorszámát adja vissza.

{{ reviews_layout_num }} reviews_count Az összes eddigi vélemény számát adja vissza.

{{ reviews_count }} reviews_max_count Az oldalon maximálisan megjelenő vélemények számát adja vissza.

Ennek alapértéke 5, amelyet a reviews_max_count back-end változó segítségével lehet módosítani.

{{ backvar(reviews_max_count,6) }} ...

{{ reviews_max_count }} reviews_score_avg Az összes eddigi vélemény átlag pontértékét adja vissza.

{{ reviews_score_avg }} reviews_score_percent Az összes eddigi vélemény átlag pontértékét adja vissza százalékosan.

{{ reviews_score_percent }} review_star_[1|2|3|4|5]_count Az összes eddigi [1|2|3|4|5] pontot kapott vélemény számát adja vissza.

{{ review_star_1_count }} pro_con_disp Csak akkor igaz a feltétel, ha aktív az előnyök és hátrányok kezelése az értékelés kapcsán.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont Termék vélemény beállítások lapfüle alatti Termék értékelés esetén az előnyök/hátrányok kezelése? beállítással van lehetőség módosítani.

{% if pro_con_disp %} .....

{% endif %} reviews A vélemények tömbjét adja vissza.

{% for review in reviews %} .....

{% endfor %} review.number Az adott vélemény sorszámát adja vissza.

{{ review.number }} review.score Az adott vélemény értékelését adja vissza.

{{ review.score }} review.date Az adott vélemény dátumát adja vissza.

{{ review.date }} review.time Az adott vélemény időpontját adja vissza.

{{ review.time }} review.author_name_disp Csak akkor igaz a feltétel, ha az adott véleményhez adtak meg véleményező nevet.

{% if review.author_name_disp %} .....

{% endif %} review.author_name Az adott véleményhez tartozó véleményező nevet adja vissza.

{{ review.author_name }} review.author_email Az adott véleményhez tartozó véleményező email címét adja vissza.

{{ review.author_email }} review.message Az adott vélemény szövegét adja vissza.

{{ review.message }} review.pro_disp Csak akkor igaz a feltétel, ha az adott véleménynél van megadva előny.

{% if review.pro_disp %} .....

{% endif %} review.pro Az adott véleményhez tartozó előnyt adja vissza.

{{ review.pro }} review.con_disp Csak akkor igaz a feltétel, ha az adott véleménynél van megadva hátrány.

{% if review.con_disp %} .....

{% endif %} review.con Az adott véleményhez tartozó hátrányt adja vissza.

{{ review.con }} reviews_facebook_disp Csak akkor igaz a feltétel, ha a Facebook véleményezés funkció van bekapcsolva.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfül A látogatók írhatnak véleményt a termékekről? beállítás Igen, a Facebook Comments segítségével opciójával lehet aktiválni.

{% if reviews_facebook_disp %} .....

{% endif %} reviews_facebook_content A Facebookos véleményezés funkció által generált tartalmat adja vissza.

{{ reviews_facebook_content }} review.images_disp Csak akkor igaz a feltétel, ha az adott véleménynél van feltöltve kép.

{% if review.images_disp %} .....

{% endif %} review.images Az adott véleményhez feltöltött képek tömbjét adja vissza.

{% for image in review.images %} .....

{% endfor %} image.url Az adott kép forrás URL-jét adja vissza.

{{ image.url }} review.admin_answer_disp Csak akkor igaz a feltétel, ha az adott véleményre az adminisztrátor válaszolt.

{% if review.admin_answer_disp %} .....

{% endif %} review.respondent Az adott véleményre válaszadó adminisztrátor nevét adja vissza.

{{ review.respondent }} review.admin_answer Az adott véleményre adott adminisztrátori választ adja vissza.

{{ review.admin_answer }} review.is_verified_customer Csak akkor igaz a feltétel, ha az adott véleményt egy igazolt vásárló írta.

{% if review.is_verified_customer %} .....

{% endif %} upload_review_images Csak akkor igaz a feltétel, ha az oldalon legalább egy kép van feltöltve a véleményekhez.

{% if upload_review_images %} .....

{% endif %} warehouses_disp Csak akkor igaz a feltétel, ha legalább egy be van állítva a raktárak közül, hogy megjelenjen a termék részletek oldalon a raktárkészlet listában.

Ez lehet fő raktár vagy további raktár is.

{% if warehouses_disp %} .....

{% endif %} warehouses A megjelenítendő raktárak tömbjét adja vissza.

{% for warehouse in warehouses %} .....

{% endfor %} warehouse.name Az adott raktár publikus nevét adja vissza.

{{ warehouse.name }} warehouse.id Az adott raktár azonosítóját adja vissza.

{{ warehouse.id }} warehouse.info Az adott raktárhoz megadott egyéb információt adja vissza.

{{ warehouse.info }} warehouse.info_disp Csak akkor igaz a feltétel, ha az adott raktárhoz van megadva egyéb információ.

{% if warehouse.info_disp %} .....

{% endif %} warehouse.stock_text_disp Csak akkor igaz a feltétel, ha az adott raktárhoz szöveges raktárkészlet kijelzés van beállítva.

Ezt a Termékek / Raktárkezelés / További raktárak menüpont alatt az adott raktár módosításánál lehet a Megjelenik a termék részletek oldalon a raktárkészlet listában beállítás Igen, megjelenik szövegesen a raktárkészlet értékével vezérelni.

{% if warehouse.stock_text_disp %} .....

{% endif %} warehouse.out_of_stock Csak akkor igaz a feltétel, ha az adott raktár készlete 0 vagy az alatti.

{% if warehouse.out_of_stock %} .....

{% endif %} warehouse.quantity Az adott raktár készletét adja vissza.

{{ warehouse.quantity }} warehouse.variant_infos_disp Csak akkor igaz a feltétel, ha az adott termék változatonkénti raktárkezelt.

{% if warehouse.variant_infos_disp %} .....

{% endif %} warehouse.variant_infos Az adott raktár változat információinak tömbjét adja vissza.

{% for variant_info in warehouse.variant_infos %} .....

{% endfor %} variant_info.name Az adott változat kombináció nevét adja vissza.

{{ variant_info.name }} variant_info.quantity Az adott változat kombinációhoz tartozó készlet mennyiséget adja vissza.

{{ variant_info.quantity }} variant_info.stock_text_disp Csak akkor igaz a feltétel, ha az adott raktárhoz szöveges raktárkészlet kijelzés van beállítva.

Ezt a Termékek / Raktárkezelés / További raktárak menüpont alatt az adott raktár módosításánál lehet a Megjelenik a termék részletek oldalon a raktárkészlet listában beállítás Igen, megjelenik szövegesen a raktárkészlet értékével vezérelni.

{% if variant_info.stock_text_disp %} .....

{% endif %} variant_info.out_of_stock Csak akkor igaz a feltétel, ha az adott változat kombináció raktár készlete 0 vagy az alatti.

{% if variant_info.out_of_stock %} .....

{% endif %} package_offers_disp Csak akkor igaz a feltétel, ha az aktuális termék szerepel aktív csomagajánlatban, ami megvásárolható.

{% if package_offers_disp %} .....

{% endif %} package_offers_url A csomagajánlatok lekéréshez szükséges URL-t adja vissza.

{{ package_offers_url }} storage_url Az áruház tárhelyéhez tartozó gyökér URL-t adja vissza.

{{ storage_url }} stickers A matricák tömbjén megy végig pozíció szerint.

A központi kinézet esetében eleve már átadott pozíció lista alapján kerülnek megjelenítésre a matricák.

{% for sticker in stickers[position] %} .....

{% endfor %} Használható pozíció értékek above Termékkép felett under Termékkép alatt top_left Termékképen jobb felül top_right Termékképen bal felül bottom_left Termékképen bal alul bottom_right Termékképen jobb alul sticker.sticker_id Az adott matrica egyedi azonosítóját adja vissza.

{{ sticker.sticker_id }} sticker.order Az adott matrica sorrend értékét adja vissza.

{{ sticker.order }} sticker.type Az adott matrica típusát adja vissza.

{{ sticker.type }} Használható típus értékek text Szöveg image Alapértelmezett képpel preset_image Egyedi képpel sticker.tooltip Az adott matricához tartozó információs szöveget adja vissza.

{{ sticker.tooltip }} sticker.caption Az adott matricához tartozó feliratot adja vissza.

{{ sticker.caption }} sticker.config Az adott matricához tartozó beállítások listáját tartalmazza.

{{ sticker.config }} sticker.config.preset_image_index Az adott matricához beállított alapértelmezett kép indexét adja vissza.

{{ sticker.config.preset_image_index }} sticker.config.bg_color Az adott matricához beállított háttérszín HEX színkódját adja vissza.

{{ sticker.config.bg_color }} sticker.config.font_color Az adott matricához beállított betűszín HEX színkódját adja vissza.

{{ sticker.config.font_color }} sticker.config.font_weight Az adott matricához beállított betűvastagságot adja vissza.

{{ sticker.config.font_weight }} sticker.config.sticker_size Az adott matricához beállított matrica méret értékét adja vissza.

{{ sticker.config.sticker_size }} sticker.config.font_size Az adott matricához beállított szöveg méret értékét adja vissza.

{{ sticker.config.font_size }} sticker.config.image_extension Az adott matricához feltöltött kép kiterjesztését adja vissza.

Ez csak az egyedi képes típusnál van értelmezve.

{{ sticker.config.image_extension }} sticker.config.border_width Az adott matricához beállított keret vastagságát adja vissza.

{{ sticker.config.border_width }} sticker.config.border_style Az adott matricához beállított keret stílusát adja vissza.

{{ sticker.config.border_style }} sticker.config.border_color Az adott matricához beállított keretszín HEX értékét adja vissza.

{{ sticker.config.border_color }} sticker.config.preset_image Az adott matricához beállított alapértelmezett képet adja vissza SVG tag formájában (HTML tartalom).

{{ sticker.config.preset_image }} is_subscribable Csak akkor igaz a feltétel, ha a termék előfizethető is vagy csak előfizethető.

Ezt a termék adatlapján a Alapadatok lapfül Termék előfizetés beállításánál tudod állítani.

{% if is_subscribable %} .....

{% endif %} one_time_purchasable Csak akkor igaz a feltétel, ha a termék előfizethető is, azaz nem csak előfizetésre tudod vásárolnis.

{% if one_time_purchasable %} .....

{% endif %} subscription_periods Az előfizetési ciklusok tömbjét adja vissza.

{% for period in subscription_periods %} .....

{% endfor %} period.checked Csak akkor igaz a feltétel, ha az adott előfizetési periódus van kiválasztva.

{% if period.checked %} .....

{% endif %} period.length Az adott előfizetési periódus hosszát adja vissza, a napok számát.

{{ period.length }} text.quick_order A gyorsrendelés gomb feliratát adja vissza.

{{ text.quick_order }} Gyorsrendelés text.package_offers A csomagajánlatok szekció címét adja vissza.

{{ text.package_offers }} Csomagajánlatok text.verified_customer Az igazolt vásárlás címke feliratát adja adja vissza.

{{ text.verified_customer }} Igazolt vásárlás text.images A képek címke feliratát adja adja vissza.

{{ text.images }} Képek text.advantages Az előnyök feliratát adja vissza.

{{ text.advantages }} Előnyök text.disadvantages Az hátrányok feliratát adja vissza.

{{ text.disadvantages }} Hátrányok text.reviews_avg Az átlagos értékelés feliratát adja vissza.

{{ text.reviews_avg }} Átlagos értékelés text.status_new Az új státusz feliratát adja vissza.

{{ text.status_new }} Új text.start Az akció kezdete felirat szövegét adja vissza.

{{ text.common.start }} Kezdete text.end Az akció vége szövegét adja vissza.

{{ text.common.end }} Vége text.while_stock_lastst A készlet erejéig szöveget adja vissza.

{{ text.while_stock_lasts }} A készlet erejéig! text.status_no_stock A nincs raktáron feliratot adja vissza.

{{ text.status_no_stock }} Nincs raktáron text.status_on_stock A nincs raktáron feliratot adja vissza.

{{ text.status_on_stock }} Raktáron text.unit_price Az egységár címke feliratát adja vissza.

{{ text.unit_price }} Egységár text.need_login_to_prices A bejelentkezéshez kötött ár megjelenítés szövegét adja vissza.

{{ text.need_login_to_prices }} Az árak megtekintéséhez kérem lépjen be! text.status_not_buyable A nem vásárolható feliratot adja vissza.

{{ text.status_not_buyable}} Nem vásárolható! text.button_inquire Az érdeklődjön gomb feliratát adja vissza.

{{ text.button_inquire }} Érdeklődjön text.button_add_to_cart A kosár gomb feliratát adja vissza.

{{ text.button_add_to_cart }} Kosárba text.more_reviews_and_write_review A termékvélemények oldal gomb feliratát adja vissza.

{{ text.more_reviews_and_write_review }} További vélemények és vélemény írás text.available_quantities A lépésközhöz tartozó feliratot adja vissza.

{{ text.available_quantities }} Választható mennyiségek text.minimum_order_quantity A minimálisan vásárolható mennyiség címke feliratát adja vissza.

{{ text.minimum_order_quantity }} Min.

rendelhető mennyiség text.weight A tömeg címke feliratát adja vissza.

{{ text.weight }} Tömeg text.sku A cikkszám címke feliratát adja vissza.

{{ text.sku }} Cikkszám text.website A weboldal címke feliratát adja vissza.

{{ text.website }} Weboldal text.only_in_bundle A csak csomagban kapható feliratot adja vissza.

{{ text.only_in_bundle }} Csak csomagban kapható! text.dont_want_plus_service A nem kérek plusz szolgáltatás feliratot adja vissza.

{{ text.dont_want_plus_service }} Nem kérek plusz szolgáltatást text.points_for_purchase A vásárlás után járó pontok címke feliratát adja vissza.

{{ text.points_for_purchase }} A vásárlás után járó pontok text.sale_countdown Az akció visszaszámláló feliratát adja vissza.

{{ text.sale_countdown }} Akcióból hátralévő idő text.day A nap címke feliratát adja vissza.

{{ text.day }} nap text.hour Az óra címke feliratát adja vissza.

{{ text.hour }} óra text.min A perc címke feliratát adja vissza.

{{ text.min }} perc text.sec A másodperc címke feliratát adja vissza.

{{ text.sec }} másodperc text.recommend Az ajánlom az ismerősömnek gomb feliratát adja vissza.

{{ text.recommend }} Ajánlom text.button_print A nyomtatás gomb feliratát adja vissza.

{{ text.button_print }} Nyomtat text.comparison Az összehasonlítás gomb feliratát adja vissza.

{{ text.comparison }} Összehasonlítás text.delete_from_compare Az összehasonlításból való törlés gomb feliratát adja vissza.

{{ text.delete_from_compare }} Törlés összehasonlításból text.question_about_product A kérdés a termékről gomb feliratát adja vissza.

{{ text.question_about_product }} Kérdés a termékről text.credit_calculator A hitelkalkulátor címke feliratát adja vissza.

{{ text.credit_calculator }} Hitelkalkulátor text.cetelem_custom_text_1 A Cetelem hitelkalkulátor szekció első szövegét adja vissza.

{{ text.cetelem_custom_text_1 }} Ha részletfizetéssel vásárolná meg a terméket, helyezze a kosárba, majd a fizetési módnál jelölje be Cetelem Online Áruhitelt.

text.cetelem_custom_text_2 A Cetelem hitelkalkulátor szekció második szövegét adja vissza.

{{ text.cetelem_custom_text_2 }} [unas_shop_company_name] a Magyar Cetelem Bank Zrt.

hitelközvetítője, a Bank a hitelbírálathoz szükséges dokumentumok meghatározásának, valamint a hitelbírálat jogát fenntartja.

A Bank a pénzügyi szervezetek Magatartási Kódexének alávetette magát.

text.details A részletes leírás szekció feliratát adja vissza.

{{ text.details }} Részletek text.quantity_discount A mennyiségi kedvezmény rész feliratát adja vissza.

{{ text.quantity_discount }} Mennyiségi kedvezmény text.products_in_bundle A csomagban található termékek szekció feliratát adja vissza.

{{ text.products_in_bundle }} Csomag tartalma text.additional_products A kiegészítő termékek szekció feliratát adja vissza.

{{ text.additional_products }} Kiegészítő termékek text.similar_products A hasonló termékek szekció feliratát adja vissza.

{{ text.similar_products }} Hasonló termékek text.data Az adatok szekció feliratát adja vissza.

{{ text.data }} Adatok text.reviews A vélemények szekció feliratát adja vissza.

{{ text.reviews }} Vélemények text.quantity A mennyiség címke feliratát adja vissza.

{{ text.quantity }} Mennyiség text.discount A kedvezmény címke feliratát adja vissza.

{{ text.discount }} Kedvezmény text.base_data Az alapadatok szekció feliratát adja vissza.

{{ text.base_data }} Alapadatok text.product_price A termék ára címke feliratát adja vissza.

{{ text.product_price }} Termék ára text.question_no_review Amennyiben még nincs termék vélemény, az ehhez tartozó szekció feliratát adja vissza.

{{ text.question_no_review }} Még nem írt véleményt a termékről? text.button_write_review A véleményírás gomb feliratát adja vissza.

{{ text.button_write_review }} Véleményt írok! text.question_no_review A legyen ön az első véleményező feliratot adja vissza.

{{ text.question_no_review }} Legyen Ön az első, aki véleményt ír! text.review A vélemény címke feliratát adja vissza.

{{ text.review }} vélemény text.status_orderable A rendelhető státusz feliratát adja vissza.

{{ text.status_orderable }} Rendelhető text.select_file A fájl kiválasztása gomb feliratát adja vissza.

{{ text.select_file }} fájl kiválasztása text.cheaper_in_bundle A csomagban olcsóbb szekció feliratát adja vissza.

{{ text.cheaper_in_bundle }} Csomagban olcsóbb text.gift Az ajándék szekció feliratát adja vissza.

{{ text.gift }} Ajándék text.previous_product Az előző termék feliratot adja vissza.

{{ text.previous_product }} Előző termék text.next_product A következő termék feliratot adja vissza.

{{ text.next_product }} Következő termék text.status_of_stocks A raktárkészletek feliratot adja vissza.

{{ text.status_of_stocks }} Raktárkészletek text.other_stocks A további raktárak feliratot adja vissza.

{{ text.other_stocks }} További raktárak text.looking_for_discount A kezvezmények részhez tartozó feliratot adja vissza.

{{ text.looking_for_discount }} Kedvezményeket keres? text.products_in_bundle_sub_text A csomag részei szekció alcímét adja vissza.

{{ text.products_in_bundle_sub_text }} A csomagtermék az alábbi termékeket tartalmazza a megadott mennyiségekben.

A termékeket megtekintheti és megvásárolhatja áruházunkban külön-külön is.

text.base_price Az alapár címke feliratát adja vissza.

{{ text.base_price }} Alapár text.select_subscription_period A válassz előfizetési ciklust címke feliratát adja vissza.

{{ text.select_subscription_period }} Válassz előfizetési ciklust text.one_time_purchase Az egyszeri vásárlás feliratát adja vissza.

{{ text.one_time_purchase }} Egyszeri vásárlás text.day A nap feliratot adja vissza.

{{ text.day }} nap

---

*Original source: [https://unas.hu/tudastar/design/termek-reszletek-oldaltartalom](https://unas.hu/tudastar/design/termek-reszletek-oldaltartalom)*
