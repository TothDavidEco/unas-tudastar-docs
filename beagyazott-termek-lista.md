# Beágyazott termék lista

> **Source:** https://unas.hu/tudastar/design/beagyazott-termek-lista  
> **Crawled:** 2025-09-17T08:14:41.234Z

---

Beágyazott termék lista A termék lista oldalon jelennek meg az adott kategóriában vagy ajánlóban szereplő termékek.

Ezen sablon elemeit használják fel a Beágyazott elemek > Termék lista - ajánló, Beágyazott elemek > Termék lista email, Beágyazott elemek > Termék lista - marketing célú és Beágyazott elemek > Termék lista - marketing célú felugró oldalak.

A sablonhoz tartozó fájl: embed_product_list_1.html logged_in Csak akkor igaz a feltétel, ha be van lépve a vásárló az áruházba.

{% if logged_in %} .....

{% endif %} infinite_scroll_enabled Csak akkor igaz a feltétel, ha be van kapcsolva a listaoldalon a végtelen görgetés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Termék lapfül Nézet szekciójában lévő A termék listában "végtelen görgetés" beállítással lehet ki- és bekapcsolni.

{% if infinite_scroll_enabled %} .....

{% endif %} infinite_scroll_disp Csak akkor igaz a feltétel, ha az oldal a végtelen görgetés okán töltött be.

{% if infinite_scroll_disp %} .....

{% endif %} infinite_scroll A végtelen görgetés működéséhez szükséges tartalmat adja vissza.

{{ infinite_scroll }} infinite_scroll_loading A végtelen görgetés betöltéséhez szükséges tartalmat adja vissza.

{{ infinite_scroll_loading }} ajax_filter_reload_disp Csak akkor igaz a feltétel, ha az oldal a szűrés okán töltött be AJAX használatával.

{% if ajax_filter_reload_disp %} .....

{% endif %} product_tooltip_enabled Csak akkor igaz a feltétel, ha be van állítva a terméklistában a gyorsnézet beállítása.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Termékkel kapcsolatos szekciójában lévő Termék kép fölötti egérmutatónál felugró részletek ablak beállítással lehet ki- és bekapcsolni.

{% if product_tooltip_enabled %} .....

{% endif %} cat_name Az aktuális kategória nevét adja vissza, ha létezik ez az érték.

Tipikusan ajánlóknál nincs értelmezve, ahol több kategóriából kerülnek a listába termékek.

{{ cat_name }} cat_main_id Az adott listaoldal főkategóriájának az azonosítóját adja vissza.

{{ cat_main_id }} cat_main_name Az adott listaoldal főkategóriájának a nevét adja vissza.

{{ cat_main_name }} product_num_start A listában szereplő első termék sorszámát adja vissza a listában.

{{ product_num_start }} product_num_end A listában szereplő utolsó termék sorszámát adja vissza a listában.

{{ product_num_end }} start_script A termék lista oldal működéséhez szükséges szkriptet adja vissza.

{{ start_script }} products_disp Csak akkor igaz a feltétel, ha van termék, ami megjelenik a termék lista oldalon.

{% if products_disp %} .....

{% endif %} view_select_top Csak akkor igaz a feltétel, ha az oldal tetején megjelenhet az oldalkinézet váltó.

{% if view_select_top %} .....

{% endif %} view_select_bottom Csak akkor igaz a feltétel, ha az oldal alján megjelenhet az oldalkinézet váltó.

{% if view_select_bottom %} .....

{% endif %} Fontos! Az oldalkinézet váltóhoz kapcsolódó beállítást a Beállítások / Alapbeállítások menüpont alatt a Termék lapfül Nézet szekciójában találhatod meg A vásárló változtathat a termék lista nézeten néven.

Az adott beállítás az adott mező(ke)t teszi igazzá.

design_[1|2|3]_selected Csak akkor igaz a feltétel, ha az [1|2|3] azonosítójú oldalkinézet az aktuálisan kiválasztott.

{% if design_1_selected %} .....

{% endif %} product_ordering_top Csak akkor igaz a feltétel, ha az oldal tetején megjelenik a sorbarendezés funkció.

{% if product_ordering_top %} .....

{% endif %} product_ordering_bottom Csak akkor igaz a feltétel, ha az oldal alján megjelenik a sorbarendezés funkció.

{% if product_ordering_bottom %} .....

{% endif %} Fontos! Az sorrendváltóhoz kapcsolódó beállítást a Beállítások / Alapbeállítások menüpont alatt a Termék lapfül Sorrend szekciójában találhatod meg A vásárló változtathat a termék sorrenden néven.

