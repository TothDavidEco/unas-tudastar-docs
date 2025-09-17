# Kategória oldaltartalom

> **Source:** https://unas.hu/tudastar/design/kategoria-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:48.380Z

---

Kategória oldaltartalom A kategória oldal sablonja abban az esetben jelenik meg, ha egy belső kategória oldalon állsz.

Ha már egy végkategória oldal jelenik meg, akkor a Termék lista oldal és a Speciális termék lista oldal sablonja van használatban.

A sablonhoz tartozó fájl: content_cat_1.html custom_content_top_disp Csak akkor igaz a feltétel, ha az adott kategória feletti szerkeszthető tartalom nem üres.

Ezt a Termékek / Kategóriák kezelése menüpont alatt az adott kategória szerkesztésénél a Kategória/Termék lista feletti tartalom szekcióban tudod szerkeszteni.

{% if custom_content_top_disp %} .....

{% endif %} custom_content_top Az adott kategória feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_top }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha az adott kategória alatti szerkeszthető tartalom nem üres.

Ezt a Termékek / Kategóriák kezelése menüpont alatt az adott kategória szerkesztésénél a Kategória/Termék lista alatti tartalom szekcióban tudod szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom Az adott kategória alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} shopname_title Az áruház lehet webáruház vagy bemutatóterem, így az adott típusnak megfelelő szöveget adja vissza.

{{ shopname_title }} Fontos! A címke szűrő funkció csak VIP csomagban érhető el! tags_disp Csak akkor igaz a feltétel, ha az adott oldalon lévő kategóriák valamelyikéhez van hozzárendelve címke, ami alapján a címke szűrő tud működni.

{% if tags_disp %} .....

{% endif %} tags Az adott kategóriában lévő címkék tömbjét adja vissza.

Itt az oldalon szereplő felsorolt kategóriák címkéinek összességére kell gondolni.

{% for tag in tags %} .....

{% endfor %} tag.id Az adott címke azonosítóját adja vissza.

{{ tag.id }} tag.name Az adott címke nevét adja vissza.

{{ tag.name }} tag_include_type Az adott címke szűrő típusát adja vissza.

Ezt a címke szűrőt behívó sablonban kell megadni a TWIG változóban.

{{ tag_include_type }} product_count_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kategória oldalon a termék darabszámok kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if product_count_disp %} .....

{% endif %} product_count Az összes aktív termék darabszámát adja vissza.

{{ product_count }} cat_main_id Az aktuális kategória főkategóriájának (első szintű kategóriájának) az azonosítóját adja vissza.

{{ cat_main_id }} cat_main_name Az aktuális kategória főkategóriájának (első szintű kategóriájának) a nevét adja vissza.

{{ cat_main_name }} cat_spec_disp Csak akkor igaz a feltétel, ha legalább egy speciális kategória van az áruházban, amelynél be van állítva, hogy megjelenjen a kategória oldalon.

Ezt az Termékek / Speciális kategóriák kezelése menüpont alatt a Speciális kategória legördülő menüben az adott speciális kategóriát kiválasztva a Kategória megjelenés beállítás Kategória oldalon opciójával tudod állítani.

{% if cat_spec_disp %} .....

{% endif %} cat_spec_list Az aktuális kategória alatti speciális kategóriák tömbjét adja vissza.

Ez csak a Főkategória oldalon van értelmezve.

{% for cat_spec in cat_spec_list %} .....

{% endfor %} cat_spec.url Az adott speciális kategória link URL-t adja vissza.

{{ cat_spec.url }} cat_spec.id Az adott speciális kategória azonosítóját adja vissza.

{{ cat_spec.id }} cat_spec.name Az adott speciális kategória nevét adja vissza.

{{ cat_spec.name }} cat_spec.img_exists Csak akkor igaz a feltétel, ha az adott speciális kategóriához van feltöltve kép.

{% if cat_spec.img_exists %} .....

{% endif %} cat_spec.img_url Az adott speciális kategória képhez tartozó forrás URL-t adja vissza.

Alapértelmezetten a képet eredeti méretével adja vissza, de ez felüldefiniálható.

