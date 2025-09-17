# Beágyazott részletes keresés űrlap

> **Source:** https://unas.hu/tudastar/design/beagyazott-reszletes-kereses-urlap  
> **Crawled:** 2025-09-17T08:14:38.893Z

---

Beágyazott részletes keresés űrlap A részletes keresés működéséhez szükséges űrlap sablonja.

Ez az oldal egy az egyben kerül bele a Részletes keresés oldal sablonjába.

A sablonhoz tartozó fájl: embed_search_advanced_form_1.html start_form A részletes kereső működéséhez szükséges form-ot adja vissza egyben, nyitó és lezáró tag-gel.

{{ start_form }} start_script A részletes kereső működéséhez szükséges szkriptet adja vissza.

{{ start_script }} main_form_start A részletes kereső fő formnyitó tag-et adja vissza.

{{ main_form_start }} main_form_end A részletes kereső fő formlezáró tag-et adja vissza.

{{ main_form_end }} search_word_value A már megadott keresési kifejezést adja vissza.

{{ search_word_value }} search_type_value A keresés típusának számát adja vissza.

Ez az érték VAGY típus esetén 1, ÉS típus esetén 2.

{{ search_type_value }} cat_sub_selected Csak akkor igaz a feltétel, ha a látogató már korábban választott valamilyen kategóriát, azaz már nem az összes kategóriában keres, hanem a kategóriák egy szűkített részhalmazában.

{% if cat_sub_selected %} .....

{% endif %} cat_sub_list Az alkategóriák tömbjét adja vissza, amelyeken keresztül a látogató eljuthat az aktuálisan kiválasztott kategóriáig (útvonal a kategóriafában).

{% for cat_sub in cat_sub_list %} .....

{% endfor %} cat_sub.selected Csak akkor igaz a feltétel, ha az adott alkategória az utolsó kiválasztott kategória.

{% if cat_sub.selected %} .....

{% endif %} cat_sub.name Az adott alkategória nevét adja vissza.

{{ cat_sub.name }} cat_sub.id Az adott alkategória azonosítóját adja vissza.

{{ cat_sub.id }} cat_sub_exists Csak akkor igaz a feltétel, ha van még alkategóriája az utoljára kiválasztott kategóriának.

{% if cat_sub_exists %} .....

{% endif %} cat_select_options Az adott kategória alkategóriáinak a tömbjét adja vissza, amelyekből a látogató választhat, hogy tovább szűkítse a keresést.

{% for option in cat_select_options %} .....

{% endfor %} option.value Az adott alkategória opciójához tartozó értéket adja vissza.

{{ option.value }} option.name Az adott alkategória nevét adja vissza.

{{ option.name }} search_min_price A már megadott minimális árat adja vissza.

{{ search_min_price }} search_max_price A már megadott maximális árat adja vissza.

{{ search_max_price }} money_type Az áruházban aktuálisan beállított pénzformátumot adja vissza.

{{ money_type }} search_in_plus_data Csak akkor igaz a feltétel, ha legalább egy termék plusz adat aktív az áruházban.

Ilyen plusz adatot a Beállítások / Termék beállítások / Termék plusz adatok menüpont alatt van lehetőséged létrehozni.

{% if search_in_plus_data %} .....

{% endif %} search_in_params Csak akkor igaz a feltétel, ha legalább egy paraméter van létrehozva az áruházban és legalább egy termékhez hozzá van adva, azaz szerepel az adatbázisban legalább egy paraméter érték.

Ilyen paramétert a Beállítások / Termék beállítások / Termék paraméterek menüpont alatt van lehetőséged létrehozni.

{% if search_in_params %} .....

{% endif %} search_in_sku Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a cikkszám megjelenítés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Cikkszám szekciójában a Cikkszámok elrejtése beállítással van lehetőség módosítani.

{% if search_in_sku %} .....

{% endif %} Fontos! Az alábbi feltételek egységesen a Miben keressen szekcióra vonatkoznak.

Ezt a beállítást a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Keresés szekciójában található Részletes kereső alap esetben miben keressen néven.