Az adott beállítás az adott mező(ke)t teszi igazzá.

product_ordering_top_form_start Az oldal tetején lévő sorrendváltó működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ product_ordering_top_form_start }} product_ordering_top_form_end Az oldal tetején lévő sorrendváltó működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ product_ordering_top_form_end }} product_ordering_bottom_form_start Az oldal alján lévő sorrendváltó működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ product_ordering_bottom_form_start }} product_ordering_bottom_form_end Az oldal alján lévő sorrendváltó működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ product_ordering_bottom_form_end }} product_ordering_types A termék sorbarendezési lehetőségeinek a tömbjét adja vissza.

{% for product_ordering_type in product_ordering_types %} .....

{% endfor %} product_ordering_type.value Az adott sorbarendezési lehetőség értékét adja vissza.

(Működéshez szükséges érték) {{ product_ordering_type.value }} product_ordering_type.selected Csak akkor igaz a feltétel, ha az adott sorbarendezési lehetőség van kiválasztva.

Ennek alapértékét a Beállítások / Alapbeállítások menüpont alatt a Termék lapfülön lévő Sorrend szekcióban szereplő Termékek sorrendje beállítás adja, azonban a vásárló ha átállítja, akkor attól kezdve úgy fog megjelenni nála, session-ben tárolódik az érték.

{% if product_ordering_type.selected %} .....

{% endif %} product_ordering_type.name Az adott sorbarendezési lehetőség nevét adja vissza.

{{ product_ordering_type.name }} paging_disp Csak akkor igaz a feltétel, ha legalább két oldalnyi termék van a termék listában és a végtelen görgetés funkció nincs bekapcsolva.

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} login_needed Csak akkor igaz a feltétel, ha bejelentkezéshez kötött az árak megjelenítése és nincs belépett vásárló.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Csak belépés után láthatók az árak beállítással lehet módosítani.

{% if login_needed %} .....

{% endif %} product_list_form_start A termék lista oldal működéséhez szükséges form nyitó tag-et adja vissza.

{{ product_list_form_start }} product_list_form_end A termék lista oldal működéséhez szükséges form lezáró tag-et adja vissza.

{{ product_list_form_end }} cat_main_id Az aktuális termék lista főkategóriájának (első szintű kategóriájának) az azonosítóját adja vissza.

{{ cat_main_id }} cat_main_name Az aktuális termék lista főkategóriájának (első szintű kategóriájának) a nevét adja vissza.

{{ cat_main_name }} stock_text_only Csak akkor igaz a feltétel, ha raktárkezelésnél a „VAN” - „NINCS” beállítás aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lepfül Termék megjelenések szekciójában lévő Raktárkészlet kijelzése beállítás Igen, látható legyen a termékeknél a "VAN" vagy a "NINCS" felirat értékével állíthatod be.

{% if stock_text_only %} .....

{% endif %} favourites_page Csak akkor igaz a feltétel, ha van belépett vásárló és a profil oldal kedvencek szekcióján áll.

{% if favourites_page %} .....

{% endif %} logged_in Csak akkor igaz a feltétel, ha a vásárló belépett az áruházba.

{% if logged_in %} .....

{% endif %} price_unit_exists Csak akkor igaz a feltétel, ha a termék listában legalább egy terméknél van másodlagos egységár érték.

{% if price_unit_exists %} .....

{% endif %} product_list_type A termék lista oldal típusát adja vissza.

A box típus esetén a sablon számát kell behelyettesíteni, amit a sablon elnevezésében használhat, például box_product_list_5.html esetén box_5.

{{ product_list_type }} product_list | product_list_ref | product_list_cat | favourites | box_[x] products A termékek tömbjét adja vissza.

{% for product in products %} .....

{% endfor %} product.class Az adott termékhez tartozó egyedi osztály(oka)t adja vissza.

{{ product.class }} product.id Az adott termékhez tartozó egyedi azonosítót adja vissza.

{{ product.id }} product.url Az adott termék részletek oldalára mutató URL-t adja vissza.

{{ product.url }} product.sku_disp Csak akkor igaz a feltétel, ha engedélyezve van az áruházban a cikkszámok megjelenítése és nincs letiltva a lista oldalon való megjelenésük.

A globális beállítás a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Cikkszám szekciójában található Cikkszámok elrejtése néven.

A termék lista oldalon való elrejtésére a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Cikkszám szekciójában található Terméklista oldalon megjelenjen a cikkszám beállítás szolgál.

{% if product.sku_disp %} .....

{% endif %} product.sku Az adott termékhez tartozó cikkszámot adja vissza.