A legenerált kép maximális szélességét a cat_img_maxwidth, a maximális magasságát a cat_img_maxheight back-end változónak adott értékkel lehet szabályozni.

A kategória képre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a cat_img_resize_ratio back-end változóval.

Ez felülírja a globális design beállítást.

{{ backvar(cat_img_maxwidth,200) }} {{ backvar(cat_img_maxheight,200) }} {{ backvar(cat_img_resize_ratio,1) }} ...

{{ cat_spec.img_url }} cat_spec.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a speciális kategóriához retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if cat_spec.img_retina_exists %} .....

{% endif %} cat_spec.img_retina_url Az adott speciális kategóriához tartozó retina kép forrás URL-t adja vissza.

{{ cat_spec.img_retina_url }} cat_spec.img_retina_size Az adott speciális kategóriához tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ cat_spec.img_retina_size }} cat_spec.product_count_disp Csak akkor igaz a feltétel, ha be van állítva, hogy megjelenjen a kategória oldalon a kategóriában szereplő termékek darabszáma.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if cat_spec.product_count_disp %} .....

{% endif %} cat_spec.product_count Az adott speciális kategóriában szereplő termékek darabszámát adja vissza.

{{ cat_spec.product_count }} cats_disp Csak akkor igaz a feltétel, ha van legalább egy normál kategória az áruházban és az meg is jelenhet a kategória oldalon.

Ezt a Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon a Kategória megjelenés beállítás Kategória oldalon opciójával lehet kategóriánként állítani.

{% if cats_disp %} .....

{% endif %} cats_list Az aktuális kategória alatti normál kategóriák tömbjét adja vissza.

{% for cat in cats_list %} .....

{% endfor %} cat.tag_list_disp Csak akkor igaz a feltétel, ha az adott kategóriához van megadva legalább egy címke.

{% if cat.tag_list_disp %} .....

{% endif %} cat.tag_list Az adott kategóriához megadott címke szűréséhez szükséges class-t adja vissza.

{{ cat.tag_list }} cat.img_exists Csak akkor igaz a feltétel, ha az adott kategóriához van feltöltve kép.

{% if cat.img_exists %} .....

{% endif %} cat.img_url Az adott kategória kép forrás URL-t adja vissza.

Alapértelmezetten a képet eredeti méretével adja vissza, de ez felüldefiniálható.

A legenerált kép maximális szélességét a cat_img_maxwidth, a maximális magasságát a cat_img_maxheight back-end változónak adott értékkel lehet szabályozni.

A kategória képre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a cat_img_resize_ratio back-end változóval.

Ez felülírja a globális design beállítást.

{{ backvar(cat_img_maxwidth,200) }} {{ backvar(cat_img_maxheight,200) }} {{ backvar(cat_img_resize_ratio,1) }} ...

{{ cat.img_url }} cat.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van a kategóriához retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if cat.img_retina_exists %} .....

{% endif %} cat.img_retina_url Az adott kategóriához tartozó retina kép forrás URL-t adja vissza.

{{ cat.img_retina_url }} cat.img_retina_size Az adott kategóriához tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ cat.img_retina_size }} cat.url Az adott kategória oldalára mutató link URL-t adja vissza.

{{ cat.url }} cat.name Az adott kategória nevét adja vissza.

{{ cat.name }} cat.alt_url_exists Csak akkor igaz a feltétel, ha az adott kategóriának van beállított alternatív URL-e és be van jelölve, hogy ezt az URL-t új lapon nyissa meg kattintáskor.

Ezt az Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon az Alternatív URL mezőt a kívánt URL-lel kitöltve lehet beállítani.

{% if cat.alt_url_exists %} .....

{% endif %} cat.target_blank Csak akkor igaz a feltétel, ha az adott kategóriának van beállítva alternatív URL-e és be van jelölve, hogy ezt az URL-t új lapon nyissa meg kattintáskor.

Ezt a Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon az Alternatív URL mezőt kitöltve az Új lapon nyíljon meg a link? jelölőnégyzetet bekapcsolva lehet beállítani.

{% if cat.target_blank %} .....

{% endif %} cat.product_count_disp Csak akkor igaz a feltétel, ha be van állítva, hogy megjelenjen a kategória oldalon a kategóriában szereplő termékek darabszáma.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if cat.product_count_disp %} .....

