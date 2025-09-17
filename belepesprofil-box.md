# Belépés/Profil box

> **Source:** https://unas.hu/tudastar/design/belepes-profil-box  
> **Crawled:** 2025-09-17T08:11:25.295Z

---

Belépés/Profil box A bejelentkezés box kezeli a felhasználóhoz kapcsolódó funkciókat.

Ez a box alapesetben a bejelentkezéshez szükséges elemeket tartalmazza, azonban belépés után már a profilhoz tartozó adatokat jelenít(het)i meg illetve a kijelentkezés lehetőségét biztosítja.

A sablonhoz tartozó fájl: box_login_1.html username_title A bejelentkező űrlap felhasználónév mezőjéhez használható szövegét adja vissza.

Ez a szöveg a bejelentkezési mód beállításától függ, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Belépés típusa beállítással tudsz módosítani.

{{ username_title }} E-mailF.név google_disp Csak akkor igaz a feltétel, ha be van kapcsolva az áruházban a Google bejelentkezési mód, amit a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Belépés szekciójában található Google Login használata a belépéshez beállítással tudsz módosítani.

{% if google_disp %} .....

{% endif %} google_url A Google bejelentkezéshez szükséges iframe forrás URL-jét adja vissza.

{{ google_url }} login_overlay_js A felugró ablak típusú bejelentkezés működéséhez szükséges JavaScript függvényhívást adja vissza.

{{ login_overlay_js }} form_start A belépés box működéséhez szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} form_end A belépés box működéséhez szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} login_allow Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a profilkezelés funkciója.

A funkció módosítható a Beállítások / Alapbeállítások menüpont alatt a Megrendelés lapfül Adatok megadása szekcióban található Vásárlás típusa beállítással.

A jelen feltétel a leírt beállítás A vásárló csak regisztráció után adhatja le a rendelését és A vásárló döntheti el, hogy regisztrál vagy regisztráció nélkül rendel értékei esetén válik igazzá.

{% if login_allow %} .....

{% endif %} logged_in Csak akkor igaz a feltétel, ha a látogató bejelentkezett az áruházba.

{% if logged_in %} .....

{% endif %} menu_orders_disp Csak akkor igaz a feltétel, ha bejelentkezett a vásárló az áruházba.

{% if menu_orders_disp %} .....

{% endif %} orders_url A profil oldal megrendelések lapfülére mutató link URL-t adja vissza.

{{ orders_url }} menu_discounts_disp Csak akkor igaz a feltétel, ha bejelentkezett a vásárló és tartozik a profilhoz bármilyen kedvezmény (Végösszegből adott kedvezmény, Termékek árából adott kedvezmény, Pont egyenleg).

{% if menu_discounts_disp %} .....

{% endif %} discounts_url A profil oldal kedvezmények lapfülére mutató link URL-t adja vissza.

{{ discounts_url }} menu_modify_disp Csak akkor igaz a feltétel, ha bejelentkezett a vásárló.

{% if menu_modify_disp %} .....

{% endif %} modify_url A profil oldal adatmódosítás lapfülére mutató link URL-t adja vissza.

{{ modify_url }} menu_favourites_disp Csak akkor igaz a feltétel, ha bejelentkezett a vásárló és aktív a kedvencek funkció.

A funkciót a Beállítások / Alapbeállítások menüpont alatt a Megjelenés lapfül Termék megjelenések szekcióban találod Termék funkciók használata néven, ahol a Kedvencekhez adom jelölőnégyzettel kezelhető a beállítás.

{% if menu_favourites_disp %} .....

{% endif %} favourites_url A profil oldal kedvencek lapfülére mutató link URL-t adja vissza.

{{ favourites_url }} menu_saved_filters_disp Csak akkor igaz a feltétel, ha bejelentkezett a vásárló és aktív a menthető szűrés funkció.

A funkciót a Beállítások / Alapbeállítások menüpont alatt a Működés lapfül Szűrés szekciója alatt találod A vásárló elmentheti a szűrést néven.

{% if menu_saved_filters_disp %} .....

{% endif %} saved_filters_url A profil oldal mentett szűrések lapfülére mutató link URL-t adja vissza.

{{ saved_filters_url }} logout_url A kilépéshez szükséges link URL-t adja vissza.

{{ logout_url }} menu_subscriptions_disp Csak akkor igaz a feltétel, ha a Termék előfizetés VIP+ funkcióra előfizettél és be van kapcsolva az előfizetés funkció.

{% if menu_subscriptions_disp %} .....

{% endif %} subscriptions_url Az előfizetések listájára mutató link URL-jét adja vissza.

{{ subscriptions_url }} text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések text.logged_in A belépett felhasználót figyelmeztető szöveget adja vissza.

{{ text.logged_in }} Ön belépett a rendszerbe.

text.password A jelszó mező szövegét adja vissza.

{{ text.password }} Jelszó text.logout A kilépéshez tartozó szöveget adja vissza.

{{ text.logout }} Kilépés text.logged_in_as A belépett felhasználót tájékoztató szöveget adja vissza.

{{ text.logged_in_as }} Belépve, mint text.forgot_my_password A jelszó emlékeztetőhöz tartozó szöveget adja vissza.

{{ text.forgot_my_password }} Elfelejtettem a jelszavamat text.button_login A belépéshez tartozó szöveget adja vissza.

{{ text.button_login }} Belép text.orders A megrendelések menüponthoz tartozó szöveget adja vissza.

{{ text.orders }} Megrendelések text.discounts A kedvezmények menüponthoz tartozó szöveget adja vissza.

{{ text.discounts }} Kedvezmények text.favourites A kedvencek menüponthoz tartozó szöveget adja vissza.

{{ text.favourites }} Kedvencek text.saved_filters A mentett szűrések menüponthoz tartozó szöveget adja vissza.

{{ text.saved_filters }} Mentett szűrések text.data_modify Az adatmódosítás menüponthoz tartozó szöveget adja vissza.

{{ text.data_modify }} Adatmódosítás text.registration A regisztráció menüponthoz tartozó szöveget adja vissza.

{{ text.registration }} Regisztráció text.login A belépés legördülő menühöz tartozó címet adja vissza.

{{ text.login }} Belépés text.profile A profilom címet adja vissza.

{{ text.profile }} Profilom text.order_discount A végösszeg kedvezmény címke feliratát adja vissza.

{{ text.order_discount }} Végösszeg kedvezmény text.direct_discount A közvetlen kedvezmény címke feliratát adja vissza.

{{ text.direct_discount }} Közvetlen kedvezmény

---

*Original source: [https://unas.hu/tudastar/design/belepes-profil-box](https://unas.hu/tudastar/design/belepes-profil-box)*