{{ product.sku }} product.review_enabled Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban a beépített termékvéleményezés funkció és lista oldalon is engedélyezve van a enable_reviews back-end változóval.

Ezt a Marketing / Vélemény, Szavazás, Fórum / Vélemény menüpont alatt a Termék vélemény beállítások lapfülön lévő A látogatók írhatnak véleményt a termékekről? beállítás Igen, a beépített funkció segítségével opciójával lehet bekapcsolni.

{{ backvar(enable_reviews,1) }} ...

{% if product.review_enabled %} .....

{% endif %} product.review_disp Csak akkor igaz a feltétel, ha az adott termékhez legalább egy véleményt írtak már.

{% if product.review_disp %} .....

{% endif %} product.review_count Az adott termékre eddig leadott értékelések számát adja vissza.

{{ product.review_count }} product.review_avg Az adott termék eddigi értékeléseinek az átlagát adja vissza.

{{ product.review_avg }} product.review_percent Az adott termék kapcsán a vélemények alapján a maximálisan szerezhető pontokból kapott pontok arányát adja vissza.

{{ product.review_percent }} product.name Az adott termék nevét adja vissza.

{{ product.name }} Fontos! A fő termékképre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a main_img_resize_ratio back-end változóval.

A kis méretű fő termékképre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a main_img_thumbnail_resize_ratio back-end változóval.

Az alternatív termékképekre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a alt_img_resize_ratio back-end változóval.

A kis méretű alternatív termékképekre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a alt_img_thumbnail_resize_ratio back-end változóval.

Ezek a back-end változók felülírják a globális design beállítást az adott oldalra vonatkozóan.

product.img_exists Csak akkor igaz a feltétel, ha az adott termékhez lett feltöltve főkép.

{% if product.img_exists %} .....

{% endif %} product.img_url Az adott termék főképének forrás URL-ét adja vissza.

Alapértelmezetten a képet eredeti méretével adja vissza, de ez felüldefiniálható változókkal.

A legenerált kép maximális szélességét a main_img_maxwidth, a maximális magasságát a main_img_maxheight back-end változónak adott értékkel lehet.

{{ backvar(main_img_maxheight,200) }} {{ backvar(main_img_maxwidth,200) }} .....

{{ product.img_url }} product.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termékhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_retina_exists %} .....

{% endif %} product.img_retina_url Az adott termékhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_retina_url }} product.img_retina_size Az adott termékhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_retina_size }} product.img_thumbnail_url Az adott termék kis méretű főképének forrás URL-ét adja vissza, ha a szükséges back-end változókat definiálja a sablon elején.

A kis méretű kép maximális szélességét a main_img_thumbnail_maxwidth, a maximális magasságát a main_img_thumbnail_maxheight változónak adott értékkel lehet megadni.

{{ backvar(main_img_thumbnail_maxheight,200) }} {{ backvar(main_img_thumbnail_maxwidth,200) }} .....

{{ product.img_thumbnail_url }} product.img_thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termék kis méretű főképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.img_thumbnail_retina_exists %} .....

{% endif %} product.img_thumbnail_retina_url Az adott termék kis méretű főképéhez tartozó retina kép forrás URL-t adja vissza.

{{ product.img_thumbnail_retina_url }} product.img_thumbnail_retina_size Az adott termék kis méretű főképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.img_thumbnail_retina_size }} product.img_alt Az adott termék főképéhez tartozó alt attribútum értékét adja vissza.

{{ product.img_alt }} product.img_id Az adott termék főképéhez tartozó id attribútum értékét adja vissza.

{{ product.img_id }} product.alt_images_disp Csak akkor igaz a feltétel, ha az adott termékhez vannak feltöltve alternatív termékképek és engedélyezve van az alternatív képek generálása.

Ehhez a enable_alt_images back-end változónak kell 1 értéket adni.

{{ backvar(enable_alt_images,1) }} .....

{% if product.alt_images_disp %} .....

{% endif %} product.alt_images_count Az adott termékhez tartozó alternatív termékképek számát adja vissza.

{{ product.alt_images_count }} product.alt_images Az adott termékhez tartozó alternatív termékképek tömbjét adja vissza.

{% for alt_img in product.alt_images %} .....

{% endfor %} alt_img.url Az adott alternatív termékkép forrás URL-t adja vissza.

Alapértelmezetten a képet eredeti méretével adja vissza, de ez felüldefiniálható back-end változókkal.

A legenerált alternatív kép maximális szélességét a alt_img_maxwidth, a maximális magasságát a alt_img_maxheight változónak adott értékkel lehet kezelni.

