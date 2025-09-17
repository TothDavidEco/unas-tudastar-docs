# Sikeres regisztráció / adatmódosítás oldaltartalom

> **Source:** https://unas.hu/tudastar/design/sikeres-regisztracio-adatmodositas-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:26.251Z

---

Sikeres regisztráció / adatmódosítás oldaltartalom A sikeres regisztráció oldalon kap visszajelzést a látogató a regisztrációja állapotáról, illetve a beállításoktól függően további információkat ad a rendszer a látogató felé, tájékoztatva, hogy milyen további teendői vannak a regisztráció aktiválásához.

Erre az oldalra jut abban az esetben is, ha nincs termék a kosárban, belépett és módosítja az adatait.

A sablonhoz tartozó fájl: content_reg_success_1.html Fontos! A sikeres regisztráció oldal esetében a szerkeszthető tartalmak eltérőek lehetnek, mivel ez függ attól is, hogy milyen típusú az oldal.

Így külön tartalom van a Sikeres regisztráció és a Sikeres adatmódosítás esetén is.

Az adott szerkeszthető tartalmat az adott elnevezést követő szerkeszthető tartalomban van lehetőséged módosítani.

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

{{ tab_modify_url }} custom_content_reg_ok_top_disp Csak akkor igaz a feltétel, ha a sikeres regisztráció/adatmódosítás feletti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Sikeres regisztráció / Sikeres adatmódosítás oldal teteje opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_reg_ok_top_disp %} .....

{% endif %} custom_content_reg_ok_top A sikeres regisztráció adatmódosítás feletti szerkeszthető tartalmat adja vissza.

{{ custom_content_reg_ok_top }} custom_content_reg_ok_bottom_disp Csak akkor igaz a feltétel, ha a sikeres regisztráció/adatmódosítás alatti szerkeszthető tartalom nem üres.

Ezt a Tartalom / Szerkeszthető tartalmak menüpont alatt a Tartalom legördülő menünél a Sikeres regisztráció / Sikeres adatmódosítás oldal alja opciót kiválasztva van lehetőséged szerkeszteni.

{% if custom_content_reg_ok_bottom_disp %} .....

{% endif %} custom_content_reg_ok_bottom A sikeres regisztráció/adatmódosítás alatti szerkeszthető tartalmat adja vissza.

{{ custom_content_reg_ok_bottom }} info_text A sikeres regisztrációhoz/adatmódosításhoz tartozó plusz információt adja vissza a típustól függően.

{{ info_text }} title A sikeres regisztráció/adatmódosítás címsorát adja vissza a típustól függően.

{{ title }} need_admin_accept Csak akkor igaz a feltétel, ha szükséges adminisztrátori engedélyezés a belépéshez.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában van lehetősége bekapcsolni a A regisztráció után a belépéshez adminisztrátori engedély szükséges? beállítással.

{% if need_admin_accept %} .....

{% endif %} loggedin_disp Csak akkor igaz a feltétel, ha a rendszer automatikusan belépteti a sikeres regisztráció esetén a vásárlót.

Ez csak akkor lehetséges, ha nincs szükség adminisztrátori engedélyezésre.

{% if loggedin_disp %} .....

{% endif %} cart_disp Csak akkor igaz a feltétel, ha adminisztrátori engedélyezés szükséges a belépéshez és van már a látogató kosárában termék.

{% if cart_disp %} .....

{% endif %} text.registration_success A sikeres regisztráció szövegét adja vissza.

{{ text.registration_success }} A regisztráció sikeresen megtörtént.

text.shop_newcust.mod_ok A sikeres adatmódosítás szövegét adja vissza.

{{ text.shop_newcust.mod_ok }} A regisztráció módosítása sikeresen megtörtént.

text.auto_login_after_registration A sikeres regisztráció utáni automatikus beléptetésre figyelmeztető szöveget adja vissza.

{{ text.auto_login_after_registration }} A regisztrációt követően a rendszer automatikusan beléptette Önt, ezért már nem kell újra belépnie! text.registration_need_activation A belépéshez szükséges adminisztrátori interakciót jelző szöveget adja vissza.

{{ text.registration_need_activation }} A belépéshez az adminisztrátor engedélye is szükséges! A rendszer értesítette az áruház adminisztrátort a regisztrációról.

Kérem várjon míg engedélyezi a regisztrációt! text.order_not_sent A megrendelés még nem került rögzítésre szöveget adja vissza.

{{ text.order_not_sent }} FIGYELEM! A megrendelését még nem rögzítettük! text.contact_admin_on_problem A probléma esetén szükséges teendők szövegét adja vissza.

{{ text.contact_admin_on_problem }} Ha bármilyen problémája merül fel a regisztrációval kapcsolatban, kérem lépjen kapcsolatba az adminisztrátorral! text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák

---

*Original source: [https://unas.hu/tudastar/design/sikeres-regisztracio-adatmodositas-oldaltartalom](https://unas.hu/tudastar/design/sikeres-regisztracio-adatmodositas-oldaltartalom)*
