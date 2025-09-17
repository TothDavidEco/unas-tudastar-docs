# Új cím hozzáadása oldaltartalom

> **Source:** https://unas.hu/tudastar/design/uj-cim-hozzaadasa-oldaltartalom  
> **Crawled:** 2025-09-17T08:13:50.852Z

---

Új cím hozzáadása oldaltartalom Ha be van kapcsolva a több cím kezelés beállítás az áruházban és új címet szeretne hozzáadni a vásárló a profiljához, akkor ezen az oldalon tudja megtenni azt.

A sablonhoz tartozó fájl: content_customer_address_details_1.html tabs_disp Csak akkor igaz a feltétel, ha regisztrált vásárlóról van szó és be vagyunk lépve a profilunkba.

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

{{ tab_modify_url }} name A korábban beküldött vagy már rögzített név értékét adja vissza.

{{ name }} name_error_disp Csak akkor igaz a feltétel, ha a megadott névvel probléma volt.

{% if name_error_disp %} .....

{% endif %} error_customer_type Csak akkor igaz a feltétel, ha kiválasztott vásárló típussal probléma volt.

{% if error_customer_type %} .....

{% endif %} form_start A cím hozzáadásához/módosításához szükséges form elem nyitó tag-et adja vissza.

{{ form_start }} form_end A cím hozzáadásához/módosításához szükséges form elem lezáró tag-et adja vissza.

{{ form_end }} country_disp Csak akkor igaz a feltétel, ha beállításra került a címhez tartozó ország bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if country_disp %} .....

{% endif %} countries A választható országok tömbjét adja vissza.

{% for country in countries %} .....

{% endfor %} country.id Az adott ország azonosítóját adja vissza.

{{ country.id }} country.selected Csak akkor igaz a feltétel, ha az adott ország van kiválasztva.

{% if country.selected %} .....

{% endif %} country.name Az adott ország nevét adja vissza.

{{ country.name }} county_disp Csak akkor igaz a feltétel, ha beállításra került a címhez tartozó megye/állam/tartomány bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if county_disp %} .....

{% endif %} county_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott megye/tartomány/állam értékével.

{% if county_error_disp %} .....

{% endif %} county A korábban beküldött vagy már rögzített megye/tartomány/állam értékét adja vissza.

{{ county }} zip_disp Csak akkor igaz a feltétel, ha beállításra került a címhez tartozó irányítószám bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if zip_disp %} .....

{% endif %} zip_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott irányítószám értékével.

{% if zip_error_disp %} .....

{% endif %} zip_error_text Az irányítószámhoz tartozó hiba szövegét adja vissza.

{{ zip_error_text }} zip A korábban beküldött vagy már rögzített irányítószámot adja vissza.

{{ zip }} city_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott város értékkel.

{% if city_error_disp %} .....

{% endif %} city A korábban beküldött vagy már rögzített várost adja vissza.

{{ city }} street_error_disp Csak akkor igaz a feltétel, ha probléma van a megadott utca értékkel.

{% if street_error_disp %} .....

{% endif %} street A korábban beküldött vagy már rögzített utca értéket adja vissza.

{{ street }} customer_type_disp Csak akkor igaz a feltétel, ha az áruházban be van kapcsolva a vásárló típus választási lehetőség.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló típus választási lehetőség beállítással van lehetőséged ki- és bekapcsolni.

Ezen felül külön állítható, hogy milyen típusok közül választhat a vásárló.

{% if customer_type_disp %} .....

{% endif %} customer_types A választható vásárlói típusok tömbjét adja vissza.

{% for customer_type in customer_types %} .....

{% endfor %} customer_type.checked Csak akkor igaz a feltétel, ha az adott vásárlói típus van kiválasztva.

{% if customer_type.checked %} .....

{% endif %} customer_type.code Az adott vásárlói típus kódját adja vissza.