{{ backvar(alt_img_maxheight,200) }} {{ backvar(alt_img_maxwidth,200) }} .....

{{ alt_img.url }} alt_img.retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az adott alternatív termékképhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img.retina_exists %} .....

{% endif %} alt_img.retina_url Az adott alternatív termékképhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img.retina_url }} alt_img.retina_size Az adott alternatív termékképhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img.retina_size }} alt_img.thumbnail_url Az adott alternatív kis méretű termékkép forrás URL-t adja vissza, ha a szükséges back-end változókat definiálja a sablon elején.

A kis méretű alternatív kép maximális szélességét a alt_img_thumbnail_maxwidth, a maximális magasságát a alt_img_thumbnail_maxheight változónak adott értékkel lehet megadni.

{{ backvar(alt_img_thumbnail_maxheight,200) }} {{ backvar(alt_img_thumbnail_maxwidth,200) }} .....

{{ alt_img.thumbnail_url }} alt_img.thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az adott alternatív kis méretű termékképhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if alt_img.thumbnail_retina_exists %} .....

{% endif %} alt_img.thumbnail_retina_url Az adott alternatív kis méretű termékképhez tartozó retina kép forrás URL-t adja vissza.

{{ alt_img.thumbnail_retina_url }} alt_img.thumbnail_retina_size Az adott alternatív kis méretű termékképhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ alt_img.thumbnail_retina_size }} alt_img.alt Az adott alternatív termékkép alt attribútumának az értékét adja vissza.

{{ alt_img.alt }} product.alt_img_[X]_disp Csak akkor igaz a feltétel, ha az adott termékhez van feltöltve [X].

számú alternatív termékkép.

{% if product.alt_img_[X]_disp %} .....

{% endif %} product.alt_img_[X]_url Az adott termék [X].

sorszámú alternatív termékkép forrás URL-ét adja vissza.

Hasonlóan a tömbként visszakapott kép URL-nél, itt is a back-end változó hatással van a visszakapott kép méretére.

{{ product.alt_img_[X]_url }} product.alt_img_[X]_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termék [X].

sorszámú alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.alt_img_[X]_retina_exists %} .....

{% endif %} product.alt_img_[X]_retina_url Az adott termék [X].

sorszámú alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ product.alt_img_[X]_retina_url }} product.alt_img_[X]_retina_size Az adott termék [X].

sorszámú alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.alt_img_[X]_retina_size }} product.alt_img_[X]_thumbnail_url Az adott termék [X].

sorszámú kis méretű alternatív termékkép forrás URL-ét adja vissza.

Hasonlóan a tömbként visszakapott kép URL-nél, itt is a back-end változó hatással van a visszakapott kép méretére.

{{ product.alt_img_[X]_thumbnail_url }} product.alt_img_[X]_thumbnail_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a termék [X].

sorszámú kis méretű alternatív termékképéhez retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if product.alt_img_[X]_thumbnail_retina_exists %} .....

{% endif %} product.alt_img_[X]_thumbnail_retina_url Az adott termék [X].

sorszámú kis méretű alternatív termékképéhez tartozó retina kép forrás URL-t adja vissza.

{{ product.alt_img_[X]_thumbnail_retina_url }} product.alt_img_[X]_thumbnail_retina_size Az adott termék [X].

sorszámú kis méretű alternatív termékképéhez tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ product.alt_img_[X]_thumbnail_retina_size }} product.alt_img_[X]_alt Az adott termék [X].

sorszámú alternatív termékkép alt attribútum értékét adja vissza.

{{ product.alt_img_[X]_alt }} product.sku_id Az adott termék cikkszámából generált azonosítót adja vissza.

{{ product.sku_id }} product.max_qty_disp Csak akkor igaz a feltétel, ha van definiálva maximum vásárolható mennyiség az adott terméknél.

{% if product.max_qty_disp %} .....

{% endif %} product.max_qty Az adott termék maximálisan vásárolható mennyiségét adja vissza.

{{ product.max_qty }} product.short_desc_disp Csak akkor igaz a feltétel, ha az adott terméknél van megadva rövid leírás.

{% if product.short_desc_disp %} .....

{% endif %} product.short_desc Az adott termék rövid leírását adja vissza.

{{ product.short_desc }} product.long_desc_disp Csak akkor igaz a feltétel, ha az adott terméknél ki van töltve a részletes tulajdonságok szekció.

{% if product.long_desc_disp %} .....

{% endif %} product.long_desc Az adott termékhez tartozó részletes tulajdonságok szekció tartalmát adja vissza.

