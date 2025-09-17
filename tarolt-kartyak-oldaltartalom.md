# Tárolt kártyák oldaltartalom

> **Source:** https://unas.hu/tudastar/design/tarolt-kartyak-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:33.574Z

---

Tárolt kártyák oldaltartalom A látogató a profiljában tudja megtekinteni a felhasználójához tárolt kártyákat.

A lapfül és menüpont csak akkor aktív, ha az áruházban van legalább egy olyan speciális fizetési mód, amelynél be van állítva a Kártyatárolási lehetőségek beállításnál a oneclick fizetési lehetőség.

A sablonhoz tartozó fájl: content_saved_cards_1.html card_bg_url A mentett kártyákhoz használt háttérkép forrás URL-jét adja vissza.

{{ card_bg_url }} card_bg_retina_url A mentett kártyákhoz használt retina háttérkép forrás URL-jét adja vissza.

{{ card_bg_retina_url }} tabs_disp Csak akkor igaz a feltétel, ha regisztrált vásárlóról van szó és be vagyunk lépve a profilunkba.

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

{{ tab_saved_delivery_points_url }} tab_subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ tab_subscriptions_url }} tab_customer_addresses_url A címek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_customer_addresses_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} saved_card_exists Csak akkor igaz a feltétel, ha legalább egy tárolt kártyája van a belépett felhasználónak.

{% if saved_card_exists %} .....

{% endif %} saved_cards A tárolt kártyák tömbjét adja vissza.

{% for saved_card in saved_cards %} .....

{% endfor %} saved_card.id Az adott tárolt kártya egyedi azonosítóját adja vissza.

{{ saved_card.id }} saved_card.payment_name Az adott fizetési mód nevét adja vissza, amihez a tárolt kártya tartozik.

{{ saved_card.payment_name }} saved_card.card_number Az adott tárolt kártya számát adja vissza, ez csak az utolsó 4 karaktert jelenti.

{{ saved_card.card_number }} saved_card.card_expiry Az adott tárolt kártya lejárati idejét adja vissza.

{{ saved_card.card_expiry }} saved_card.card_expired Csak akkor igaz a feltétel, ha az adott tárolt kártya le van járva.

{% if saved_card.card_expired %} .....

{% endif %} saved_card.card_number_exists Csak akkor igaz a feltétel, ha az adott tárolt kártyához kapcsolódóan ismerjük a kártya számát (utolsó 4 karakter).

{% if saved_card.card_number_exists %} .....

{% endif %} text.delete A töröl gomb feliratát adja vissza.

{{ text.delete }} Töröl text.expired_card A lejárt bankkártya szöveget adja vissza.

{{ text.expired_card }} Lejárt bankkártya text.valid Az érvényes címke feliratát adja vissza.

{{ text.valid }} Érvényes text.no_saved_cards A nincs tárolt kártya szöveget adja vissza.

{{ text.no_saved_cards }} Nincs tárolt kártya text.orders A megrendelések menüponthoz tartozó szöveget adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények menüponthoz tartozó szöveget adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek menüponthoz tartozó szöveget adja vissza.

{{ text.favourites }} Kedvencek text.saved_filters A mentett szűrések menüponthoz tartozó szöveget adja vissza.

{{ text.saved_filters }} Mentett szűrések text.data_modify Az adatmódosítás menüponthoz tartozó szöveget adja vissza.

{{ text.data_modify }} Adatmódosítás text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/tarolt-kartyak-oldaltartalom](https://unas.hu/tudastar/design/tarolt-kartyak-oldaltartalom)*