Az itt bejelölt opciók vannak hatással a hozzá tartozó mezőkre.

name_checked Csak akkor igaz a feltétel, ha a névben történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if name_checked %} .....

{% endif %} sku_checked Csak akkor igaz a feltétel, ha a cikkszámban történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if sku_checked %} .....

{% endif %} short_desc_checked Csak akkor igaz a feltétel, ha a rövid leírásban történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if short_desc_checked %} .....

{% endif %} long_desc_checked Csak akkor igaz a feltétel, ha a részletes leírásban történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if long_desc_checked %} .....

{% endif %} link_checked Csak akkor igaz a feltétel, ha a gyártó vagy termék honlap címében történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if link_checked %} .....

{% endif %} variants_checked Csak akkor igaz a feltétel, ha az egyéb választható tulajdonságokban történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if variants_checked %} .....

{% endif %} plus_data_checked Csak akkor igaz a feltétel, ha az egyéb termék adatokban történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if plus_data_checked %} .....

{% endif %} params_checked Csak akkor igaz a feltétel, ha a termék paraméterekben történő keresés be van állítva az alapbeállításoknál vagy már korábban a látogató megadta a form-on.

{% if params_checked %} .....

{% endif %} text.search_expression A keresendő kifejezéshez tartozó szöveget adja vissza.

{{ text.search_expression }} Keresendő kifejezés text.search_type A keresés típusához tartozó szöveget adja vissza.

{{ text.search_type }} Keresés típusa text.search_typeand Az ÉS típusú keresés címkéjét adja vissza.

{{ text.search_type_and }} ÉS (mindegyik szó szerepel) text.search_typeor Az VAGY típusú keresés címkéjét adja vissza.

{{ text.search_type_or }} VAGY (bármely szó szerepel) text.search_in_category A kategóriában történő szűkítés fejlécét adja vissza.

{{ text.search_in_category }} Keresés kategóriában text.search_all_categories Az összes kategória szövegét adja vissza.

{{ text.search_all_categories }} Összes kategória text.main_category A főkategória szövegét adja vissza.

{{ text.main_category }} Főkategória text.please_select A legördülő menüben szereplő alapértéket adja vissza.

{{ text.please_select }} Kérem válasszon! text.search_in_what A miben keressen szekció feliratát adja vissza.

{{ text.search_in_what }} Miben keressen text.search_in_name A névben való keresés címkéjének feliratát adja vissza.

{{ text.search_in_name }} Név text.search_in_sku A cikkszámban való keresés címkéjének feliratát adja vissza.

{{ text.search_in_sku }} Cikkszám text.search_in_short_description A rövid leírásban való keresés címkéjének feliratát adja vissza.

{{ text.search_in_short_description }} Rövid leírás a termékről text.search_product_details A részletes leírásban való keresés címkéjének feliratát adja vissza.

{{ text.search_product_details }} Termék részletes tulajdonságai text.search_in_link A gyártó honlapjában való keresés címkéjének feliratát adja vissza.

{{ text.search_in_link }} Gyártó vagy termék honlap címe text.search_in_variants A változatokban való keresés címkéjének feliratát adja vissza.

{{ text.search_in_variants }} Egyéb választható tulajdonságok text.search_in_other_product_data A plusz adatokban való keresés címkéjének feliratát adja vissza.

{{ text.search_in_other_product_data }} Egyéb termék adatok text.search_product_parameters A paraméterekben való keresés címkéjének feliratát adja vissza.

{{ text.search_product_parameters }} Termék paraméterek text.search_minimum_price A cikkszámban való keresés címkéjének feliratát adja vissza.

{{text.search_minimum_price }} Minimális ár text.search_maximum_price A cikkszámban való keresés cimkéjének feliratát adja vissza.

{{ text.search_maximum_price }} Maximális ár text.button_search A cikkszámban való keresés címkéjének feliratát adja vissza.

{{ text.button_search }} Keresés

---

*Original source: [https://unas.hu/tudastar/design/beagyazott-reszletes-kereses-urlap](https://unas.hu/tudastar/design/beagyazott-reszletes-kereses-urlap)*