{{ product.long_desc }} product.stock_disp Csak akkor igaz a feltétel, ha be van kapcsolva a raktárkezelés kijelzése és megjelenhet a raktárkészlettel kapcsolatos információ.

A raktárkijelzést a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Raktárkészlet kijelzése beállítással lehet módosítani.

{% if product.stock_disp %} .....

{% endif %} product.stock_interval_text_exists Csak akkor igaz a feltétel, ha az adott termék raktárkészleten lévő mennyisége beleesik egy definiált intervallumba.

Ilyen intervallumokat a Termékek / Raktárkezelés / Raktárkészlet intervallumok menüpont alatt lehet definiálni.

{% if product.stock_interval_text_exists %} .....

{% endif %} Fontos! A raktárkészlet intervallumok funkció csak VIP csomagban érhető el! product.stock_qty Az adott termékhez tartozó raktáron lévő mennyiséget adja vissza.

{{ product.stock_qty }} product.unit Az adott termék mennyiségi egységét adja vissza.

{{ product.unit }} product.sale_disp Csak akkor igaz a feltétel, ha az adott terméknél van megadva akciós ár és van tényleges megtakarítás az eredeti árhoz képest.

{% if product.sale_disp %} .....

{% endif %} product.sale_percent Az adott termék akciója általi kedvezmény mértékét adja vissza százalék értékben.

{{ product.sale_percent }} product.sale_amount Az adott termék akciója általi kedvezmény összegét adja vissza.

{{ product.sale_amount }} product.new_disp Csak akkor igaz a feltétel, ha az adott termék új státuszú.

{% if product.new_disp %} .....

{% endif %} product.stock_available Csak akkor igaz a feltétel, ha az adott termékből van raktáron.

{% if product.stock_available %} .....

{% endif %} product.status_[1|2|3]_disp Csak akkor igaz a feltétel, ha az adott terméknél be van állítva az [1|2|3].

termék státusz.

{% if product.status_1_disp %} .....

{% endif %} product.status_[1|2|3]_link_disp Csak akkor igaz a feltétel, ha az adott terméknél be van állítva az [1|2|3].

termék státusz és be van kapcsolva a státuszhoz tartozó speciális kategória.

Ezt úgy kapcsolhatja be, ha a Termékek / Speciális kategóriák kezelése menüpont alatt az adott speciális kategóriát kiválasztva a legördülő menüben a Kategória megjelenés beállításnál a URL-en elérhető opciót bejelölöd.

{% if product.status_1_link_disp %} .....

{% endif %} product.status_[1|2|3] Az [1|2|3].

termék státusz nevét adja vissza.

{{ product.status_1 }} product.variants_disp Csak akkor igaz a feltétel, ha az adott terméknél van legalább egy változat definiálva és nincs letiltva a változatkezelés a termék lista oldalon.

{% if product.variants_disp %} .....

{% endif %} product.variant_[1|2|3]_disp Csak akkor igaz a feltétel, ha [legalább egy|legalább 2|mind a három] változat definiált az adott terméknél.

{% if product.variant_1_disp %} .....

{% endif %} product.variant_[1|2|3]_title Az adott termék az [1.|2.|3.] változatának nevét adja vissza.

{{ product.variant_1_title }} product.variant_[1|2|3]_hidden Az adott termék [1.|2.|3.] változatához tartozó hidden elemet adja vissza.

{{ product.variant_1_hidden }} product.variant_[1|2|3]_options Az adott termék [1|2|3].

változatához tartozó opciók tömbjét adja vissza.

{% for option in product.variant_1_options %} .....

{% endfor %} option.disabled Csak akkor igaz a feltétel, ha az adott opció le van tiltva.

Ez abban az esetben fordul elő, ha nincs raktáron az adott változat.

{% if option.disabled %} .....

{% endif %} option.value Az adott opció value attribútum értékét adja vissza.

{{ option.value }} option.selected Csak akkor igaz a feltétel, ha az adott opció van kiválasztva.

{% if option.selected %} .....

{% endif %} option.name Az adott opció nevét adja vissza.

{{ option.name }} product.variants_hidden Az adott termék változatkezeléséhez szükséges hidden elemeket adja vissza.

{{ product.variants_hidden }} product.price_disp Csak akkor igaz a feltétel, ha az adott terméknél megjelenik a normál ár.

A feltétel Érdeklődjön státusz esetén nem igaz.

{% if product.price_disp %} .....

{% endif %} product.price_line_through Csak akkor igaz a feltétel, ha akciós ár mellett a normál ár áthúzásra kerül.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Akció esetén normál ár megjelenítése beállítás segítségével lehet állítani.

{% if product.price_line_through %} .....

