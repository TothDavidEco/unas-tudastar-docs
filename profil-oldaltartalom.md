# Profil oldaltartalom

> **Source:** https://unas.hu/tudastar/design/profil-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:18.193Z

---

Profil oldaltartalom A profil oldalon található meg szinte az összes vásárlóval kapcsolatos információ, amelyek belépés után elérhetőek az áruház vásárlói felületén.

A sablonhoz tartozó fájl: content_profile_1.html Fontos! A profil oldal némely lapfüle csak látszólag tartozik az oldalhoz, azonban egy teljesen másik oldalra mutat, csak a lapfüles elrendezés felhasználás miatt került a működéshez.

Ilyen az Adatmódosítás vagy a Megrendelések alatt választható konkrét megrendelés részleteinek az oldala.

tabs_disp Csak akkor igaz a feltétel, ha a látogató be van lépve a regisztrációjával az áruházba és legalább egy lapfül van, ami megjelenhet az oldalon.

{% if tabs_disp %} .....

{% endif %} tab_orders_disp Csak akkor igaz a feltétel, ha belépett vásárló van az oldalon.

{% if tab_orders_disp %} .....

{% endif %} tab_modify_disp Csak akkor igaz a feltétel, ha belépett vásárló van az oldalon.

{% if tab_modify_disp %} .....

{% endif %} tab_discount_disp Csak akkor igaz a feltétel, ha a belépett vásárló rendelkezik valamilyen kedvezménnyel.

Ezeket a Marketing / Kedvezmények / Végösszeg kedvezmény illetve a Marketing / Pontgyűjtés menüpontok alatt van lehetőséged beállítani és megadni.

{% if tab_discount_disp %} .....

{% endif %} tab_saved_cards_disp Csak akkor igaz a feltétel, ha legalább egy olyan fizetési mód van az áruházban, aminél be van állítva a oneclick fizetési lehetőség.

Ezt a Beállítások / Fizetés, Szállítás, Logisztika / Fizetési módok menüpont alatt az adott speciális fizetési mód adatlapján a Kártyatárolási lehetőségek beállításnál tudod módosítani.

{% if tab_saved_cards_disp %} .....

{% endif %} tab_favourites_disp Csak akkor igaz a feltétel, ha az áruházban aktív a kedvencek funkció.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekciójában lévő Termék funkciók használata beállításhoz tartozó Kedvencekhez adom jelölőnégyzettel van lehetőséged beállítani.

{% if tab_favourites_disp %} .....

{% endif %} tab_saved_filters_disp Csak akkor igaz a feltétel, ha aktív a menthető szűrés funkció.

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

{{ tab_customer_addresses_url }} tab_saved_cards_url A tárolt kártyák lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_cards_url }} tab_favourites_url A kedvencek lapfülhöz tartozó link URL-t adja vissza.

{{ tab_favourites_url }} tab_saved_filters_url A mentett szűrések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_saved_filters_url }} tab_logout_url A kilépés lapfülhöz tartozó link URL-t adja vissza.

{{ tab_logout_url }} tab_discount_url A kedvezmények lapfülhöz tartozó link URL-t adja vissza.

{{ tab_discount_url }} tab_orders_url A megrendelések lapfülhöz tartozó link URL-t adja vissza.

{{ tab_orders_url }} tab_modify_url Az adatmódosítás lapfülhöz tartozó link URL-t adja vissza.

{{ tab_modify_url }} custom_content_bottom_disp Csak akkor igaz a feltétel, ha a megrendelések alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Megrendelés követés oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_bottom_disp %} .....

{% endif %} custom_content_bottom A megrendelések alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_bottom }} paging_disp Csak akkor igaz a feltétel, ha több megrendelés van, mint amennyi egy oldalon megjelenhet (ennek értéke 20).

{% if paging_disp %} .....

{% endif %} paging_content A lapozás részt adja vissza, amelynek külön sablonja van.

{{ paging_content }} orders_disp Csak akkor igaz a feltétel, ha legalább egy megrendelése van a vásárlónak már az áruházban.

{% if orders_disp %} .....

{% endif %} orders A vásárlóhoz tartozó megrendelések tömbjét adja vissza.

{% for order in orders %} .....

{% endfor %} order.url Az adott megrendelés részleteire mutató link URL-t adja vissza.

{{ order.url }} order.id Az adott megrendelés azonosítóját adja vissza.

{{ order.id }} order.date Az adott megrendelés dátumát adja vissza.

{{ order.date }} order.total_price Az adott megrendelés végösszegét adja vissza.