{{ customer_type.code }} customer_type.name Az adott vásárlói típus nevét adja vissza.

{{ customer_type.name }} private_person Csak akkor igaz a feltétel, ha korábban beküldöve vagy rögzítve nem cég érték lett a vásárlói típusválasztóban.

{% if private_person %} .....

{% endif %} vat_number_disp Csak akkor igaz a feltétel, ha beállításra került a címhez tartozó adószám bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if vat_number_disp %} .....

{% endif %} vat_number_error_disp Csak akkor igaz a feltétel, ha hiba van a megadott adószámmal.

{% if vat_number_error_disp %} .....

{% endif %} vat_number A korábban beküldött vagy már rögzített adószám értékét adja vissza.

{{ vat_number }} vat_number_error_text Az adószámmal kapcsolatos hiba szövegét adja vissza.

{{ vat_number_error_text }} eu_vat_number_disp Csak akkor igaz a feltétel, ha beállításra került a címhez tartozó EU adószám bekérés.

Ezt a Beállítások / Alapbeállítások menüpont alatt a Vásárló lapfül Regisztráció szekciójában a Vásárló regisztrációnál mely adatokat kérjük be beállítással van lehetőséged módosítani.

{% if eu_vat_number_disp %} .....

{% endif %} eu_vat_number_error_disp Csak akkor igaz a feltétel, ha hiba van a megadott EU adószámmal.

{% if eu_vat_number_error_disp %} .....

{% endif %} eu_vat_number A korábban beküldött vagy már rögzített EU adószám értékét adja vissza.

{{ eu_vat_number }} eu_vat_number_error_text Az EU adószámmal kapcsolatos hiba szövegét adja vissza.

{{ eu_vat_number_error_text }} address_already_exists Csak akkor igaz a feltétel, ha a menteni kívánt cím már létezik a rendszerben a profil alatt.

{% if address_already_exists %} .....

{% endif %} customer_addresses_url A címek kezelése oldal URL-jét adja vissza.

{{ customer_addresses_url }} text.name A név mező címkéjét adja vissza.

{{ text.name }} Név text.error_required A kötelező kitöltésre felhívó szöveget adja vissza.

{{ text.error_required }} Kötelező kitölteni! text.country Az ország mező címkéjét adja vissza.

{{ text.country }} Ország text.county A megye mező címkéjét adja vissza.

{{ text.county }} Megye text.zip_code Az irányítószám mező címkéjét adja vissza.

{{ text.zip_code }} Irányítószám text.city A település mező címkéjét adja vissza.

{{ text.city }} Település text.street_address Az utca,házszám mező címkéjét adja vissza.

{{ text.street_address }} Utca, házszám text.customer_type A vásárló típus választó címkéjét adja vissza.

{{ text.customer_type }} Vásárló típus text.vat_number Az adószám mező címkéjét adja vissza.

{{ text.vat_number }} Adószám text.eu_vat_number Az EU adószám mező címkéjét adja vissza.

{{ text.eu_vat_number }} EU adószám text.button_back A vissza gomb feliratátadja vissza.

{{ text.button_back }} Vissza text.save A mentés gomb feliratát adja vissza.

{{ text.save }} Mentés text.error_address_exists A létrehozni kívánt cím már létezik szöveget adja vissza.

{{ text.error_address_exists }} A létrehozni kívánt cím már létezik! text.customer_addresses A címek lapfül feliratát adja vissza.

{{ text.customer_addresses }} Címek text.saved_cards A tárolt kártyák lapfül feliratát adja vissza.

{{ text.saved_cards }} Tárolt kártyák text.subscriptions Az előfizetések oldal címét adja vissza.

{{ text.subscriptions }} Előfizetések

---

*Original source: [https://unas.hu/tudastar/design/uj-cim-hozzaadasa-oldaltartalom](https://unas.hu/tudastar/design/uj-cim-hozzaadasa-oldaltartalom)*