{% endif %} product.price Az adott termék normál árát adja vissza.

{{ product.price }} product.price_sale_disp Csak akkor igaz a feltétel, ha az adott termék akciós.

{% if product.price_sale_disp %} .....

{% endif %} product.price_sale Az adott termék akciós árát adja vissza.

{{ product.price_sale }} product.sale_text_disp Csak akkor igaz a feltétel, ha az adott termék akciós és be van kapcsolva az akció kezdete és vége megjelenítés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül Akció szekciójában lévő Akció esetén jelenjen meg az akció kezdete és vége beállítással van lehetőség ki- és bekapcsolni.

{% if product.sale_text_disp %} .....

{% endif %} product.sale_start Az adott termék akciójának kezdetéhez tartozó dátumot adja vissza.

Ez lehet beállított dátum vagy az utolsó módosítás dátuma.

{{ product.sale_start }} product.sale_have_end Csak akkor igaz a feltétel, ha az adott terméknél az akcióhoz van megadott lejárati dátum.

{% if product.sale_have_end %} .....

{% endif %} product.sale_end Az adott termék akciójának végéhez tartozó dátumot adja vissza.

{{ product.sale_end }} product.price_unit_disp Csak akkor igaz a feltétel, ha van másodlagos egységár beállítva az adott termékhez és be van kapcsolva a másodlagos egységár kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Termék egységár megjelenítése másodlagos egység alapján beállítással van lehetőség ki- és bekapcsolni.

{% if product.price_unit_disp %} .....

{% endif %} product.price_unit Az adott termékhez tartozó másodlagos egységárat adja vissza.

{{ product.price_unit }} product.qty_discount_disp Csak akkor igaz a feltétel, ha az adott termékhez van beállítva mennyiségi kedvezmény.

{% if product.qty_discount_disp %} .....

{% endif %} product.qty_discount_title Az adott termékhez tartozó mennyiségi kedvezmény feliratát adja vissza.

{{ product.qty_discount_title }} product.qty_discount_type Az adott termékhez tartozó mennyiségi kedvezmény típusát adja vissza.

{{ product.qty_discount_type }} amount_fix | amount_discount | percent product.qty_discount_amount Az adott termékhez tartozó mennyiség kedvezmény mértékét adja vissza típustól függően.

{{ product.qty_discount_amount }} product.weight_disp Csak akkor igaz a feltétel, ha az adott terméknél van megadott tömeg, az áruházban be van kapcsolva a tömeg kijelzés és a termék lista oldalon be van kapcsolva a tömeg kijelzés.

Globálisan a tömeg kijelzést a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék tömegének megjelenítése kapcsolóval lehet beállítani.

A lista oldalon való megjelenést a enable_weight back-end változó segítségével lehet bekapcsolni.

{{ backvar(enable_weight,1) }} .....

{% if product.weight_disp %} .....

{% endif %} product.weight_amount Az adott termék tömegét adja vissza.

{{ product.weight_amount }} product.weight_unit Az adott termék tömegének mértékegységét adja vissza.

{{ product.weight_unit }} product.point_disp Csak akkor igaz a feltétel, ha az adott terméknél meg van adva, hogy vásárlás után járjon érte pont, illetve az áruházban be van kapcsolva a pontgyűjtés funkció.

Ezt a Marketing / Pontgyűjtés menüpont alatt lehet bekapcsolni a Pontgyűjtés használata beállításhoz tartozó kapcsolóval.

{% if product.point_disp %} .....

{% endif %} product.point_amount Az adott termék vásárlása után járó pontokat adja vissza.

{{ product.point_amount }} product.point_amount_raw Az adott termék vásárlása után járó pontokat adja vissza mértékegység nélkül.

{{ product.point_amount_raw }} product.params_disp Csak akkor igaz a feltétel, ha az adott terméknek van legalább egy paramétere, ami megjelenhet lista oldalon és a lista oldali paraméter megjelenítés be van kapcsolva.

A funkció bekapcsolásához a param_max_count back-end változó vagy a product_list_param_max_count design config szükséges, valamint az adott paraméternél be kell állítani a Termék lista oldalon megjelenhetopciót is.

{{ backvar(param_max_count,3) }} ...

{% if product.params_disp %} .....

{% endif %} product.params Az adott termék lista oldalon megjelenő paraméterek tömbjét adja vissza.

{% for param in product.params %} .....

{% endfor %} param.title Az adott paraméter nevét adja vissza.

{{ param.title }} param.value Az adott paraméter értékét adja vissza.

{{ param.value }} param.type Az adott paraméter típusát adja vissza.

