# Csomagpontok oldaltartalom

> **Source:** https://unas.hu/tudastar/design/csomagpontok-oldaltartalom  
> **Crawled:** 2025-09-17T08:12:32.183Z

---

Csomagpontok oldaltartalom A látogató a profiljában tudja megtekinteni a felhasználójához beállított csomagpontokat.

A lapfül és menüpont csak akkor aktív, ha a csomagpont mentése funkció aktív az áruházban.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában találod Választott csomagpont mentése visszatérő vásárláshoz néven.

A sablonhoz tartozó fájl: content_saved_delivery_points_1.html tabs_disp Csak akkor igaz a feltétel, ha regisztrált vásárlóról van szó és be vagyunk lépve a profilunkba.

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

{% endif %} tab_subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ tab_subscriptions_url }} tab_customer_addresses_url A címek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_customer_addresses_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} shipping_method_with_delivery_points_exists Csak akkor igaz a feltétel, ha legalább egy csomagpontos szállítási mód van rögzítve az áruházban, amelyet a vásárló választani tud a megrendelés leadásakor.

{% if shipping_method_with_delivery_points_exists %} .....

{% endif %} shipping_method_with_delivery_points A csomagpontos szállítási módok tömbjét adja vissza.

{% for shipping_method in shipping_method_with_delivery_points %} .....

{% endfor %} shipping_method.id Az adott szállítási mód azonosítóját adja vissza.

{{ shipping_method.id }} shipping_method.name Az adott szállítási mód nevét adja vissza.

{{ shipping_method.name }} shipping_method.selected_point_name Az adott szállítási módhoz már korábban kiválasztott csomagpont nevét adja vissza.

{{ shipping_method.selected_point_name }} shipping_method.selected_point_zip_code Az adott szállítási módhoz már korábban kiválasztott csomagpont irányítószámát adja vissza.

{{ shipping_method.selected_point_zip_code }} shipping_method.selected_point_city Az adott szállítási módhoz már korábban kiválasztott csomagpont városát adja vissza.

{{ shipping_method.selected_point_city }} shipping_method.selected_point_street Az adott szállítási módhoz már korábban kiválasztott csomagpont címét adja vissza.

{{ shipping_method.selected_point_street }} shipping_method.details_url Az adott szállítási módhoz tartozó módosítás oldal URL-jét adja vissza.

{{ shipping_method.details_url }} shipping_method.point_selected Csak akkor igaz a feltétel, ha az adott szállítási móddal már adott le rendelést a vásárló vagy beállított már korábban csomagpontot.

{% if shipping_method.point_selected %} .....

{% endif %} text.no_point_selected_in_this_method A még ki nem választott átvételi pontra felhívó szöveget adja vissza.

{{ text.no_point_selected_in_this_method }} Ennél a szállítási módnál még nem választottál átvételi pontot.

text.button_modify A módosít gomb feliratát adja vissza.

{{ text.button_modify }} Módosít text.no_saved_delivery_points A hiányzó csomagpontos szállítási módokra felhívó szöveget adja vissza.

{{ text.no_saved_delivery_points }} Nincs olyan szállítási mód, melyhez lehetne csomagpontot rögzíteni text.orders A megrendelések menüponthoz tartozó szöveget adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények menüponthoz tartozó szöveget adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek menüponthoz tartozó szöveget adja vissza.

{{ text.favourites }} Kedvencek text.saved_filters A mentett szűrések menüponthoz tartozó szöveget adja vissza.

{{ text.saved_filters }} Mentett szűrések text.data_modify Az adatmódosítás menüponthoz tartozó szöveget adja vissza.

{{ text.data_modify }} Adatmódosítás text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/csomagpontok-oldaltartalom](https://unas.hu/tudastar/design/csomagpontok-oldaltartalom)*