{% endif %} cat.product_count Az adott kategóriában szereplő termékek darabszámát adja vissza.

{{ cat.product_count }} cat.product_new_count_disp Csak akkor igaz a feltétel, ha be van állítva, hogy megjelenjen a kategória oldalon a kategóriában szereplő termékek darabszáma és van új termék a kategóriában.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if cat.product_new_count_disp %} .....

{% endif %} cat.product_new_count Az adott kategóriában szereplő új termékek darabszámát adja vissza.

{{ cat.product_new_count }} cat.cat_sub_disp Csak akkor igaz a feltétel, ha az adott kategóriának van legalább egy olyan alkategóriája, aminél be van állítva, hogy megjelenjen a kategória oldalon.

Ezt a Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon a Kategória megjelenés beállítás Kategória oldalon opciójával lehet kategóriánként állítani.

Emellett az alkategóriákat a disable_cat_sub backend változóval le lehet tiltani.

{{ backvar(disable_cat_sub,1) }} {% if cat.cat_sub_disp %} .....

{% endif %} cat.custom_content_top_disp Csak akkor igaz a feltétel, ha az adott kategória feletti szerkeszthető tartalom nem üres.

Ezt a Termékek / Kategóriák kezelése menüpont alatt az adott kategória szerkesztésénél a Kategória/Termék lista feletti tartalom szekcióban lehet szerkeszteni.

{% if cat.custom_content_top_disp %} .....

{% endif %} cat.custom_content_top Az adott kategória feletti szerkeszthető tartalmat adja vissza.

{{ cat.custom_content_top }} cat.cat_sub_list Az adott kategória alkategóriáinak a tömbjét adja vissza.

Ez alapértelmezetten visszaadja az adott kategória összes alkategóriáját, de meg lehet adni a cat_sub_limit back-end változóba, hogy maximum hány darabot adjon vissza.

{{ backvar(cat_sub_limit,8) }} ...

{% for cat_sub in cat.cat_sub_list %} .....

{% endfor %} cat.cat_sub_limit_exceeded Csak akkor igaz a feltétel, ha az adott kategóriának több alkategóriája van, mint amit a cat_sub_limit változóban meghatározott.

{% if cat.cat_sub_limit_exceeded %} .....

{% endif %} cat_sub.img_exists Csak akkor igaz a feltétel, ha az adott alkategóriához van feltöltve kép.

{% if cat_sub.img_exists %} .....

{% endif %} cat_sub.img_url Az adott alkategória kép forrás URL-t adja vissza.

Alapértelmezetten a képet eredeti méretével adja vissza, de ez felüldefiniálható.

A legenerált kép maximális szélességét a cat_sub_img_maxwidth, a maximális magasságát a cat_sub_img_maxheight back-end változónak adott értékkel lehet szabályozni.

Az alkategória képre vonatkozóan megadható, hogy négyzetesre kiegészítse vagy sem a cat_sub_img_resize_ratio back-end változóval.

Ez felülírja a globális design beállítást.

{{ backvar(cat_sub_img_maxwidth,200) }} {{ backvar(cat_sub_img_maxheight,200) }} {{ backvar(cat_sub_img_resize_ratio,1) }} ...

{{ cat_sub.img_url }} cat_sub.img_retina_exists Csak akkor igaz a feltétel, ha be van állítva a retina képarányhoz minimum és maximum érték a shop_config.img_retina_min és shop_config.img_retina_max design beállítások segítségével és a beállításokban megadott értékeknek megfelelően lehetőség van az alkategóriához retina kép legenerálására.

Ilyen esetben az alapértelmezett vagy a sablonban definiált képméret biztosítja az alapját a generált retina kép méretének.

{% if cat_sub.img_retina_exists %} .....

{% endif %} cat_sub.img_retina_url Az adott alkategóriához tartozó retina kép forrás URL-t adja vissza.

{{ cat_sub.img_retina_url }} cat_sub.img_retina_size Az adott alkategóriához tartozó retina kép méretének arányát adja vissza az alap képhez viszonyítva.