{{ param.type }} product.params_displayed_count Az adott terméknél visszaadja, hogy hány darab paramétere van, ami megjelenhet lista oldalon a maximális mennyiségig bezáróan.

{{ product.params_displayed_count }} product.login_needed Csak akkor igaz a feltétel, ha bejelentkezéshez kötött az árak megjelenítése és nincs belépett vásárló valamint az adott termék nem Érdeklődjön státuszú.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Marketing lapfül További beállítások szekciójában lévő Csak belépés után láthatók az árak beállítással lehet módosítani.

{% if product.login_needed %} .....

{% endif %} no_stock_but_buyable_disp Csak akkor igaz a feltétel, ha a termék használ raktárkezelést, nincs minimálisan rendelhető mennyiség raktáron, de rendelhető abban az esetben is, ha nincs raktáron elegendő termék.

{% if no_stock_but_buyable_disp %} .....

{% endif %} product.inquire_disp Csak akkor igaz a feltétel, ha az adott termék érdeklődjön státuszú.

{% if product.inquire_disp %} .....

{% endif %} product.inquire_onclick Az adott termékhez tartozó érdeklődjön gomb onclick attribútum értékét adja vissza.

{{ product.inquire_onclick }} product.cart_disp Csak akkor igaz a feltétel, ha az adott terméknél megjelenik a kosár szekció.

Ez beállításoktól függően tényleges kosár gombot vagy a termék részletek oldalra mutató részletek gombot jelent.

{% if product.cart_disp %} .....

{% endif %} product.no_stock_disp Csak akkor igaz a feltétel, ha az adott termékből nincs a minimálisan vásárolható mennyiség raktáron és nem vásárolható, ha nincs raktáron.

{% if product.no_stock_disp %} .....

{% endif %} product.cart_input_name Az adott termékhez tartozó darabszám input elem name attribútum értékét adja vissza.

{{ product.cart_input_name }} product.cart_input_id Az adott termékhez tartozó darabszám input elem id attribútum értékét adja vissza.

{{ product.cart_input_id }} product.cart_input_value_number Az adott termékhez tartozó darabszám input elem value attribútum értékét adja vissza.

{{ product.cart_input_value_number }} product.cart_input_data_min Az adott termékhez tartozó darabszám input elem data-min attribútum értékét adja vissza.

{{ product.cart_input_data_min }} product.cart_input_data_max Az adott termékhez tartozó darabszám input elem data-max attribútum értékét adja vissza.

{{ product.cart_input_data_max }} product.cart_input_data_step Az adott termékhez tartozó darabszám input elem data-step attribútum értékét adja vissza.

{{ product.cart_input_data_step }} cart_unit_disp Csak akkor igaz a feltétel, ha be van kapcsolva a mennyiségi egység kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Mennyiség egység megjelenítése kapcsolóval lehet ki- és bekapcsolni.

{% if cart_unit_disp %} .....

{% endif %} product.favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if product.favourites_disp %} .....

{% endif %} product.favourite_text Az adott terméknél a kedvencekhez adás vagy törlés a kedvencek közül szöveget adja vissza annak megfelelően, hogy az adott termék már szerepel e a kedvencek között és hogy normál lista oldalon vagy a profilban lévő kedvencek szekciónál áll.

{{ product.favourite_text }} product.favourite_onclick Az adott termék kedvencek adáshoz és törléshez gomb onclick attribútum értékét adja vissza.

{{ product.favourite_onclick }} product.favourite_del_onclick Az adott termék kedvencek közül való törléséhez szükséges gomb onclick attribútum értékét adja vissza.

Ez a mező csak a profil oldalon szereplő kedvencek listájában van értelmezve.

{{ product.favourite_del_onclick }} product.favourites_checked Csak akkor igaz a feltétel, ha az adott termék már szerepel a kedvencek listájában.

{% if product.favourites_checked %} .....

{% endif %} product.compare_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban az összehasonlítás funkció.

Ezt a funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lehet bekapcsolni a Termék funkciók használata beállítás Összehasonlítom jelölőnégyzetével.

{% if product.compare_disp %} .....

{% endif %} product.compare_checked Csak akkor igaz a feltétel, ha az adott termék már hozzá lett adva az összehasonlításhoz.

{% if product.compare_checked %} .....

{% endif %} product.compare_onclick Az adott termékhez tartozó összehasonlítás gomb onclick attribútum értékét adja vissza.

{{ product.compare_onclick }} storage_url Az áruház tárhelyéhez tartozó gyökér URL-t adja vissza.

{{ storage_url }} product.stickers Az adott termékhez tartozó matricák tömbjén megy végig pozíció szerint.

