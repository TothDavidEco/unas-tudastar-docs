# Több cím kezelés oldaltartalom

> **Source:** https://unas.hu/tudastar/design/tobb-cim-kezeles-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:48.387Z

---

Több cím kezelés oldaltartalom Ezen az oldalon találhatóak azon címek, amelyeket a vásárló a regisztráció során megadott vagy később ezen menüpont alatt hozzárendelt a profiljához.

A sablonhoz tartozó fájl: content_customer_addresses_1.html tabs_disp Csak akkor igaz a feltétel, ha regisztrált vásárlóról van szó és be vagyunk lépve a profilunkba.

{% if tabs_disp %} .....

{% endif %} tab_orders_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_orders_disp %} .....

{% endif %} tab_modify_disp Csak akkor igaz a feltétel, ha belépett a vásárló.

{% if tab_modify_disp %} .....

{% endif %} tab_discount_disp Csak akkor igaz a feltétel, ha a belépett vásárlónak valamilyen kedvezménye van.

Ezeket a Marketing / Kedvezmények / Végösszeg kedvezmény illetve a Marketing / Pontgyűjtés menüpontok alatt van lehetőséged beállítani és megadni.

{% if tab_discount_disp %} .....

{% endif %} tab_saved_cards_disp Csak akkor igaz a feltétel, ha legalább egy olyan fizetési mód van az áruházban, aminél be van állítva a oneclick fizetési lehetőség.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpont alatt az adott speciális fizetési mód adatlapján a Kártyatárolási lehetőségek beállításnál tudod módosítani.

{% if tab_saved_cards_disp %} .....

{% endif %} tab_favourites_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if tab_favourites_disp %} .....

{% endif %} tab_saved_filters_disp Csak akkor igaz a feltétel, ha be van kapcsolva a menthető szűrés funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciójában van lehetőséged módosítani az A vásárló elmentheti a szűrést beállítással.

{% if tab_saved_filters_disp %} .....

{% endif %} tab_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if tab_subscriptions_disp %} .....

{% endif %} tab_saved_delivery_points_disp Csak akkor igaz a feltétel, ha a csomagpontok tárolásához tartozó funkció aktív.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Fizetés, szállítás, ellenőrzés szekciójában találod Választott csomagpont mentése visszatérő vásárláshoz néven.

{% if tab_saved_delivery_points_disp %} .....

{% endif %} tab_saved_delivery_points_url Az csomagpontokra mutató link URL-jét adja vissza.

{{ tab_saved_delivery_points_url }} tab_subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ tab_subscriptions_url }} tab_saved_cards_url A tárolt kártyák lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_cards_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} addresses A vásárló által hozzáadott címek tömbjét adja vissza.

{% for address in addresses %} .....

{% endfor %} address.id Az adott cím azonosítóját adja vissza.

{{ address.id }} address.zip_disp Csak akkor igaz a feltétel, ha az adott címhez van megadva irányítószám.

{% if address.zip_disp %} .....

{% endif %} address.zip Az adott címhez megadott irányítószámot adja vissza.

{{ address.zip }} address.is_default_billing_address Csak akkor igaz a feltétel, ha az adott cím az alapértelmezett számlázási cím.

{% if address.is_default_billing_address %} .....

{% endif %} address.default_billing_address_is_disabled Csak akkor igaz a feltétel, ha az adott cím nem állítható be alapértelmezett számlázási címnek.

{% if address.default_billing_address_is_disabled %} .....

{% endif %} address.is_default_shipping_address Csak akkor igaz a feltétel, ha az adott cím az alapértelmezett szállítási cím.

{% if address.is_default_shipping_address %} .....

{% endif %} address.city Az adott címhez megadott várost adja vissza.

{{ address.city }} address.street Az adott címhez megadott utcanév és házszám adatokat adja vissza.

{{ address.street }} address.name Az adott címhez megadott nevet adja vissza.

{{ address.name }} customer_type_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a vásárló típus választási lehetőség.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállítással van lehetőséged ki- és bekapcsolni.

Ezen felül külön állítható, hogy milyen típusok közül választhat a vásárló.

{% if customer_type_disp %} .....

{% endif %} address.customer_type Az adott címhez tartozó vásárló típust adja vissza.

{{ address.customer_type }} address.vat_number_disp Csak akkor igaz a feltétel, ha az adott címhez van megadva adószám.

{% if address.vat_number_disp %} .....

{% endif %} address.vat_number Az adott címhez megadott adószámot adja vissza.

{{ address.vat_number }} address.eu_vat_number_disp Csak akkor igaz a feltétel, ha az adott címhez tartozik EU adószám.

{% if address.eu_vat_number_disp %} .....

{% endif %} address.eu_vat_number Az adott címhez tartozó EU adószámot adja vissza.

{{ address.eu_vat_number }} customer_can_choose_only_one_address Csak akkor igaz a feltétel, ha csak egy szállítási és számlázási címet lehet megadni.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a A vásárló csak egyféle címet adhat meg (csak szállítási vagy számlázási adatok) beállítással lehet vezérelni.

{% if customer_can_choose_only_one_address %} .....

{% endif %} address_type A beállított cím típusát adja vissza [billing|shipping] adja vissza.

Ez központilag értendő, mert csak egy cím megadása mellett van relevanciája.

Ez a mező csak a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekciójában a A vásárló csak egyféle címet adhat meg (csak szállítási vagy számlázási adatok) beállítás mellett ad vissza értéket.

{{ address_type }} address.details_url Az adott cím módosításához tartozó URL-t adja vissza.

{{ address.details_url }} address.error_title_billing_address_required A számlázási címhez tartozó hibaüzenet címét adja vissza.

{{ address.error_title_billing_address_required }} address.error_message_billing_address_required A számlázási címhez tartozó hibaüzenet tartalmát adja vissza.

{{ address.error_message_billing_address_required }} create_url Az új cím hozzáadására szolgáló URL-t adja vissza.

{{ create_url }} profile_url A profil oldalra mutató URL-t adja vissza.

{{ profile_url }} text.new_address Az új cím létrehozása feliratot adja vissza.

{{ text.new_address }} Új cím létrehozása text.data_modify Az adatmódosítás feliratot adja vissza.

{{ text.data_modify }} Adatmódosítás text.delete A töröl gomb feliratát adja vissza.

{{ text.delete }} Töröl text.default_address Az alapértelmezett cím szöveget adja vissza.

{{ text.default_address }} Alapértelmezett cím text.default_shipping_address Az alapértelmezett szállítási cím feliratot adja vissza.

{{ text.default_shipping_address }} Alapértelmezett szállítási cím text.default_billing_address Az alapértelmezett számlázási cím feliratot adja vissza.

{{ text.default_billing_address }} Alapértelmezett számlázási cím text.button_modify A módosít gomb feliratát adja vissza.

{{ text.button_modify }} Módosít text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/tobb-cim-kezeles-oldaltartalom](https://unas.hu/tudastar/design/tobb-cim-kezeles-oldaltartalom)*