{{ cat_sub.img_retina_size }} cat_sub.url Az adott alkategória oldalára mutató link URL-t adja vissza.

{{ cat_sub.url }} cat_sub.name Az adott alkategória nevét adja vissza.

{{ cat_sub.name }} cat_sub.alt_url_exists Csak akkor igaz a feltétel, ha a az adott alkategóriának van beállítva alternatív URL-e és be van jelölve, hogy ezt az URL-t új lapon nyissa meg kattintáskor.

Ezt a Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon az Alternatív URL mezőt a kívánt URL-lel kitöltve lehet beállítani.

{% if cat_sub.alt_url_exists %} .....

{% endif %} cat_sub.target_blank Csak akkor igaz a feltétel, ha a az adott alkategóriának van beállítva alternatív URL-e és be van jelölve, hogy ezt az URL-t új lapon nyissa meg kattintáskor.

Ezt a Termékek / Termékek kezelése menüpont alatt az adott kategóriánál a Módosít gombra kattintva a megjelenő adatlapon az Alternatív URL mezőt kitöltve az Új lapon nyíljon meg a link? jelölőnégyzetet bekapcsolva lehet beállítani.

{% if cat_sub.target_blank %} .....

{% endif %} cat_sub.product_count_disp Csak akkor igaz a feltétel, ha be van állítva, hogy megjelenjen a kategória oldalon a kategóriában szereplő termékek darabszáma.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if cat_sub.product_count_disp %} .....

{% endif %} cat_sub.product_count Az adott alkategóriában szereplő termékek darabszámát adja vissza.

{{ cat_sub.product_count }} cat_sub.product_new_count_disp Csak akkor igaz a feltétel, ha be van állítva, hogy megjelenjen a kategória oldalon a kategóriában szereplő termékek darabszáma és van új termék a kategóriában.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön a Kategória oldalon a termék darabszám megjelenítése kapcsolóval lehet beállítani.

{% if cat_sub.product_new_count_disp %} .....

{% endif %} cat_subat.product_new_count Az adott alkategóriában szereplő új termékek darabszámát adja vissza.

{{ cat_sub.product_new_count }} retargeting_div_category_disp Csak akkor igaz a feltétel, ha a Retargeting külső marketing rendszer be van kapcsolva az áruházban és a beállításainál a Válassza ki mely oldalakat szeretné egyedivé tenni résznél a Kategória oldal be van jelölve.

A funkciót a Marketing / Külső marketing rendszerek menüpont alatt a Retargeting opciónál megjelenő Hozzáad gombra kattintva a működéséhez szükséges adatokat megadva kezelheted.

{% if retargeting_div_category_disp %} .....

{% endif %} retargeting_div_category A Retargeting működéséhez szükséges div tag-et adja vissza.

{{ retargeting_div_category }} product_list_disp Csak akkor igaz a feltétel, ha be van kapcsolva a kategória alatti terméklista funkciója és nem a fő kategória vagy végkategória oldalon állsz.

Ezt a beállítást a Beállítások / Alapbeállítások menüpont alatt a Kategória lapfülön az A kategória lista alatt termék lista megjelenítése az alkategóriákban szereplő termékekkel kapcsolóval lehet módosítani.

{% if product_list_disp %} .....

{% endif %} product_list_script A terméklista betöltéséhez és működéséhez szükséges szkriptet adja vissza.

{{ product_list_script }} product_list Az aktuális kategóriában szereplő termékeket adja vissza, ha az üres, akkor az alkategóriákban szereplő termékeket.

A lista a Beágyazott elemek > Termék lista sablont használja.

{{ product_list }} text.pcs A darabszám szövegét adja vissza.

{{ text.pcs }} db text.product A termék címke szövegét adja vissza.

{{ text.product }} termék text.status_new Az új státusz szövegét adja vissza.

{{ text.status_new }} Új text.button_next Az tovább gomb feliratát adja vissza.

{{ text.button_next }} Tovább text.delete_filter A szűrés törlése gomb feliratát adja vissza.

{{ text.delete_filter }} Szűrés törlése

---

*Original source: [https://unas.hu/tudastar/design/kategoria-oldaltartalom](https://unas.hu/tudastar/design/kategoria-oldaltartalom)*