A központi kinézet esetében eleve már átadott pozíció lista alapján kerülnek megjelenítésre a matricák.

{% for sticker in product.stickers[position] %} .....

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

{{ sticker.config.preset_image }} layout_config_containers A sablonszerkesztőhöz tartozó objektumot adja vissza, amely a konténereket tartalmazza és azokon belül az összes szükséges adatot a tartalom felépítéséhez.

Ezen tudunk végigiterálni, hogy dinamikusan felépítsük a tartalmat.

{{ layout_config_containers }} layout_config_containers[x] Az adott sorszámú (1-n) konténer adatait adja vissza.

{{ layout_config_containers[x] }} layout_config_containers[x].blocks Az adott sorszámú (1-n) konténer blokkjainak a tömbjét adja vissza.

{{ layout_config_containers[x].blocks }} layout_config_containers[x].breakpoints Az adott sorszámú (1-n) konténer töréspontjainak a tömbjét adja vissza.

{{ layout_config_containers[x].breakpoints }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default] Az adott sorszámú (1-n) konténer alapértelmezett törésponjának a tömbjét adja vissza.

{{ layout_config_containers[x].[default] }} layout_config_containers[x].breakpoints[default].size Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított méretét adja vissza.

{{ layout_config_containers[x].[default].size }} layout_config_containers[x].breakpoints[default].order Az adott sorszámú (1-n) konténer alapértelmezett töréspontra beállított sorrend értékét adja vissza.

{{ layout_config_containers[x].[default].order }} Fontos! A sablonszerkesztő csak VIP csomag-ban elérhető az admin felületen! layout_config_not_placed_blocks Az összes olyan blokkot tartalmazza, amely nincs elhelyezve a sablonszerkesztővel az oldalon.

{{ layout_config_not_placed_blocks }} layout_config_all_placed_blocks Az összes olyan blokkot tartalmazza, amely el van helyezve a sablonszerkesztővel az oldalon {{ layout_config_all_placed_blocks }} text.view A nézet címke feliratát adja vissza.

{{ text.view }} Nézet text.order_by A sorrend címke feliratát adja vissza.

{{ text.order_by }} Sorrend text.status_new Az új státusz feliratát adja vissza.

{{ text.status_new }} Új text.start Az akció kezdete felirat szövegét adja vissza.

{{ text.start }} Kezdete text.end Az akció vége szövegét adja vissza.

{{ text.end }} Vége text.while_stock_lasts A készlet erejéig szöveget adja vissza.

{{ text.while_stock_lasts }} A készlet erejéig! text.unit_price Az egységár címke feliratát adja vissza.

{{ text.unit_price }} Egységár text.need_login_to_prices A bejelentkezéshez kötött ármegjelenítés szövegét adja vissza.

{{ text.need_login_to_prices }} Az árak megtekintéséhez kérem lépjen be! text.status_not_buyable A nem vásárolható feliratot adja vissza.

{{ text.status_not_buyable }} Nem vásárolható! text.status_no_stock A nincs raktáron feliratot adja vissza.

{{ text.status_no_stock }} Nincs raktáron! text.button_to_cart A kosár gomb feliratát adja vissza.

{{ text.button_to_cart }} Kosárba text.button_details A részletek gomb feliratát adja vissza.

{{ text.button_details }} Részletek text.comparison Az összehasonlítás gomb feliratát adja vissza.

{{ text.comparison }} Összehasonlítás text.delete_from_compare A törlés az összehasonlításból gomb feliratát adja vissza.

{{ text.delete_from_compare }} Törlés összehasonlításból text.status_on_stock A raktáron státusz feliratát adja vissza.

{{ text.status_on_stock }} Raktáron text.status_orderable A rendelhető státusz feliratát vissza.

{{ text.status_orderable }} Rendelhető text.button_next A tovább gomb feliratát adja vissza.

{{ text.button_next }} Tovább text.button_inquire Az érdeklődjön gomb feliratát adja vissza.

{{ text.button_inquire }} Érdeklődjön text.preview A gyorsnézet gomb feliratát adja vissza.

{{ text.preview }} Gyorsnézet text.delete_from_favourites A törlés a kedvencek közül feliratot adja vissza.

{{ text.delete_from_favourites }} Törlés a kedvencek közül text.add_to_favourites A kedvencekhez feliratot adja vissza.

{{ text.add_to_favourites }} Kedvencekhez text.flip_card A kártya forgatása feliratot adja vissza.

{{ text.flip_card }} Kártya forgatása

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-termek-lista](https://unas.hu/tudastar/design/beagyazott-termek-lista)*