{{ order.total_price }} order.payment_status_disp Csak akkor igaz a feltétel, ha a megrendelésnél van fizetési státusz kezelés.

{% if order.payment_status_disp %} .....

{% endif %} order.payment_status_title Az adott megrendelés során használt online fizetés státuszát adja vissza.

{{ order.payment_status_title }} order.payment_status Az adott megrendeléshez tartozó fizetési státusz kódját adja vissza.

{{ order.payment_status }} not_paid | pending | completed | not_enough | payback order.status Az adott megrendeléshez tartozó státuszt adja vissza szövegesen.

{{ order.status }} order.status_histories_disp Csak akkor igaz a feltétel, ha az adott megrendelésnek több, mint egy státusza volt, amióta létrejött és be van kapcsolva a megrendelés státusztörténet kijelzése.

Ezt a Beállítások / Alapbeállítások menüpont Vásárló lapfülének Profil szekciójában lévő Megjelenjen a profilban a megrendelés státusz történet beállítással lehet bekapcsolni.

{% if order.status_histories_disp %} .....

{% endif %} Fontos! A megrendelés státusz történet funkció csak VIP csomagban érhető el! order.status_histories Az adott megrendelés státusztörténetének a tömbjét adja vissza.

{% for status in order.status_histories %} .....

{% endfor %} status.date Az adott státusz időpontját adja vissza, amikor ebbe a státuszba került az adott megrendelés.

{{ status.date }} status.name Az adott státusz nevét adja vissza.

{{ status.name }} order.online_content_disp Csak akkor igaz a feltétel, ha az adott megrendeléshez online tartalom is tartozik.

{% if order.online_content_disp %} .....

{% endif %} order_count Az eddigi összes megrendelések számát adja vissza.

{{ order_count }} total_price Az eddigi összes megrendelés teljes összegét adja vissza.

{{ total_price }} return_on Csak akkor igaz a feltétel, ha aktív a visszáru kezelés funkciója.

Ez a funkció csak a VIP csomag esetén vehető igénybe, amennyiben a visszáru kezelés funkciót plusz költség ellenében igénybe veszed.

{% if return_on %} .....

{% endif %} return_disp Csak akkor igaz a feltétel, ha legalább egy visszáru típusú rendelés van az áruházban.

{% if return_disp %} .....

{% endif %} return_count Az eddigi összes visszaküldött megrendelés darabszámát adja vissza.

{{ return_count }} total_return_price Az eddigi összes visszaküldött megrendelés teljes összegét adja vissza.

{{ total_return_price }} discount_direct_disp Csak akkor igaz a feltétel, ha a vásárlónak van közvetlen kedvezménye az áruházban.

{% if discount_direct_disp %} .....

{% endif %} discount_direct_value A vásárlónak járó közvetlen kedvezmény mértékét adja vissza százalék értékben.

{{ discount_direct_value }} discount_total_disp Csak akkor igaz a feltétel, ha a vásárlónak van végösszeg kedvezménye az áruházban.

{% if discount_total_disp %} .....

{% endif %} discount_total_value A vásárlónak járó végösszeg kedvezmény mértékét adja vissza százalékos értékben.

{{ discount_total_value }} point_disp Csak akkor igaz a feltétel, ha a vásárlónak van pontja a pont egyenlegén és az áruházban aktív a pontgyűjtés funkció.

{% if point_disp %} .....

{% endif %} point A vásárló pont egyenlegét adja vissza.

{{ point }} favourites_list_disp Csak akkor igaz a feltétel, ha legalább egy termék a szerepel a vásárló kedvencei között.

{% if favourites_list_disp %} .....

{% endif %} favourites_product_list A vásárló kedvenc termékeit tartalmazó listát adja vissza egyben.

Ez a lista a Termék lista oldal sablonját használja.

{{ favourites_product_list }} tab_default_disp Csak akkor igaz a feltétel, ha GET paraméterben kap lapfül azonosítót az oldal, például tab=orders.

{% if tab_default_disp %} .....

{% endif %} tab_default A GET paraméterben megkapott lapfül azonosítót adja vissza.

{{ tab_default }} saved_filters_disp Csak akkor igaz a feltétel, ha a felhasználónak legalább egy mentett szűrése van.

{% if saved_filters_disp %} .....

{% endif %} saved_filters A mentett szűrések tömbjét adja vissza.

{% for filter in saved_filters %} .....

{% endfor %} filter.url Az adott mentett szűrés oldalára mutató link URL-t adja vissza.

{{ filter.url }} filter.name Az adott mentett szűrés nevét adja vissza.

