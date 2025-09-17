# Csomagpont módosítása oldaltartalom

> **Source:** https://unas.hu/tudastar/design/csomagpont-modositasa-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:29.860Z

---

Csomagpont módosítása oldaltartalom Ezen az oldalon tudja a vásárló az adott szállítási módhoz tartozó csomagpontot kiválasztani vagy módosítani.

A sablonhoz tartozó fájl: content_saved_delivery_point_details_1.html tabs_disp Csak akkor igaz a feltétel, ha regisztrált vásárlóról van szó és be vagyunk lépve a profilunkba.

{% if tabs_disp %} .....

{% endif %} tab_orders_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_orders_disp %} .....

{% endif %} tab_modify_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_modify_disp %} .....

{% endif %} tab_discount_disp Csak akkor igaz a feltétel, ha a belépett vásárlónak valamilyen kedvezménye van.

Ezeket a Marketing / Kedvezmények / Végösszeg kedvezmény illetve a Marketing / Pontgyűjtés menüpontok alatt van lehetőséged beállítani és megadni.

{% if tab_discount_disp %} .....

{% endif %} tab_favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if tab_favourites_disp %} .....

{% endif %} tab_saved_filters_disp Csak akkor igaz a feltétel, ha be van kapcsolva a menthető szűrés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciójában van lehetőséged módosítani az A vásárló elmentheti a szűrést beállítással.

{% if tab_saved_filters_disp %} .....

{% endif %} tab_customer_addresses_disp Csak akkor igaz a feltétel, ha a engedélyezve van, hogy a vásárló több címet is felvihessen a profiljában.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekció alatt lévő Több szállítási és számlázási cím kezelése beállítással van lehetőséged kapcsolni.

{% if tab_customer_addresses_disp %} .....

{% endif %} tab_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if tab_subscriptions_disp %} .....

{% endif %} tab_saved_delivery_points_disp Csak akkor igaz a feltétel, ha a csomagpontok tárolásához tartozó funkció aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában találod Választott csomagpont mentése visszatérő vásárláshoz néven.

{% if tab_saved_delivery_points_disp %} .....

{% endif %} tab_saved_delivery_points_url Az csomagpontokra mutató link URL-jét adja vissza.

{{ tab_saved_delivery_points_url }} tab_customer_addresses_url A címek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_customer_addresses_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} form_start A csomagpont hozzáadásához/módosításához szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} form_end A csomagpont hozzáadásához/módosításához szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} shipping_method_name A szállítási mód nevét adja vissza.

{{ shipping_method_name }} shipping_method_outer_id Az adott szállítási mód külső azonosítóját adja meg, ami a működéshez szükséges.

{{ shipping_method_outer_id }} delivery_point_script Az adott szállítási módhoz tartozó átvételi pont szkriptet adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ delivery_point_script }} delivery_point_map_disp Csak akkor igaz a feltétel, ha az adott szállítási módnál be van kapcsolva a térkép widget megjelenítése.

Ez csak olyan szállítási módoknál van értelmezve, ahol átvételi pont van meghatározva.

A funkciót a Beállítások / Fizetés, Szállítás, Logisztika / Szállítási módok menüpont alatt az adott átvételi pontokkal rendelkező szállítási mód szerkesztésénél a Térképes átvételi pont választási lehetőség kapcsolóval van lehetőséged ki- és bekapcsolni.

{% if delivery_point_map_disp %} .....

{% endif %} delivery_point_map_widget_onclick_value Az adott szállítási módhoz tartozó térkép widget onclick attribútum értékét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ delivery_point_map_widget_onclick_value }} delivery_point_type_multi Csak akkor igaz a feltétel, ha az adott szállítási módhoz több legördülő menü tartozik, amellyel ki lehet választani az országot, megyét, várost, stb.

Ez csak a szállítási módoknál van értelmezve.

{% if delivery_point_type_multi %} .....

{% endif %} delivery_point_select_[1|2|3|4|5]_disp Csak akkor igaz a feltétel, ha az adott szállítási módhoz tartozó [1.|2.|3.|4.|5.] szintű legördülő menüje látható.

Ez csak a szállítási módoknál van értelmezve.

{% if delivery_point_select_1_disp %} .....

{% endif %} delivery_point_select_[1|2|3|4|5] Az adott szállítási módhoz tartozó [1.|2.|3.|4.|5.] szintű legördülő menüjét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ delivery_point_select_1 }} delivery_options Az adott szállítási mód átvételi pontjainak a tömbjét adja vissza.

Ez csak az olyan szállítási módoknál van értelmezve, ahol egy szintű legördülő menüből lehet választani.

{% for option in delivery_options %} .....

{% endfor %} option.value Az adott átvételi pont értékét adja vissza.

{{ option.value }} option.selected Csak akkor igaz a feltétel, ha az adott átvételi pont van kiválasztva.

{% if option.selected %} .....

{% endif %} option.name Az adott átvételi pont nevét adja vissza.

{{ option.name }} delivery_point_single_onchange_value Az adott szállítási módhoz tartozó egy szintű legördülő menü onchange attribútumának értékét adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ delivery_point_single_onchange_value }} delivery_point_single_only_one_option Csak akkor igaz a feltétel, ha az adott szállítási módhoz csak egy átvételi pont tartozik, így a legördülőben csak ez az egy érték fog szerepelni.

{% if .delivery_point_single_only_one_option %} .....

{% endif %} delivery_point_info_disp Csak akkor igaz a feltétel, ha az adott szállítási mód átvételi pontjához tartozik információ.

Ez csak a szállítási módoknál van értelmezve.

{% if delivery_point_info_disp %} .....

{% endif %} delivery_point_info Az adott szállítási mód átvételi pontjához tartozó információt adja vissza.

Ez csak a szállítási módoknál van értelmezve.

{{ delivery_point_info }} saved_delivery_points_url A csomagpontok oldalára vezető link URL-jét adja vissza.

{{ saved_delivery_points_url }} text.select_on_map A térképes átvételi pontok kiválasztásának a feliratát adja vissza.

{{ text.select_on_map }} Válassza ki térképen text.please_select A legördülő menü alapértékét adja vissza.

{{ text.please_select }} Kérem válasszon! text.button_back A vissza gomb feliratát adja vissza.

{{ text.button_back }} Vissza text.save A mentés gomb feliratát adja vissza.

{{ text.save }} Mentés text.select_delivery_point Az átvételi pont kiválasztásának feliratát adja vissza.

{{ text.select_delivery_point }} Válassza ki a megfelelő átvételi pontot: text.orders A megrendelések menüponthoz tartozó szöveget adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények menüponthoz tartozó szöveget adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek menüponthoz tartozó szöveget adja vissza.

{{ text.favourites }} Kedvencek text.saved_filters A mentett szűrések menüponthoz tartozó szöveget adja vissza.

{{ text.saved_filters }} Mentett szűrések text.data_modify Az adatmódosítás menüponthoz tartozó szöveget adja vissza.

{{ text.data_modify }} Adatmódosítás text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/csomagpont-modositasa-oldaltartalom](https://unas.hu/tudastar/design/csomagpont-modositasa-oldaltartalom)*