{{ filter.name }} filter.breadcrumb Az adott mentett szűréshez tartozó útvonalat adja vissza.

{{ filter.breadcrumb }} filter.row_id Az adott mentett szűrés sorazonosítóját adja vissza.

{{ filter.row_id }} filter.button_delete_onclick Az adott mentett szűrés törlésére szolgáló gomb onclick attribútum értékét adja vissza.

{{ filter.button_delete_onclick }} customer_params_disp Csak akkor igaz a feltétel, ha a enable_customer_params back-end változóval bekapcsoljuk a profil oldalon a vásárlói paraméterek megjelenítését.

{{ backvar(enable_customer_params,1) }} ...

{% if customer_params_disp %} .....

{% endif %} customer_params A vásárlói paraméterek tömbjét adja vissza.

{% for param in customer_params %} .....

{% endfor %} param.id Az adott vásárlói paraméter azonosítóját adja vissza.

{{ param.id }} param.title Az adott vásárlói paraméter nevét adja vissza.

{{ param.title }} param.value Az adott vásárlói paraméter értékét adja vissza.

{{ param.value }} text.orders A megrendelése lapfül feliratát adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények lapfül feliratát adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek lapfül feliratát adja vissza.

{{ text.favourites }} Kedvencek text.data_modify Az adatmódosítás lapfül feliratát adja vissza.

{{ text.data_modify }} Adatmódosítás text.saved_filters A mentett szűrések lapfül feliratát adja vissza.

{{ text.saved_filters }} Mentett szűrések text.logout A kilépés lapfül feliratát adja vissza.

{{ text.logout }} Kilép text.order_key A megrendelés azonosító oszlopának feliratát adja vissza.

{{ text.order_key }} Azonosító text.date A megrendelés dátum oszlopának feliratát adja vissza.

{{ text.date }} Dátum text.amount_to_be_paid A megrendelés végösszeg oszlopának feliratát adja vissza.

{{ text.amount_to_be_paid }} Fizetendő összeg text.order_status A megrendelés állapotát jelző oszlop feliratát adja vissza.

{{ text.order_status }} Megrendelés állapota text.downloadable_content A letölthető tartalom link szövegét adja vissza.

{{ text.downloadable_content }} Letölthető tartalom text.orders_total_count Az áruházban leadott összes rendelés felirat szövegét adja vissza.

{{ text.orders_total_count }} Megrendeléseinek száma: text.pcs A mennyiség szövegét adja vissza.

{{ text.pcs }} db text.orders_total_price Eddigi megrendelésekhez tartozó teljes összeg feliratát adja vissza.

{{ text.orders_total_price }} Eddigi rendelések összege: text.no_orders Nem tartozik megrendelés a vásárlóhoz feliratot adja vissza.

{{ text.no_orders }} Nincs egy megrendelés sem! text.point_account_balance A pont egyenlegéhez tartozó feliratot adja vissza.

{{ text.point_account_balance }} Pont egyenlege: text.product_direct_discount_text A közvetlen kedvezményhez tartozó szöveget adja vissza.

A szövegben szereplő [discount] értéket lecseréli a rendszer a discount_direct_value mező értékére.

{{ text.product_direct_discount_text }} Önnek [discount] közvetlen kedvezménye van, így, ha be van jelentkezve, már a csökkentett árakat látja a termékeknél.

text.order_discount_text A végösszeg kedvezményhez tartozó szöveget adja vissza.

A szövegben szereplő [discount] értéket lecseréli a rendszer a discount_total_value mező értékére.

{{ text.order_discount_text }} Ön a vásárlás során [discount] kedvezményre jogosult, amit a megrendelés végösszegéből vonunk le.

text.no_favourite_product Üres kedvencek esetén megjelenő feliratot adja vissza.

{{ text.no_favourite_product }} Nincs kedvenc termék text.name A mentett szűrések név oszlop feliratát adja vissza.

{{ text.name }} Név text.page A mentett szűrések oldal oszlop feliratát adja vissza.

{{ text.page }} Oldal text.delete A mentett szűrések törlés gomb feliratát adja vissza.

{{ text.delete }} Töröl text.button_filter A mentett szűrések szűrés gomb feliratát adja vissza.

{{ text.button_filter }} Szűrés text.no_saved_filters A nincs mentett szűrés feliratot adja vissza.

{{ text.no_saved_filters }} Nincs mentett szűrés text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/profil-oldaltartalom](https://unas.hu/tudastar/design/profil-oldaltartalom)*
